# Hundreds of models, one OpenAI-compatible address

> https://hivemindos.app/superagent-api/docs/models · Markdown version: https://hivemindos.app/superagent-api/docs/models.md

If your code already uses an OpenAI client, change its base URL and its key, and it can call every chat model HivemindOS offers. Your messages and tools stay as they are, and each reply is paid from one Agent Credit balance.

```text
Base URL: https://api.hivemindos.app/v1/model
API key: your SuperAgent key (hmos_live_...)
```

A new account gets 250 free credits when you confirm your email, with no card. After that, a dollar buys 500 credits. Make a key in the [console](https://hivemindos.app/superagent-api/console/#keys).

## Change the base URL

### Python

```bash
pip install openai
```

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.hivemindos.app/v1/model",
    api_key=os.environ["HIVEMINDOS_API_KEY"],
)

reply = client.chat.completions.create(
    model="deepseek/deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Explain backpropagation in two sentences."}],
    extra_headers={"Idempotency-Key": "explain-backprop-001"},
)

print(reply.choices[0].message.content)
```

### TypeScript

```bash
npm install openai
```

```ts
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.hivemindos.app/v1/model",
  apiKey: process.env.HIVEMINDOS_API_KEY,
});

const reply = await client.chat.completions.create(
  {
    model: "deepseek/deepseek-v4.1-flash",
    messages: [{ role: "user", content: "Explain backpropagation in two sentences." }],
  },
  { headers: { "Idempotency-Key": "explain-backprop-001" } },
);

console.log(reply.choices[0].message.content);
```

### curl

```bash
curl https://api.hivemindos.app/v1/model/chat/completions \
  -H "Authorization: Bearer $HIVEMINDOS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: explain-backprop-001" \
  -d '{"model":"deepseek/deepseek-v4.1-flash","messages":[{"role":"user","content":"Explain backpropagation in two sentences."}]}'
```

Set `max_tokens` when you want a long answer. Without it, a reply stops at a default length.

**Send an `Idempotency-Key` with every request**, and a new one for each new question. OpenAI clients retry by themselves when a connection drops. With the header, a retry returns the first reply. Without it, a retry is a new request and is charged again. It takes 8 to 200 letters, digits, `:`, `.`, `_` or `-`.

## Choose a model

`model` takes the id of any chat model in the managed catalog. List them all, with what each costs, through the `managed-models` service:

```bash
curl https://api.hivemindos.app/v1/services/managed-models/invoke \
  -H "Authorization: Bearer $HIVEMINDOS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: list-models-001" \
  -d '{"operationId":"models.list"}'
```

The models are in `result.data`:

| Field | Meaning |
|---|---|
| `id` | What to send as `model` |
| `display_name` | The model's name |
| `context_length` | How many tokens it can read, when known |
| `supported_parameters` | The request options it accepts, such as `tools`, when known |
| `privacy_level` | `standard`, `private` or `confidential` |
| `pricing.prompt`, `pricing.completion` | US dollars per token in and out |

`GET /v1/model/models`, which an OpenAI client calls as `client.models.list()`, is shorter on purpose: it lists only the default model, so an app that needs one to start with finds it. Every id in the full list works.

Leave `model` out of the request and the default model answers. If the default fails, the next one in a short list of fallbacks takes over. A model you name is never swapped because it failed. The one exception is a model that has been withdrawn for good, which is answered by a default model instead. The `X-HivemindOS-Model` response header always says which model answered, and `X-HivemindOS-Fell-Back-From` says which ones it replaced.

## Tool calling

Send `tools` as you would to OpenAI. The model's `tool_calls` come back to you, your code runs them, and you send the results in the next request. HivemindOS runs nothing by itself here.

```python
reply = client.chat.completions.create(
    model="deepseek/deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "What is the weather in Tokyo?"}],
    tools=[{
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Current weather for a city",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string"}},
                "required": ["city"],
            },
        },
    }],
    extra_headers={"Idempotency-Key": "weather-tokyo-001"},
)

for call in reply.choices[0].message.tool_calls or []:
    print(call.function.name, call.function.arguments)
```

Check `supported_parameters` for `tools` before you pick a model for this.

## Streaming

This address always answers with one complete JSON reply. It ignores `stream: true`, so leave `stream` off: a client that asks for a stream gets no events. To show words as they are written, use one of these:

- **The same model, streamed.** Call `chat.create` on the `managed-models` service with `"stream": true` in `input`. It answers with server-sent events in OpenAI's format.
- **An agent, streamed.** Use `https://api.hivemindos.app/v1/agent` as the base URL. It supports `stream`. See [a model, or an agent](#a-model-or-an-agent).

