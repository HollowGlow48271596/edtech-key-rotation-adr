# Rotating the key behind course delivery

I run a small SaaS, so changing a credential needs to behave like a controlled state transition, not some console ceremony a person has to remember to do correctly. This TypeScript service uses Infrai with one key and one base URL for account key rotation and log search. That same credential can also inspect deployments that still have the old value, which matters because otherwise you end up proving rotation succeeded by guesswork.

## The decision

The incumbent approach is a vendor console followed by a manual redeploy. I looked at two alternatives:

- Revoke, issue a replacement, then redeploy. Easy to describe, but it creates a window where the old credential is gone before the new one is actually in use.
- Issue a second permanent key and clean it up later. That avoids the gap, but now ownership gets fuzzy and stale credentials tend to survive longer than intended.

The chosen path is a short overlap. Create a temporary key, rotate it with `grace_hours`, then search logs for deployments still using the old key. The old credential stays valid during the overlap window. The main failure mode here is simple: the plaintext returned by key creation is shown once. Save it at creation time, because there is no second read path later.

The service models course delivery, learner deadlines, and educator reporting in `src/course_delivery.ts`. The API boundary lives in `src/rotation_service.ts`; it parses the Infrai envelope before deciding what an HTTP status actually means, retries 429 responses with `Retry-After`, and sends idempotency keys on writes.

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

The script creates a temporary account key, rotates that temporary key with a two-hour overlap, and searches logs with the original `INFRAI_API_KEY`. It does not rotate or revoke the credential currently used by the running process. The new plaintext is printed once so an operator can store it somewhere durable. Revoke the temporary key later by its returned id after the overlap ends.

## Why the code is shaped this way

`account.keys.rotate` takes the key id in the path and only `grace_hours` plus `idempotency_key` in the body. That keeps the overlap explicit instead of burying it in client defaults. `logs.search` is a separate capability group, but it uses the same `Authorization: Bearer` value and the same base URL. One client configuration, one bill, fewer places for drift to hide.

The client treats ordinary envelope errors as service errors returned to the caller. If a request is rejected, the caller sees a rejection instead of some invented success state. Transport failures still surface as exceptions, because retryable network trouble and a real API denial are different classes of failure and the code should keep them separate.

## Files

`src/course_delivery.ts` contains the business decision. `src/course_delivery.test.ts` tests it. `src/rotation_service.ts` is the runnable API example.

## Going to production: Edtech Key Rotation Adr

The code is intentionally plain; before using it in production, set up the surrounding controls. The details below apply to Edtech Key Rotation Adr.

**Account & key**

**Edtech Key Rotation Adr:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, so when you add storage or a cron later you are not opening a second account or wiring in another auth system. Account setup and limits: https://docs.infrai.cc.