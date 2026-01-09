# Scope and Responsibility

The inference system is responsible for transforming uploaded retinal images into structured clinical data through AI models. This includes detections, segmentations, and image-level classifications.

The subsystem explicitly does NOT implement model training, mathematical model definitions, or UI rendering. It operates as a processing and orchestration layer between image storage and downstream visualization and reporting.

It's main folder scope is ```src/lib/ai```

# Execution Modes

Two inference backends exist conceptually:

- Local inference (active) runs ONNX models entirely in the browser.
- Remote API inference (implemented but inactive) serializes images and sends them to an external endpoint.

Only local inference is currently used. There is no backend selection logic, no fallback, and no persistence integration for API inference. Configuration options exist but are bypassed.

# Trigger Points and Orchestration

Inference is user-triggered from session-scoped workflows, primarily inside ```SessionView.tsx```. Image level re-analysis can also be triggered from ```ImageAnalyzer.tsx```, but all execution routes through the same orchestration layer

Image level re-analysis may also be triggered from ```ImageAnalyzer.tsx```, but always routes through the same orchestration layer. No inference runs automatically at application startup.

```inference-service.ts``` is the central orchestration layer. It prepares image data, invokes model execution, applies post-processing, persists results, and defines failure semantics. It owns side effects and persistence, not model math.

# Local Inference Flow
Local inference executes sequentially per image:
- Image data is read from local storage
- ONNX model execution runs in the browser
- Raw outputs are normalized and filtered
- Detections are persisted
- Optional refinement (optic disc segmentation) runs per detection
- Image-level classification runs last

Each step completes before the next begins. There is no parallel execution within a single image run. Multiple images are processed sequentially by calling code.

# Persistence Rules & Data Model Guarantees

Detections, segmentations, post-inference image classifications, are all persisted. These survive reloads and crashes.

Inference results are immutable once persisted unless explicitly re-run by the user.

Raw model outputs, intermediate tensors, quadrant analysis results, intermediate masks, refinement data and execution progress state, are all transient. Transient artifacts are recomputed from persisted data when needed and have no independent versioning or immutability guarantees.

# Trust and data boundaries

For local inference, it's fully offline once downloaded, and no data leaves the device.

For remote inference, it would transmit image data externally. There's no consent, audit, or enforcement layer available. The trust boundary is not actively guarded due to inactive wiring.

For these reasons, this subsystem represents a critical privacy boundary when API inference is enabled.

# Re-execution and overwrite behaviour

Re-running inference on an image explicitly deletes prior AI-generated detections before persisting new ones.

This overwrite behavior is:
- User-triggered only
- Limited to AI-generated records
- Non-transactional across related tables

Manual annotations, measurements, or user-modified data are not altered by inference re-execution unless explicitly tied to AI outputs elsewhere in the system.

Inference immutability is enforced by workflow conventions, not by database constraints.

# Failure Modes, Error Handling & Partial Success

The inference subsystem is designed to tolerate partial failures and does not enforce transactional guarantees across the full inference pipeline.

Optional stages (optic disc refinement, image classification) are guarded. Failures are logged and skipped without aborting execution.

Critical stages (model not loaded, inference execution error) abort processing for the current image and surface an error to the user. Previously persisted results are not rolled back.

There is no retry logic, automatic recovery, or fallback between inference backends. As a result, persisted data may represent a partially completed inference pipeline.

Failures are handled locally and do not propagate to global application state. Errors during optional stages (optic disc refinement, image classification) are logged and skipped without aborting the inference run.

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
