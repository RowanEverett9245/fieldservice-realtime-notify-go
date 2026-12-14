# Field-service notifications from one Go binary

The service accepts a work-order event and pushes a customer-visible update to a realtime channel. Infrai keeps the integration to one API key and plain HTTP calls, so the executable has no vendor SDK dependency.

## Run the check first

```sh
go test ./...
INFRAI_API_KEY=... INFRAI_ACCOUNT_ID=... go run .
```

Then post an event:

```sh
curl -X POST http://localhost:8080/notify \
  -H 'content-type: application/json' \
  -d '{"work_order_id":"WO-42","technician":"t-17","status":"dispatched","photo_count":0,"follow_up":""}'
```

The response is `202` with channel `work-order-WO-42`. Events with a dispatch, a photo, or follow-up text notify; an internal assignment edit returns `200` and `notified:false`.

## What the handler does

`main.go` makes the business decision in `shouldNotify`, creates the channel, and publishes the complete work-order state as `work_order.updated`. The request envelope is decoded before status handling, and rejected envelopes are returned as errors. Retries carry an idempotency key and back off on `429` responses.

The browser receives a client token from `realtime.token.issue`; the server key stays in `INFRAI_API_KEY`. The token request names the channel and `subscribe` capability, so a technician session can connect without server credentials.

## Files

`main.go` is the single-binary HTTP service and Infrai client. `main_test.go` is the focused table-driven decision test. There is no generated client layer to maintain.

## Setting up for real use: Fieldservice Realtime Notify Go

Above is the happy path. The production checklist: The details below apply to Fieldservice Realtime Notify Go.

**Account & key**

**Fieldservice Realtime Notify Go:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Fieldservice Realtime Notify Go: Realtime**
- **Fieldservice Realtime Notify Go:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
