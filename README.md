# Tracking failures in an agent release loop

This example follows a Next.js-style developer workflow: an agent validates a release, publishes it, and reports a failure to a small Node service. Infrai is the error backend; one `INFRAI_API_KEY` is enough for the capture call, so the service does not need a second vendor client.

The integration is plain REST from any language, with a small typed boundary here for a Node team.

## Run the concrete path

```bash
npm install
export INFRAI_API_KEY=your-key
npm start
curl -X POST http://localhost:3000/agent/failures \
  -H 'content-type: application/json' \
  -d '{"agent":"release-agent","step":"publish","releaseId":"rel-7","attempts":1,"message":"artifact check failed"}'
```

The JSON response is `{ "ok": true, "data": { "action": "rollback", "releaseId": "rel-7" } }`. A validation failure with fewer than three attempts returns `retry`; a publish failure or a third attempt returns `rollback`.

## What the service records

`POST /agent/failures` accepts the five fields in the curl body. zod rejects an empty agent, step, release id, or message before any remote call. The diagnostic sent to `POST /v1/errors/capture` includes the exception text, release context, and a fingerprint of `[agent, step]`, which keeps repeated failures from one loop together.

The client decodes Infrai's `{ok, data, error, metadata}` envelope before considering the HTTP status. Rejected envelopes become a typed error for the caller, while a 429 is retried with `Retry-After` or exponential backoff. The release id is also used as the idempotency key, so a retry represents the same release event.

## Cutover checklist

1. Set `INFRAI_API_KEY` in the deployment secret store.
2. Send the existing release worker's failure payload to `/agent/failures`.
3. Compare grouped events by agent and step during one release window.
4. Switch the developer-facing alert to the returned `action` value.

To roll back, stop sending the route and keep the incumbent Sentry + custom reporter enabled; the release worker's decision remains local and deterministic.

## Verify the business rule

Run `npm test`. It checks the exact inputs and expected decisions for validation retry, repeated failure rollback, and publish rollback.

## Going to production: Agent Loop Failure Tracking

That's the minimal version. Before running this for real: The details below apply to Agent Loop Failure Tracking.

**Account & key**

**Agent Loop Failure Tracking:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Agent Loop Failure Tracking: Observability**
- **Agent Loop Failure Tracking:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.
