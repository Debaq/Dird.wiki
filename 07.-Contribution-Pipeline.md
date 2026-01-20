# Purpose & Scope

The contribution pipeline captures user-generated clinical input (image markings, classifications, and guideline feedback), persists it locally in an offline-first manner, and submits it to the backend only through explicit user action. The pipeline guarantees durability, deterministic submission order, and manual recovery from failure, while intentionally avoiding automatic retries or deduplication.

This pipeline does not perform validation, aggregation, or reconciliation of server state. Its responsibility ends at reliable client-side capture and delivery.

# Core Invariants

These rules define the contribution system’s behavior and must remain true:
- All contributions are created locally and persisted before any network interaction.
- Contributions are immutable once marked as submitted.
- No contribution is automatically submitted; all submission is user-triggered.
- Failures never corrupt or partially mutate persisted contribution state.
- There is no automatic retry, deduplication, or reconciliation logic.
- Client-side submission locks prevent accidental double submission but do not guarantee idempotency.

# High-level Lifecycle

The pipeline progresses through four strictly ordered phases:
1. Creation (local capture)
2. Persistence (IndexedDB durability)
3. Submission (manual, sequential upload)
4. Completion (status transition)

Each phase has clear ownership and limited responsibility.

# Dependencies & System Boundaries

The pipeline spans UI capture components, local persistence, and a thin submission layer.

Persistent state is stored exclusively in IndexedDB, in the pendingContribution table. This table is the sole source of truth for contribution state.

UI capture occurs in three component scopes:
- Image markings: ```src/components/canvas/ImageAnalyzer.tsx```
- Classification conclusions: ```src/components/analysis/DRClassificationCard.tsx```
- Guideline feedback: ```src/components/settings/Settings.tsx```

Submission orchestration occurs only in ```ContributionMenu.tsx```.

Backend interaction is limited to HTTP submission endpoints. The pipeline assumes the backend accepts non-idempotent submissions and does not expose submission status beyond success/failure of each request.

# Creation Rules

Contributions are created synchronously in response to user actions.

Image marking contributions are created when the user marks a session in the image editor. Classification contributions are created when conclusions are edited or confirmed. Guideline contributions are created through settings interactions.

All newly created contributions are inserted into the ```pendingContribution``` table with ```status = "pending"```.

No network calls occur during creation.

# Persistence Guarantees

All contributions are persisted immediately in IndexedDB.

Persistence guarantees:
- Contributions survive reloads, crashes, and browser restarts
- No contribution exists only in memory
- Persistence is completed before any submission attempt is possible

The pipeline is strictly offline-first.

# Submission Rules

Submission occurs only in the Contributions section of the app and must be explicitly initiated by the user.

Submissions are processed by type in a fixed order:
- Image contributions (with session and image data)
- Guideline contributions
- Conclusion contributions

Each contribution item is submitted individually. A new ```FormData``` payload is constructed per item, one ```fetch``` request is issued, and a single response is awaited before proceeding.

Submission is sequential and deterministic. Only one request is in flight at any time

# Status Transitions

Each contribution has exactly two valid states:
- ```pending```
- ```submitted```

On successful submission, the contribution’s status is updated to ```submitted```.

On failure, the contribution remains ```pending```.

There is no intermediate or terminal failure state.

# Completion Semantics

A submission run may partially succeed.

Some contributions may transition to ```submitted``` while others remain ```pending```. The system tracks success and error counts for user feedback, but does not aggregate or rollback state.

Once marked ```submitted```, a contribution is never resubmitted by the client.


# Failure Recovery
A failed contribution remains ```pending```, so it will appear again in the contributions menu, and the user must re-submit manually. In the case of a **crash**, already submitted items are marked ```submitted```, remaining ones stay as ```pending```. Mid-upload submissions will lose progress client-side, but technically the server may have already recieved some items.

**There's no retry logic or automatic resubmission.**

# Idempotency Assumptions

Client-side submission locks prevent accidental double-clicks but do not guarantee idempotency.

Each submission generates a new unique identifier. The backend does not perform content-based deduplication.

The pipeline assumes submissions are non-idempotent. Avoiding duplicate submissions is a user and UI concern, not a system guarantee.


# Non-goals & Explicit Exclusions

The contribution pipeline intentionally does not:
- Automatically retry failed submissions
- Deduplicate content
- Validate server acceptance beyond HTTP success
- Merge or reconcile duplicate submissions
- Perform background or scheduled uploads