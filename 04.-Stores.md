# Global & Shared State (stores)
Folder scope: ```src/stores/```

The application uses Zustand-based stores to manage **shared, cross-component state** that cannot be cleanly owned by a single view. Stores are scoped by responsibility and are intentionally narrow. They do not replace persistence, routing or domain ownership.

Stores are classified by **what they coordinate**, not by how many fields they contain.

## Canvas Store

The canvas store **owns image-editor interaction state** for the Image Analyzer. It coordinates UI behaviour across canvas-related components that must stay synchronized. It is located in ```canvas-store.ts```

It **owns** Active tool selection, canvas layers (visiblity, opacity, order), selected annotation, class selection UI state. 

The **scope** is limited to image-level, and is only valid while the Image Analyzer is active. It implicitly resets it's layers when leaving the image editor.

It's written by canvas UI components, like toolbars, layer controls, annotation panels or canvas interaction handlers.

It DOES NOT:
- Persist data
- Modify database records
- Trigger AI inference
- Coordinate navigation or sessions

This store exists solely to prevent prop-drilling and desync issues between canvas UI elements.

## Configuration Store

The configuration store is the **single source of truth for application configuration.** It defines how the application behaves globally. It's located in ```config-store.ts```, persisted via local storage. It defines **policy**, not workflow.

It **owns** appearance and localization, AI model config (local vs API), processing and analysis parameters, reporting configuration, debug and logging configuration, active clinical guideline selection, and PWA related flags.

It's **scope** is application-wide. It's persistent across reloads, is read by multiple subsystems, it is versioned and on version mismatch it runs migration logic to reconcile old stored values with the current schema.

It's primarily written by settings view and bootstrap/migration logic. Other components are **expected to read-only** consume configuration.

It DOES NOT:
- Store patient, session or image data
- Store runtime UI state
- Perform side effects (AI, DB, network)

## Image-processing Store

The image-processing store **coordinates temporary visualization pipelines** used during image analysis and experimentation. It's located in ```image-processing-store.ts```. It exists to allow reversible and experimental image processing without mutating domain data.

It **owns** filter pipeline configuration, filter order, enable/disable state and image comparison visualization settings.

It's **scope** is the image editor. It's transient and non-persistent across reloads, and is resettable without data loss.

It's written by image processing UI controls only.

It DOES NOT:
- Persist filters to images
- Alter stored image data
- Affect reports or AI inference directly 

## Patient Store

The patient store **mantains navigation continuity and user focus**, not domain ownership. It's located in ```patient-store.ts```.  It exists to avoid redundant route parsing and to preserve UI continuity across session navigation.

It **owns** currently focused patient, currently focused session and active session tab selection.

It's **scope** is session-level navigation context. It's non-persistent across reloads and is derivative of convenience state and not authoritative
It's written by navigation-related views, and session-level UI components.

It does NOT:
- Replace database queries
- Cache patient or session records
- Perform mutations

## Token Store

The token store **isolates usage quota tracking from domain workflows**. It's located in ```token-store.ts```. It exists to centralize quota and prevent token logic from leaking into unrelated components.

It **owns** remaining token count and last fetch timestamp.

It's **scope** is application-wide.

It's written by application bootstrap, token-fetching logic and inference consumption logic.

It DOES NOT:
- Manage inference logic
- Gate UI flows directly
- Coordinate sessions or images