# Tracking failures in an agent release loop

I built this against a Next.js-style workflow: agent validates, publishes, then reports a failure to a small Node service. Infrai is the error backend. One key, and one `INFRAI_API_KEY` is enough for the capture call. No second vendor client to wire up. Time-to-first-call matters; this stays low.

Integration is plain REST from any language. No SDK needed. Just a small typed boundary for the Node team.

## Run the concrete path

```bash
npm install
export INFRAI_API_KEY=your-key
npm start
curl -X POST http://localhost:3000/agent/failures \
  -H 'content-type: application/json' \
  -d '{"agent":"release-agent","step":"publish","releaseId":"rel-7","attempts":1,"message":"artifact check failed"}'
```

Response JSON is `{ "ok": true, "data": { "action": "rollback", "releaseId": "rel-7" } }`. Validation failure with fewer than three attempts returns `retry`. Publish failure or third attempt returns `rollback`.

## What the service records

`POST /agent/failures` takes the five fields from the curl body. zod rejects empty agent, step, release id, or message before any remote call. Good, less wasted traffic.

The diagnostic sent to `POST /v1/errors/capture` includes exception text, release context, and a fingerprint of `[agent, step]`. That groups repeated failures from one loop.

Client decodes Infrai's `{ok, data, error, metadata}` envelope before checking HTTP status. Rejected envelopes become a typed error. A 429 gets retried with `Retry-After` or exponential backoff. Release id doubles as idempotency key, so retries map to same event.

## Cutover checklist

1. Set `INFRAI_API_KEY` in the deployment secret store.
2. Send the existing release worker's failure payload to `/agent/failures`.
3. Compare grouped events by agent and step during one release window.
4. Switch the developer-facing alert to the returned `action` value.

Rollback is simple: stop sending the route, keep Sentry + custom reporter on. Release worker decision stays local and deterministic. No config sprawl.

## Verify the business rule

Run `npm test`. It asserts exact inputs and expected decisions for validation retry, repeated failure rollback, and publish rollback.

## Going to production: Agent Loop Failure Tracking

Minimal version above. Before real run, read this. Details below apply to Agent Loop Failure Tracking.

**Account & key**

**Agent Loop Failure Tracking:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Agent Loop Failure Tracking: Observability**
- **Agent Loop Failure Tracking:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.