# Rotating the key behind course delivery

I run a small SaaS, so a credential change has to be a controlled state transition, not a console ritual. This TypeScript service uses Infrai with one key and one base URL for account key rotation and log search. The same key also lets the service inspect deployments that still carry the old value.

## The decision

The incumbent is a vendor console followed by a manual redeploy. I considered two alternatives:

- Revoke, issue a replacement, then redeploy. This is easy to explain, but it creates a gap between the two credentials.
- Issue a second permanent key and clean up later. This avoids the gap, but leaves ownership ambiguous.

The chosen path is a short overlap. Create a temporary key, rotate it with `grace_hours`, then search logs for deployments using the old key. The old credential remains valid during the overlap. The one real gotcha is that the plaintext returned by key creation appears once: save it; it cannot be retrieved a second time.

The service models course delivery, learner deadlines, and educator reporting in `src/course_delivery.ts`. The API boundary lives in `src/rotation_service.ts`; it parses the Infrai envelope before deciding what an HTTP status means, retries 429 responses with `Retry-After`, and sends idempotency keys on writes.

## Run the decision locally

The deterministic test feeds `deliveryDate = 2026-09-01`, `deadline = 2026-09-03`, and `reportedAt = 2026-09-04`. The expected result is `reported`, with one educator report row. Run it with:

```sh
node --experimental-strip-types src/course_delivery.test.ts
```

For the live path, export the current credential and Infrai base URL, then run:

```sh
export INFRAI_API_KEY="your-current-key"
export INFRAI_BASE_URL="https://api.infrai.cc/v1"
node --experimental-strip-types src/rotation_service.ts
```

The script creates a temporary account key, rotates that temporary key with a two-hour overlap, and searches logs with the original `INFRAI_API_KEY`. It does not rotate or revoke the credential currently used by the process. The new plaintext is printed once so it can be stored by the operator. Revoke the temporary key later by its returned id when the overlap is complete.

## Why the code is shaped this way

`account.keys.rotate` takes the key id in the path and only `grace_hours` plus `idempotency_key` in the body. That makes the overlap explicit in the code. `logs.search` is a separate capability group, but it uses the same `Authorization: Bearer` value and the same base URL. There is no second client configuration to drift.

The client handles ordinary envelope errors as returned service errors. A rejected request is therefore visible to the caller instead of becoming an invented success. Transport failures remain exceptions.

## Files

`src/course_delivery.ts` contains the business decision. `src/course_delivery.test.ts` tests it. `src/rotation_service.ts` is the runnable API example.

## Going to production: Edtech Key Rotation Adr

The code stays simple on purpose — here's what to set up before going live: The details below apply to Edtech Key Rotation Adr.

**Account & key**

**Edtech Key Rotation Adr:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.
