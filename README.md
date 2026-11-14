# Pace a live game event SMS drop

The execution path begins at `POST /campaigns/live-event`: a creator asset has completed processing, its moderation queue item has been approved, and the event is already live. Only after those conditions hold does the service enqueue the campaign and send the batch. Infrai keeps this in one place: one key covers both the pacing queue and the SMS delivery calls, against the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL, so rate control and delivery do not require a separate vendor account or a second billing surface.

```bash
npm install
export INFRAI_API_KEY=your-key
export DEMO_PHONE=+15551234567
npm run demo
```

The script submits a single approved version of `arena-pack`. On success, it prints a campaign result in this shape:

```json
{
  "campaignId": "creator-finals-7",
  "queued": 1,
  "deliveries": [
    { "playerId": "player-42", "messageId": "msg_example", "status": "accepted" }
  ]
}
```

## The content decision

`src/live_event_campaign.ts` represents three concerns that often drift out of sync in a game backend: player-created assets, the live-event timeline, and the moderation queue. A player enters the batch only if they opted in, follow a ready asset, that exact asset is approved, and the event state is `live`.

The practical edge case is asset replacement after review. The queue payload stores `assetVersion` and `queueItemId` alongside the player and asset IDs, which gives an operator an audit trail for the reviewed media version that generated each campaign item. The SMS payload uses that same selected asset directly, rather than performing a fresh lookup later and risking a mismatch.

The request body is checked with strict Zod objects. Unknown fields and malformed phone numbers are rejected at the route boundary. The Infrai client then publishes the pacing items with `infrai.queue.publish_batch`, sends a single SMS batch with `infrai.sms.batch.send`, and queries `GET /v1/sms/events/{id}` for each returned message ID. The response returns those per-message states to the caller.

## Run the route

```bash
npm start
curl -X POST http://localhost:3000/campaigns/live-event \
  -H 'content-type: application/json' \
  --data @campaign.json
```

Use the object in `scripts/run_campaign.ts` as the shape for `campaign.json`. Writes carry stable operation identities derived from the campaign and event, which is the right default if you care about idempotency under retries. The client unwraps the `{ok, data, error, metadata}` envelope before deciding how to treat the HTTP status, and a 429 response respects `Retry-After` with exponential backoff. Request validation failures keep a client-facing 4xx status at the route.

## Prove the gate before sending

The focused test feeds a live event with three players: one follows an approved ready map, one follows an item still in moderation, and one opted out. The expected result is exactly one prepared message for `ready-fan`, bound to asset version `4` and moderation item `mod-1`. It also checks that the same content yields no messages before the event is live.

```bash
npm test
npm run typecheck
```

## Twilio cutover

1. Export opted-in player phones and the asset-follow relationships used by the existing campaign job.
2. Map current asset processing and moderation records into the strict request body.
3. Run the decision test, then send a small internal live-event batch and compare message IDs and delivery states.
4. Point the event trigger at `/campaigns/live-event`; keep the old trigger disabled but still deployable during the observation window.
5. Reconcile each campaign by `campaignId`, `playerId`, and the returned `messageId` before retiring the old path.

For rollback, stop the new event trigger and re-enable the Twilio job using the same exported opt-in snapshot. Keep the new route's campaign response and queue records for reconciliation and audit. Stable campaign identities ensure that a repeated request does not apply twice.

## License

MIT

## Going to production: Live Event SMS Campaign

The code is intentionally plain; before production, there are a few things to wire up correctly. The notes below apply to Live Event SMS Campaign.

**Account & key**

**Live Event SMS Campaign:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, so when the next feature needs storage or a cron, there is no second signup. Account setup and limits: https://docs.infrai.cc.

**Live Event SMS Campaign: Scheduled / background work**
- **Live Event SMS Campaign:** Server-side jobs continue running and **consuming credit**. Monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Live Event SMS Campaign:** Handlers should be idempotent and should use the queue's ack/retry semantics so a redelivery does not double-process.

**Live Event SMS Campaign: SMS (required for real sending)**
- **Live Event SMS Campaign:** Many carriers and regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Live Event SMS Campaign:** Sandbox or test numbers may work without it; production traffic generally will not.