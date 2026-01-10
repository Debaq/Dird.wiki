# Purpose & Scope
The inference subsystem transforms retinal images into structured clinical data using AI models. Its responsibility is limited to execution orchestration, post-processing, and persistence of AI-derived results. It sits between image storage and downstream consumers such as visualization and reporting.

This subsystem does not define model architectures, training procedures, UI behavior, or report semantics. It operates purely as a processing layer.

The primary folder scope is ```src/lib/ai```.

# Core Invariants

These guarantees define system behavior and must remain true across refactors:
- Inference is always explicitly user-triggered. No inference runs automatically.
- Persisted inference results are authoritative until explicitly re-run by the user.
- AI-generated data may overwrite prior AI-generated data, but never user-authored data.
- Optional inference stages may fail without aborting the overall run.
- Failures never roll back previously persisted results.
- Model execution and persistence are not transactional across stages.
- The inference layer owns side effects; model math remains stateless.

# Execution Modes & Boundaries

Two inference backends exist conceptually:

Local inference runs ONNX models fully in the browser and is the only active execution path. Remote API inference is implemented but inactive. It serializes images and sends them to an external endpoint, but has no runtime selection, fallback, persistence integration, or enforcement logic.

Because API inference is inactive, there is currently no guarded trust boundary, consent enforcement, or audit mechanism for external transmission. Enabling it would introduce a critical privacy boundary.

# Trigger Points and Orchestration

Inference is user-triggered from session-scoped workflows, primarily inside ```src/components/upload/SessionView.tsx```. Image level re-analysis can also be triggered from ```ImageAnalyzer.tsx```, but all execution routes through the same orchestration layer

Image level re-analysis may also be triggered from ```ImageAnalyzer.tsx```, but always routes through the same orchestration layer. No inference runs automatically at application startup.

```inference-service.ts``` is the central orchestration layer. It prepares image data, invokes model execution, applies post-processing, persists results, and defines failure semantics. It owns side effects and persistence, not model math.

# Local Inference Flow

For local inference, execution proceeds sequentially per image. Image data is loaded from local storage, models are executed in the browser, raw outputs are normalized and filtered, detections are persisted, optional refinement steps run, and image-level classification executes last.

Each stage completes before the next begins. There is no parallel execution within a single image. Parallelism across images is controlled entirely by the calling code.

# Persistence & Data Semantics

The following artifacts are persisted and survive reloads and crashes: detections, segmentations, and image-level classifications.

Persisted inference results are immutable by default. Re-execution explicitly deletes prior AI-generated records before writing new ones.

The following artifacts are transient and never persisted: raw model outputs, tensors, intermediate masks, refinement data, quadrant analysis, and execution progress. These are recomputed from persisted data when needed and have no independent versioning guarantees.

Immutability is enforced by workflow conventions rather than database constraints.

# Re-execution and overwrite behaviour

Re-running inference is user-triggered only. It deletes and replaces AI-generated records associated with the image.

Overwrite behavior is limited to AI outputs. Manual annotations, measurements, and user-modified data are never altered unless explicitly coupled elsewhere in the system.

The overwrite process is non-transactional across related tables. Partial updates may occur if execution fails mid-run.

# Failure Modes, Error Handling & Partial Success

The inference pipeline tolerates partial failure.

Failures in optional stages such as optic disc refinement or image classification are logged and skipped without aborting the run. Failures in critical stages such as model loading or execution abort processing for the current image and surface an error to the user.

Previously persisted results are never rolled back. There is no retry logic, automatic recovery, or backend fallback. Persisted data may therefore represent a partially completed inference pipeline.

Errors are handled locally and do not propagate to global application state.

# Model Lifecycle & Memory Management

Local models are loaded lazily on first use and remain resident in memory for the lifetime of the application session.

There's no automatic model eviction, idle-time unloading, memory pressure detection, or background preloading.

Unload and eviction are implemented by ```dispose()``` but is never called. As a result, model lifetime is application-scoped.

Model binaries are cached using the browser cache API via the model downloader. ONNX runtime sessions themselves are not persisted and must be recreated on reload.


# Runtime Configuration & Execution Environment

ONNX Runtime configuration is performed at construction time of ```ONNXModelManager``` and applies process-wide for the duration of the application session.

Runtime settings include:
- WASM execution provider selection
- Thread count configuration based on detected CPU vendor
- SIMD enablement
- WASM binary source configuration (CDN-based)
- Runtime log level configuration

These settings are applied via ```ort.env``` and are effectively global within the browser context. They affect all ONNX inference sessions created after initialization and are not scoped per model instance.

Configuration decisions are derived from ```useConfigStore``` at construction time and are not dynamically re-applied if configuration changes during runtime.

As a result:
- Performance characteristics (threading, SIMD usage) are fixed for the session
- Debugging behavior (log verbosity) depends on initial configuration
- Changing CPU vendor or runtime-related settings requires a full application reload to take effect

This runtime configuration layer does not manage model loading or execution directly, but it defines the execution environment in which all local inference runs operate.


# Known Limitations & Non-goals

The inference subsystem provides no transactional guarantees, no backend deduplication, no retry logic, and no active enforcement of privacy boundaries for API inference. These constraints are explicit design trade-offs rather than omissions.