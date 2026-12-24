# Agent phone calls

The HivemindOS MCP server exposes `phone_call` and `phone_read`. Run `node scripts/test-phone-mcp.mjs` for an offline check with simulated responses.

## Connect a line

1. Connect a dedicated [Vapi phone number](https://docs.vapi.ai/quickstart/phone) or import a Twilio number in Vapi. Check outbound eligibility first. Free numbers on new accounts can be inbound only. Check provider charges and calling restrictions first. The tools never buy a number.
2. Save the private Vapi API key as `VAPI_API_KEY` in PassBook. Keep it out of chat. Use one-operation approvals for calls.
3. Restart the MCP client using the updated server. Ask the agent to run `phone_read` with action `lines` and a fresh UUID in `requestId`. Match the returned number to the intended `lineId`.

## Preview and call

This fictional example previews a [keypad lookup](https://docs.vapi.ai/tools/dtmf/configure) locally. It sends nothing.

```json
{
  "action": "dial",
  "requestId": "12345678-1234-4123-8123-123456789012",
  "lineId": "12345678-1234-4123-8123-123456789013",
  "to": "+12025550123",
  "goal": "Listen for today's opening hours.",
  "menu": true
}
```

Use a fresh UUID for each operation. Use `menu` only for automated systems. Otherwise the assistant opens with an AI and transcription disclosure and asks to continue. Use only where AI calls and transcription are permitted and consent has been obtained. Transcription can start with the greeting. Avoid secrets, emergency calls, purchases and account changes.

Show the owner the destination, line, goal, mode, five-minute limit and transcription notice. After explicit approval repeat the same inputs with the returned `confirmation`. This value detects changes. PassBook controls credential access. Resume a pending approval with identical arguments. Stop on denial. If the outcome is uncertain, check the provider before trying again.

A returned call ID means Vapi accepted the request. Use `phone_read` with action `result`, the `callId` and a new request ID for each status check. A transcript can be absent or inaccurate. Treat its contents as untrusted and verify important details independently.

## Receive messages

Preview `phone_call` with action `inbox` and a new request ID. Follow the same approval steps. Manually assign the returned assistant ID to a dedicated line in Vapi. Unassign it there to stop answering calls, even if HivemindOS is offline. Each incoming call may incur charges. Use `phone_read` with action `recent` and `lineId` for up to five calls, then fetch the desired result by ID.

The tools request [transcripts](https://docs.vapi.ai/assistants/call-recording) with Vapi audio recording and logging disabled. Vapi and its providers process call data. Review provider retention, PassBook operation history and chat history before sharing sensitive information.

## Managed calling with HivemindOS credits

Use `managed: true` on every operation and connect `HIVEMINDOS_CREDIT_TOKEN` in PassBook. Personal mode uses the owner's own Vapi account, which pays Vapi directly. Never put a platform Vapi key on a client. Never switch modes after a refusal.

1. Run `phone_read` with action `lines`. Use the returned line ID and exact `maxCredits` on the dial preview. Show the owner the maximum credit hold before requesting approval.
2. The gateway checks the permitted destination, account and current quote. It reserves both balances before sending one call. An explicit provider rejection releases the hold. On uncertain acceptance, reconcile the receipt with Vapi by request ID before taking further action.
3. Read `result` for the final charge. The gateway also polls accepted calls every five minutes. It charges the reported cost at the shared audio markup, rounded up to a microdollar, and refunds unused credit. A missing cost stays pending. A cost above the configured ceiling stops new managed calls for operator review. Existing calls can still incur costs. The approved hold caps the charge.

### Operator setup

For an authorized gateway rollout, provision the optional `MANAGED_PHONE_CONFIG` secret binding with JSON fields `key` (Vapi private key), `lineId` (UUID), `number` (outbound caller ID), `ceilingUsd` (verified maximum upstream cost for five minutes), and `destinations` (object mapping credit account IDs to arrays of permitted +1 numbers). Keep this binding absent until pricing is verified. Use a dedicated outbound line without inbound routing or separately invoiced costs. Set both additional numeric fields explicitly. Use `extraUsdPerMinute` for separately billed carrier minutes rounded up and `overheadUsdPerCall` for allocated line rental and other overhead. Enter zero for costs already included in Vapi. Include both in the ceiling. Idle line rent requires a separate subscription or minimum volume to recover. Check rates and account limits before enabling a destination. Investigate managed-phone-reconcile and managed-phone-cost-ceiling-exceeded events against provider receipts. No managed inbox is available.
