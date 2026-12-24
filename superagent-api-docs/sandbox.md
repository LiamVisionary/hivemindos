# Test calls in the sandbox

> https://hivemindos.app/superagent-api/docs/sandbox · Markdown version: https://hivemindos.app/superagent-api/docs/sandbox.md

The sandbox is where you try a SuperAgent API call before you have a key. Send it the body of a real call. It tells you whether the call is well formed, what it would cost, and which request to make for real.

It needs no key and charges nothing. The operation is never run, and HivemindOS does not store your input.

## Send a call to the sandbox

Send the body you would send to `POST /v1/services/{serviceId}/invoke` to the same address under `/v1/sandbox`:

```bash
curl https://api.hivemindos.app/v1/sandbox/services/web-data/invoke \
  -H "Content-Type: application/json" \
  -d '{"operationId":"web.search","input":{"query":"x402 payments"}}'
```

`GET https://api.hivemindos.app/v1/sandbox` answers with a short description and one more call to try. Find a service and its operations in the [catalog](https://api.hivemindos.app/v1/catalog).

## What the sandbox checks

It checks the operation, its path parameters and query, whether it needs a `connectionId`, the fields of an onchain read, and `maxCredits` against the price. A mistake in any of these gets the same error as the real call. The one exception is a real call that is also missing something tied to a key, such as its approval: it may name that first.

A call that passes here can still be refused. The service's own rules for `input` are not checked, because they apply when the operation runs. Neither is anything tied to a key: scopes, limits, credits, files, connections, and approvals.

## What the sandbox answers

A call that passes answers with the real envelope and more:

- `sandbox` is always `true`, `chargedCredits` is `0`, and `note` says that the operation did not run.
- `result` is always `null`. No operation has a documented example result, and the sandbox never makes one up. `returns` says in words what a real result holds, where that is documented.
- `price` is the price for your input, as `/inspect` gives it. For Media Studio's `generations.create`, both send your input to that service's free quote to price it, and for some models the quote asks the model's provider for the cost. The answer's `note` says when your input went to a quote.
- `missingInput` lists the fields the operation's published schema requires and your input leaves out. It is `null` when the operation publishes no schema.
- `realCall` is the request to make once you have a key.

The sandbox allows 600 requests a minute from one address, shared with the other [reads that take no key](limits.html#read-what-is-left).

## From the sandbox to a real call

1. Get a key: [let your agent set one up](agent-setup.html), or make one in the [console](https://hivemindos.app/superagent-api/console/#keys). You can also [pay for one call](pay-per-call.html) with no key.
2. Send the request in `realCall`, with your key and an `Idempotency-Key`.
3. Keep `maxCredits` in the body to hold the real call to the price you saw.
