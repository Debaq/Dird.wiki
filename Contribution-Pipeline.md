# Contribution Lifecycle
## Creation/Making
Marking contributions happen first in the Image editor, located in ```ImageAnalyzer.tsx```, inside ```src/components/canvas/ImageAnalyzer.tsx```. ```handleMarkSession``` inserts rows into the ```pendingContribution``` table. 

Similarly, conclusion contributions happen in ```DRClassificationCard.tsx```, inside ```src/components/analysis/DRClassificationCard.tsx```. Guideline contributions happen in ```Settings.tsx```, inside ```src/components/settings/Settings.tsx```.

**All contributions have a status**, they all start as ```pending```. These operations are all local, no server involvement yet.

## Persistence
All contributions are persisted locally through IndexedDB, in the ```pendingContribution``` table. **It survives reloads, crashes and restarts**. It's an offline-first guarantee.

## Submission
Happens only in the contributions section of the app, **manually and user-triggered**, and inside ```ContributionMenu.tsx```. **Submissions are iterated over items, grouped by type**. Session and image data are bundled together and then uploaded, then guidelines, then conclusions.

## Completion
On success, ```status``` of the contribution is changed to ```submitted```. On failure, status remains unchanged, and must be re-submitted manually by the user. There's no ```failed``` state.


# Submission Semantics

## Per item submission
The code submits:
- Each image (plus session data) separately
- Each guideline separately
- Each conclusion separately

Each loop for each type builds a new ```formData``` with all the data for that one type of contribution, sends one fetch, and gets one response.

## Status Tracking
Some contributions can succeed while others fail in the same run. The code tracks ```successCount``` vs ```errorCount```.

It's worth noting that the submission process is **sequential and async**. The code does an ```await fetch``` for each ```for``` loop, this guarantees one submission in flight at a time, ordering is deterministic and failures do not stop the loop.

# Failure Recovery
A failed contribution remains ```pending```, so it will appear again in the contributions menu, and the user must re-submit manually. In the case of a **crash**, already submitted items are marked ```submitted```, remaining ones stay as ```pending```. Mid-upload submissions will lose progress client-side, but technically the server may have already recieved some items.

**There's no retry logic or automatic resubmission.**

# Idempotency Assumptions

## Client-side
The client enforces a transient submission lock during an active submission to prevent accidental double-clicks. This does not constitute true deduplication or idempotency.

## Server-side
Every submission generates a new ```$uniqueID```, so there's no check for duplicated submissions inside the API. The system assumes submissions are non-idempotent. The client enforces a transient submission lock to avoid accidental double submission, but does not attempt content-based deduplication.    