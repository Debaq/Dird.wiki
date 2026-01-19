# Acquisition / Initialization

Token availability is established during application bootstrap in ```App.tsx```. On startup, the client requests the current token balance via the token API (```fetchTokens```) and stores the value in ```useTokenStore```. Refer to the [stores](https://github.com/Debaq/Dird/wiki/Stores#token-store) section for more info.

This request is executed once per application load and runs in parallel with other initialization tasks. The backend is considered authoritative for the returned token count.

There is no periodic refresh or background revalidation of token state after initialization.

# Local Availability & Gating

The client treats the locally stored token count as the source of truth during runtime. Token availability is checked at the time of report generation, before any external processing is attempted.

If the local count is ```<= 0```, the application enters **offline processing mode**. No external AI or inference APIs are contacted, no tokens are consumed, and report generation continues using local classification and heuristic logic.

Lack of tokens DOES NOT block report creation, only external validation.

# Processing request

When tokens are available, the client submits a report payload to the processing endpoint as part of the report generation pipeline. This submission includes all necessary session and analysis data required for optional AI-assisted processing.

Submitting data does **not** imply token consumption, at this stage tokens are still untouched and AI executions are not guaranteed.

The backend independently decides whether AI inference is executed on internal availability. The outcome is communicated via the ```ai_processed``` flag in the response. The client treats this flag as authoritative and does not attempt verification.

# Token Consumption

Tokens are consumed **only if** ```ai_processed``` is ```true```

Upon success:
- The backend decrements the token count 
- The updated token balance is returned
- The client updates it's local token store

If AI processing did not occur, no confirmation is sent and no tokens are consumed.

# Persistence & Scope

Token state is not persisted locally beyond the in-memory store. The authoritative token balance lives exclusively on the backend and is tied to a unique installation identifier.

Token consumption is independent of session locking, report finalization and local persistence of reports. This separation prevents token loss due to user cancellation, retries, or preview actions.

# Failure & Fallback Semantics

If AI processing fails, times out, or is unavailable.
- The backend returns a fallback response
- ```ai_processed``` is set to ```false```
- No tokens are consumed
- Report generation pipeline continues uninterrupted


If the client crashes or reloads before confirmation:
- Tokens are not consumed
- The report may exist locally without AI validation
- The token balance remains unchanged on the backend

There is no reconciliation mechanism to retroactively consume tokens.

# Idempotency & Trust Assumptions

The client does not attempt speculative token reservation or locking. Token consumption is strictly reactive and confirmation-based.
There is no retry logic for token confirmation. A failed confirmation results in no consumption.


The backend is trusted to correctly determine whether AI inference occurred, consume tokens only when processing is confirmed, and mantain atomicity of token updates.
There is no cross-client synchronization guarantee if the same installation identifier is used concurrently.