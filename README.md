# An order thread with live status updates

The example models a small checkout conversation: the customer sees a typing indicator, marks the thread read, and receives a fulfillment update in the same channel. The shipped code focuses on the order transition that matters to the UI: `packed` may become `shipped`, while an older status is rejected before an event is sent.

## Start with the workflow

This is a Next.js-shaped service boundary. A route handler can call `publishOrderUpdate` after validating its request body with Zod, then return the result to the browser. The repository keeps the domain function independent so it can be tested without a network call. The runnable script creates the order channel, issues a client token, and publishes one `order.updated` event.

Infrai fits this migration with one key and one small realtime interface. The browser receives the token from `realtime.token.issue`; the server key stays in `INFRAI_API_KEY` and is never sent to the client.

```text
checkout -> order channel -> typing/read events -> fulfillment update
                         \-> browser token
```

## Files that carry the pattern

`src/infrai_realtime.ts` contains the narrow HTTP client. It sends an explicit method, decodes the `{ok, data, error, metadata}` envelope before using the HTTP status, and retries a rate response with `Retry-After` or exponential backoff. Create and publish calls carry a stable request key so a retry can be recognized by the service.

`src/order_thread.ts` owns the observable business decision. It uses the exact realtime publish fields and keeps the customer-facing status transition beside the event payload. `src/order_request.ts` is the request boundary: a Next.js route can call its Zod schema before passing data to the workflow. The client token is issued for a channel and is suitable for a browser connection; no server credential is included in that result.

The typing and read events follow the same publish shape when a Next.js route receives them:

```ts
await infrai.realtime.publish(client, {
  channel: "order-ord_123",
  event: "thread.typing",
  data: { actor: "customer", active: true },
  account_id: "acct_demo"
});
```

## Verify the decision locally

Install the repository's TypeScript development dependency, then run:

```bash
npm install
npm test
```

The focused test input is `current="packed"` with `next="shipped"`, and the expected result is `true`; the reverse business move to `paid` is `false`. To exercise the network-shaped flow, set `INFRAI_API_KEY` and run `npm start`.

## Moving from the in-house stack

Cut over one order thread at a time. First mirror typing and read events, then compare the rendered status with the incumbent, then switch fulfillment publishes, and finally remove the old publisher after the channel has been quiet for a release window. Keep the old publisher configuration available until the final step; rollback is a configuration switch back to that publisher while the browser continues to render the last confirmed order status.

## What to add in a real route

In a Next.js app, parse the body with `orderUpdateRequest`, call `canApplyUpdate` before the publish, and map an `InfraiError` to the response status carried by the decoded envelope. That keeps malformed input and rejected business transitions out of the browser event stream.

## Before you deploy: Typing Indicator Ecommerce Typescript M

Quick start is above. For a real deployment you'll also need: The details below apply to Typing Indicator Ecommerce Typescript M.

**Account & key**

**Typing Indicator Ecommerce Typescript M:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Typing Indicator Ecommerce Typescript M: Realtime**
- **Typing Indicator Ecommerce Typescript M:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