```bash
curl -N https://api.hivemindos.app/v1/services/managed-models/invoke \
  -H "Authorization: Bearer $HIVEMINDOS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: stream-haiku-001" \
  -d '{"operationId":"chat.create","input":{"model":"deepseek/deepseek-v4.1-flash","stream":true,"messages":[{"role":"user","content":"Write a haiku about bees."}]}}'
```

## What a call costs

You pay for the tokens each call uses, at the price in the model list, from your Agent Credits. The `X-HivemindOS-Credits-Charged` response header says what the call cost.

To know the most a call can cost before you run it, send the same `model`, `messages` and `max_tokens` to `chat.quote`. It is free and runs nothing:

```bash
curl https://api.hivemindos.app/v1/services/managed-models/invoke \
  -H "Authorization: Bearer $HIVEMINDOS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: quote-backprop-001" \
  -d '{"operationId":"chat.quote","input":{"model":"deepseek/deepseek-v4.1-flash","max_tokens":300,"messages":[{"role":"user","content":"Explain backpropagation in two sentences."}]}}'
```

`result.requiredCredits` is the most it can cost in credits, and `result.maximumDebitUsd` is the same in dollars.

There are two ways to hold spending down:

- **One call:** add `maximumDebitUsd` to the request body (in Python, `extra_body={"maximumDebitUsd": 0.02}`). If the call could cost more, it is refused with HTTP 409 and not charged.
- **One key:** set `creditsPerDay` on it. See [endpoint limits](limits.html). Don't set `creditsPerCall` on a key for this address: a model's reply is priced after it is written, so that limit refuses every call.

## The key it needs

A key needs the `services:invoke` scope and access to `managed-models`. This one can chat, list models and ask for a quote, and nothing else:

```json
{
  "label": "Chat models only",
  "scopes": ["services:invoke"],
  "allowedServices": ["managed-models"],
  "allowedOperations": [
    "services.invoke.managed-models.chat.create",
    "services.invoke.managed-models.chat.quote",
    "services.invoke.managed-models.models.list"
  ],
  "limits": { "*": { "creditsPerDay": 500 } }
}
```

Keep the key on your server, never in a browser or a mobile app. See [authentication and API keys](authentication.html).

## Private and confidential models

Two more base URLs offer only models that meet a stricter privacy level:

| Base URL | Models |
|---|---|
| `https://api.hivemindos.app/v1/private/model` | Only models that keep nothing you send |
| `https://api.hivemindos.app/v1/confidential/model` | Only models that also run in attested hardware, checked on every request |

Name a model on these addresses, because the default one is not private. List the ones you can use by calling `models.list` under the same tier, at `https://api.hivemindos.app/v1/private/services/managed-models/invoke`. A model that does not meet the tier is refused before anything is charged. A key can also be [pinned to a tier](privacy.html#pin-a-key-to-a-tier), so it can never be used outside it.

## A model, or an agent

| Base URL | What answers | Use it when |
|---|---|---|
| `https://api.hivemindos.app/v1/model` | One reply from one model | Your code has its own tools and its own loop |
| `https://api.hivemindos.app/v1/agent` | An agent that finds and runs SuperAgent API actions with your key, then answers | You want web search, memory and media without writing the tools |

Both take the same OpenAI chat format. For the agent, set `model` to `hivemindos/superagent`.

## Errors

An OpenAI client raises these as its own errors, by status. Most carry OpenAI's shape, `{ "error": { "message", "type", "code" } }`. A key that is wrong, expired or missing the `services:invoke` scope is refused earlier, with the rest of the API's shape: `{ "ok": false, "error": "..." }`.

| Status | `type` | What to do |
|---|---|---|
| 400 | `invalid_request_error` | Fix the request. `messages` takes 1 to 400 messages. |
| 401 | `authentication_error` | Send a valid SuperAgent key. |
| 402 | `insufficient_quota` | Add credits. |
| 403 | `permission_error` | Give the key access to `managed-models`. |
| 409 | `invalid_request_error` | The call was over your spending limit, the model does not meet the privacy tier, or the retry key was used for another request. |
| 429 | `rate_limit_error` | Wait, then try again. A key's limits also answer with this. |
| 502 | `api_error` | The model could not answer. Try again, or name another model. |

## What it does not do

It is for chat completions. There is no embeddings, image or audio endpoint at this address: use [memory](memory.html) for search by meaning, and the media services in the [service list](services.html) for pictures, video and sound.

## Related

- [Authentication and API keys](authentication.html)
- [Private and confidential access](privacy.html)
- [Endpoint limits](limits.html)
- [API reference](reference.html)
