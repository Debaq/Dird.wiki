

# Purpose & Scope
This pipeline orchestrates the creation, preview, and finalization of session reports. It combines session data, patient metadata, images, and AI-assisted analysis to generate either transient preview reports or immutable final reports. The pipeline enforces workflow rules, tracks user interaction, and integrates configuration settings dynamically, while handling offline/online modes and token-based AI processing.

# Core Invariants

These rules define the system’s behavior and must remain true regardless of refactors:
- Preview reports are transient and regenerable. Final reports are immutable once successfully generated.
- A report cannot be finalized unless the user has interacted with at least one preview.
- Configuration changes affect previews immediately but never retroactively affect finalized reports.
- AI processing occurs strictly before PDF generation. The PDF layer never triggers AI work.
- Failures never partially mutate final state. A report becomes final only after a fully successful generation.
- There is no backend deduplication or retry guarantee. Each generation request is treated independently.

# High-level Flow

The pipeline moves through four conceptual phases:

1. Triggering (user intent)
2. Assembly (data + configuration + AI)
3. Rendering (PDF generation)
4. Persistence (IndexedDB write + state locking)

Understanding the pipeline requires understanding how these phases interact and what they are allowed to change.

# Dependencies & System Boundaries

The pipeline depends on a small set of authoritative data sources and services. These are not interchangeable and define the system boundary.

Persistent data is read from IndexedDB tables: ```session```, ```patient```, ```image```, ```detections```, ```segmentations```, ```measurements```, and ```report```. These tables are the sole source of truth for report content.

Global state is read from React stores at generation time. ```useConfigStore``` defines layout, visibility, and AI behavior. useTokenStore defines AI availability. usePatientStore affects contextual selection but does not directly modify report content.

External services are used only for AI inference and file export. ```inferenceService``` is optional at runtime, its absence must not block report generation.

The pipeline spans three folder scopes: reports UI orchestration (```src/components/reports```), offline analysis logic (```src/lib/analysis```), and PDF generation (```src/lib/pdf```). No single folder owns the full lifecycle.


# Creation & Triggering Rules

Report generation is initiated from ```ReportsList.tsx``` in the UI orchestration folder scope.

Preview reports may be triggered repeatedly. They can be generated, viewed, downloaded, and regenerated without restriction. Calls to ```regenerateSessionReportBlob``` (by viewing and downloading) rebuild the PDF dynamically from current data and configuration.

Final reports are triggered explicitly via user confirmation. This invokes ```ReportGeneration.generateReport``` with ```type = "final"```. A final report is generated at most once per confirmation event.

User interaction flags stored in the report schema (```previewViewed```, ```previewDownloaded```, ```conclusionEdited```) gate finalization. The system enforces that at least one preview interaction must occur before finalization is allowed.   

# Input Assembly & Data Semantics

All report content is assembled from IndexedDB at generation time.

Session and patient tables provide metadata. Images, detections, segmentations, and measurements provide analytical content.

For comparative reports, multiple sessions are combined, sorted by date, and normalized into a single report object. The report type determines the shape of the assembled object.

No input data is mutated during assembly. The pipeline is read-only until persistence.

# Persistence & Mutability Rules

Generated reports are persisted locally in the ```reports``` table of IndexedDB. Each report record contains:
- ```pdfBlob``` – the actual PDF data
- ```evaluatorNotes``` – user-editable notes
- ```type``` – "preview" or "final"
- ```generatedAt``` – timestamp
- Flags for interaction: ```previewViewed```, ```previewDownloaded```, ```conclusionEdited```

Preview blobs are explicitly considered disposable. Regeneration overwrites preview blobs freely.

Final reports overwrite the stored blob once and then become immutable. No preview generation is allowed to replace or mutate a finalized report.

Combined reports follow the same rules and are associated with the latest session by default.

# Rendering Responsibilities & Constraints

The PDF layer is responsible for layout, pagination, and visual composition, but not business rules.

Rendered sections include headers, patient and session metadata, findings grouped by class and quadrant, image galleries with optional overlays, conclusions, comparative views, and footers.

Visibility, overlays, and layout options are controlled exclusively via configuration. Rendering must gracefully adapt to missing data and variable volume.

Final reports preserve exactly what was rendered at generation time, including annotated vs original images.


# Token & AI Handling

AI processing may augment reports with generated notes or classification output.

When online and tokens are available, AI inference is executed before PDF generation and token count is decremented.

When offline or tokens are exhausted, the system falls back to local classification logic. Offline output is treated as authoritative for that generation.

AI failures never block PDF generation. AI output is merged with evaluator notes before rendering.


# Finalization & Locking

Finalization requires explicit user confirmation.

On success, a final PDF is generated, automatically downloaded, and the session is locked unless it is a demo session.

The reports table is updated atomically. If any step fails, no final state is written and the session remains unlocked.

Once finalized, the report cannot be overwritten by previews or regenerated implicitly.

# Error Handling / Fallbacks

| Error Type                    | Behavior / Fallback                                                       |
| ----------------------------- | ------------------------------------------------------------------------- |
| Preview regeneration fails    | Logs error; user can retry; existing previews intact                      |
| Final report generation fails | Prevents finalization; session remains unlocked; previous previews intact |
| AI failure / token shortage   | Falls back to offline classification system; notes embedded locally       |
| PDF rendering failure         | Logs error; falls back to original images; rendering may skip overlays    |


No automatic retry logic exists; users must manually retry failed operations.


# Idempotency & Failure Considerations

For client-side, transient locks prevent multiple simultaneous generation clicks. PDF regeneration for previews is stateless; multiple regenerations produce identical output if input data hasn’t changed.

For server-side each AI-processing generation request is treated independently; there is no deduplication on the backend.

If there's a partial failure in the preview generation, existing previews remain unchanged. Final reports are only updated upon successful generation. Combined reports associate metadata with the latest session, failure during generation leaves previous reports intact.