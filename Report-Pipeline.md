

# Purpose / Overview
This pipeline orchestrates the creation, preview, and finalization of session reports. It combines session data, patient metadata, images, and AI-assisted analysis to generate either transient preview reports or immutable final reports. The pipeline enforces workflow rules, tracks user interaction, and integrates configuration settings dynamically, while handling offline/online modes and token-based AI processing.

# Dependencies
- IndexedDB tables: ```session```, ```patient```, ```image```, ```detections```, ```segmentations```, ```measurements```, ```report```
- React stores: ```useConfigStore``` (dynamic config), ```useTokenStore``` (AI token count), ```usePatientStore``` (tab/view state)
- Services / APIs: inferenceService (AI detection & classification), exportSession / downloadDirdFile (file export)
- UI Components: ```ReportsList.tsx```, ```ReportGenerator.tsx```
- External libraries: PDF generation utilities, IndexedDB wrappers (Dexie), translation hooks
- Folder scopes: ```src/components/reports``` (UI), ```src/lib/analysis``` (Offline generation), ```src/lib/pdf``` (PDF generation)

# Creation / Triggering

Report generation is initiated in the ReportsList.tsx``` component, located in ```src/component/reports/ReportsList.tsx```.

**Preview** reports are triggered by user actions like initial report generation, regeneration. Alternatively, view or download is done via calls to ```regenerateSessionReportBlob```, which dynamically rebuilds the PDF for the session. Previews can be generated multiple times, reflecting the latest data and configuration.

**Final** reports are triggered by the user via "Finalize" action in the UI. This calls ```ReportGeneration.generateReport``` with ```type = 'final'```. Final reports are only generated once per confirmation and become immutable

User interactions are tracked through flags found in the ```report``` schema: ```previewViewed```, ```previewDownloaded```, and ```conclusionEdited```.  A report cannot be finalized until the user has interacted with the preview at least once (```hasInteractedWithPreview``` logic in ```ReportGenerator.tsx``` )    

# Input Data

Report generation reads data from IndexedDB tables:
- session (metadata)
- patient (metadata)
- images (session-specific)
- detections
- segmentations
- measurements

These datasets are assembled into a report object (type is dependant on if the session is comparative or not) which is passed onto the generator. For comparative results, multiple sessions are combined, sorted by date, and assembled into a single object.

# Persistence

Generated reports are persisted locally in the ```reports``` table of IndexedDB. Each report record contains:
- ```pdfBlob``` – the actual PDF data
- ```evaluatorNotes``` – user-editable notes
- ```type``` – "preview" or "final"
- ```generatedAt``` – timestamp
- Flags for interaction: ```previewViewed```, ```previewDownloaded```, ```conclusionEdited```

Previews can be regenerated; their PDF blobs are transient. Final reports overwrite the blob once finalized and are considered permanent. Combined reports are stored similarly, associated with the latest session by default.

# Dynamic Updates / Config Integration

Report previews reflect live configuration changes automatically:
- Sections visible in the report
- AI instructions and classification outputs
- Report title, subtitle, and layout options

These values are read directly from the global ```useConfigStore``` at generation time. Previews automatically incorporate any config change without requiring a regeneration, because ```regenerateSessionReportBlob``` rebuilds the PDF dynamically on access.

Final reports, however, freeze these values at the moment of generation, and config changes do not affect them unless explicitly regenerated.

Evaluator notes can be edited directly on preview reports without regenerating the PDF. Updates are saved in IndexedDB, and the ```conclusionEdited``` flag is set to indicate modification.



# Image Rendering / Visual Sections

Report PDFs include multiple visual components:
- Header: Logo, title, subtitle, report status, generation timestamp
- Patient & Session Info: Configurable fields and history
- Findings and Quadrants: Detections are aggregated by class and quadrant. Quadrant statistics for left (OI) and right (OD) eyes are displayed in tables and diagrams.
- Gallery / Visual Analysis: Images are grouped by eye type, rendered in a grid with configurable overlays. Store options such as ```showQuadrantLines```, ```showMeasurements```, ```showOpticDiscArea```, and ```includeAnnotated``` determine overlay visibility.
- Annotated vs Original Images: Previews default to annotated images but can display originals based on configuration. Final reports preserve whatever images were rendered at generation time.
- Conclusion / Evaluator Notes: AI or user notes, signature area
- Comparative Reports: Multiple sessions are displayed side by side (max 3 per eye), sorted by date. Diagrams, detection counts, and image overlays are rendered for each session.
- Footer: Page numbers, static footer text

Sections are conditionally included based on ```useConfigStore``` settings. Dynamic spacing and page breaks ensure the report maintains a clean layout regardless of data volume.

# Token / AI Processing Handling

Online generation of previews or final reports may involve AI-assisted analysis:
- Online Mode: AI provides generated notes and classification analysis. If AI processing consumes a token, token count is decremented.
- Offline Mode: When tokens are exhausted, or AI fails, the system falls back to local classification system. The resulting text is embedded in the report.

Offline generation is fully functional but does not integrate backend AI analysis. All AI processing occurs before PDF generation, and notes returned by AI are merged with any user-provided evaluator notes.


# Completion / Finalization

Finalizing a report includes:
- User confirmation in ReportsList UI.
- Generation of a final PDF via ReportGenerator.generateReport
- Automatic download of the final PDF.
- Locking the session (unless it’s a demo preview session) to prevent further modifications

The report record is also updated on IndexedDB:
- type set to "final"
- PDF blob overwritten
- generatedAt updated


After finalization, the report becomes immutable, and previews cannot overwrite it.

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