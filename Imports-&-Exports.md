# Export Lifecycle

## Export creation
Exports are initiated manually by the user from UI entry points (patient-level, session-level, or global). Export logic is centralized in the exporter utilities, located in ```src/lib/export/dird-exporter.ts```

There are three supported export entry points:
- Patient export
- Session export
- Global export (all patients)

Each export operation assembles a ZIP archive in memory using JSZIP. No server interaction occurs, all data is read directly from IndexedDB.

Exports are **read-only operations.** No database mutations occur during export.

## Exported data
Exports operate strictly on persisted domain data. Depending on the export type, the following entities may be included.
- Patient metadata
- Session metadata
- Raw image blobs (original uploads)
- AI detections
- Segmentations
- Reports (PDFs)

The following data is excluded:
- Application configuration
- Runtime UI state
- Pending contributions
- User preferences and feature flags
- Non-persisted derived state

**Exports are intended for data portability, archival, and cross-install transfer, not for cloning application and configuration.**

## Export Format & Structure
All exports use a ZIP-based container format with a predictable internal layout.

Patient exports define the canonical structure. Session exports are a reduced variant, and global exports are composed of multiple patient exports nested inside a parent ZIP.

Each export contains a ```metadata.json``` file describing:
- Export version
- Export timestamp
- Patient metadata
- One or more session metadata entries.

Session data is organized deterministically by session number. Image data is stored as raw binary blobs. Structured data (detections, segmentations) is serialized as JSON.

No compression-specific guarantess are made beyond ZIP compatabilities

## Persistence guarantees
Exported files are self-contained. All included data is sufficient to reconstruct the exported patient(s) and session(s) in a clean local database.

The format assumes that raw images and annotations are source of truth. No recomputation is required after import. 

Export files are immutable once generated.

# Import Lifecycle
## Import handling
Imports are handled by the importer utility located in ```src/lib/export/dird-importer.ts```

The importer, for now, only supports **patient-style exports.** It expects a ZIP containing:
- metadata.json
- A ```/sessions``` directory following the patient export layout

The current system does not support:
- Importing session-only exports
- Incremental imports
- Partial patient merges
- Configuration or preference transfer
- Deduplication across imports

Importer logic contains some legacy cleanup routines that overlap with newer deletion mechanisms, indicating mild technical debt.

**Global exports** are supported indirectly because they embed patient exports unchanged. Session-only exports are **not supported** by the importer.
The importer does not attempt partial imports. It assumes ownership of the entire patient dataset contained in the file.

## Conflict Resolution
If a patient with the same ```patientId``` already exists locally, the importer prompts the user for confirmation.

If confirmed, the importer deletes:
- The existing patient
- All related sessions, images, detections, segmentations, and reports

The import then proceeds as a clean re-ingestion. There is no merge or reconciliation logic.

## ID Remapping

All imported entities recieve new local database IDs. Original IDs from the export are discarded.

Image-level associations (detections, segmentations) are re-linked using positional mapping during import. This assumes export consistency and stable ordering.
Imported data is treated as authoritative.

## Versioning Assumptions
Each export includes ```export_version``` field. the importer **does not currently** enforce strict version compatability checks.

Schema migrations are assumed to be handled exclusively by the local database schema (```schema.ts``` in ```src/lib/db/schema.ts```). Imports rely on the application being able to deserialize historical data into the current schema.

No backward-compatability guarantess are enforced at runtime.


## Design intent
Import and export exist to ensure long-term data survivability and offline portability, not synchronization.