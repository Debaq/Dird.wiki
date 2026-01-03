# Application bootstrap & routing
App.tsx owns routing and navigation. It defines all application routes, establishes global initialization, and acts as the entry point that binds high-level views together. Individual views do not register themselves globally; they are activated exclusively through route transitions defined here.

# Patients
Main file located in ```src/components/patients/PatientList.tsx```

PatientsList is the entry point for all patient-related workflows, it owns patients screen behaviour. It is accessed via the ```/patients``` route and represents the top-level patient management screen.

This view owns the lifecycle of patients, including creation, deletion, archiving, filtering, selection, and presenting the list of patients. It reads from and writes to the patients table in the local database.

PatientList does not manage session data, images, analyses, or reports. It does not aggregate or coordinate patient-related data beyond what is required to render the list and perform patient-level actions. Selecting a patient transitions control to the PatientDetails view, where patient-specific session workflows begin.

This view is route-driven and does not maintain cross-view or cross-patient state. Navigation context is provided exclusively by the router. State handling in this view is limited to UI state and interaction state; persistent data is handled via the database layer.

PatientList acts as a boundary between global navigation and patient-scoped workflows. Logic related to sessions, images, or analysis should not be introduced here.

## Patient Details
Main file located in ```src/components/patients/PatientDetails```

PatientDetails manages entry points for all session-related workflows for a specific patient. it's accessed via the ```/patients/:patientId route```

This screen owns the lifecycle of sessions for a patient, including creation, deletion, duplication, editing of session metadata, selection, and presentation of the session list. It reads from and writes to the sessions table and related patient metadata as needed to support these actions.

This view represents the final boundary before session-specific data processing occurs. It coordinates navigation and session management but does not perform cross-session aggregation or analysis.

State handling in this view is limited to UI state and interaction flow. Persistent session data is managed through the database. Routing parameters provide patient context, and control is handed off downstream via route transitions rather than shared state.


## Sessions
Main file located in ```src/components/upload/SessionView.tsx```

SessionView is the primary screen for session-scoped workflows. It is accessed via ```/patients/:patientId/sessions/:sessionId``` and represents the boundary where patient context transitions into image-, analysis-, and report-level operations.

This view owns the lifecycle of session images and reports. It coordinates image upload, image deletion, AI processing, analysis visualization, report generation, and session export. It reads from and writes to the images, detections, segmentations, reports, and sessions tables in the local database.

SessionView acts as an orchestration layer rather than a domain logic container. It delegates responsibilities to specialized subsystems, including the image uploader, AI inference service, export utilities, and report generators. The view itself coordinates these systems based on user interaction and session state.

The screen is organized into three primary tabs: images, analysis, and reports. Tab selection is persisted via a shared patient store to maintain navigation continuity within the session context.

SessionView depends on routing parameters for patient and session identification and does not maintain or mutate cross-session or cross-patient state. Navigation to and from this view is handled exclusively through route transitions.

This view also serves as the entry point for image-level navigation, routing into the image viewer at ```/patients/:patientId/sessions/:sessionId/images/:imageId```

# Reports
# Configuration
# Contributions
# Academy