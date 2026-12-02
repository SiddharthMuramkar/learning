# GPT-6.2 for the Tutor: what it offers and how to call it

Research for issue #3. Checked 2026-12-02 against OpenAI's and Vercel's own docs, plus Vercel's live model catalog. Prices are USD per 1 million tokens, Standard processing, short context (272K input tokens or fewer) unless noted.

## TL;DR

- **No model is called just "GPT-6.2".** OpenAI released two models on its API under that name: **`gpt-6.2-sol`** ("efficient, versatile model for everyday work") and **`gpt-6.2-astra`** ("frontier model for your hardest projects") [2][3][4]. Both are live on the OpenAI API and on Vercel AI Gateway as `openai/gpt-6.2-sol` and `openai/gpt-6.2-astra` [12].
- **Price:** Sol costs $2 input, $0.10 cached input, $10 output. Astra costs $8, $0.40 and $40, so it is 4x Sol on every line [1].
- **Both models** have a 1.05M-token context window and up to 128K output tokens. Both support streaming, function (tool) calling, strict Structured Outputs and prompt caching, on the Responses, Chat Completions and Batch endpoints [3][4]. With GPT-6.2, **tool calling only works through the Responses API** [5]. The AI SDK uses that API by default [22].
- **Speed** (Vercel Gateway live data, OpenAI endpoint, one-hour p50): Sol takes about **0.8 s to first token and streams ~124 tokens/s**. Astra takes about **1.0 s and streams ~71 tokens/s** [12]. For live Widgets, Sol is about 1.7x faster as well as 4x cheaper.
- **Cost per Lesson** (15 minutes, ~20 Tutor turns, 5 Widgets, prompt caching on): **Sol ≈ $0.20 at `low` reasoning effort and ≈ $0.45 at `medium`**. Astra ≈ $0.85 and ≈ $1.75. A long, heavy Lesson tops out near $0.85 on Sol and $3.35 on Astra. Output tokens, including hidden reasoning, are most of the bill (see the [cost section](#cost-per-lesson-estimate)).
- **Both Vercel paths are supported.** The AI SDK (v7, current) routes a plain `"openai/gpt-6.2-sol"` string through AI Gateway automatically [21][24]. The Gateway adds **no markup** [13].

### Recommendation

1. **Use `gpt-6.2-sol` for the Tutor.** Start at reasoning effort `low` and raise it to `medium` only if teaching quality falls short in testing. Treat **Astra as an upgrade to test later**, not the default: it costs 4x as much and streams more slowly, and explaining finance to a general audience is not one of the "hardest projects" Astra exists for [2][5].
2. **Make Widgets typed tool calls into a fixed library of pre-built components; don't have the model write Widget code.** The Tutor calls something like `showWidget({ kind, props })` with a strict schema. That keeps each Widget at ~200–500 output tokens, about 3–6 s on Sol. Letting the model write Widget code means thousands of tokens and 20 s or more. If Widgets still feel slow, you can move Widget props to `gpt-6.1-terra` or `gpt-6-luna` at effort `none`. They are faster and cheaper, but they are not GPT-6.2 models, and the 6.2 models reject `none` [6].
3. **Call the model through Vercel AI Gateway, not a direct OpenAI key.**
   - On Vercel deployments it authenticates with an automatic OIDC token, so production holds no long-lived OpenAI secret [19][21].
   - It adds zero markup [13].
   - It fails over between the OpenAI, Azure and Bedrock endpoints that serve the same model [12][15].
   - It shows TTFT, token and spend dashboards, and supports budgets that cap spend [17].
   - Two settings to add: a per-Lesson `sessionId`, so the conversation stays on the provider holding its prompt cache [15], and zero-data-retention, or `order: ['openai','azure']`, to keep traffic off the Bedrock endpoint, which is the one without ZDR [12][13].
4. **Skip Fast and Ultrafast for the MVP.** Fast costs 2x. Ultrafast costs 3x until 2027-02-28 and 6x after that [1][3].

## 1. Model names and availability

| | `gpt-6.2-sol` | `gpt-6.2-astra` |
|---|---|---|
| OpenAI positioning | "Our go-to model for everyday work, from coding to powering agents at scale" [3] | "Our most capable model for your hardest projects, from start to finish" [4] |
| Context window / max input / max output | 1,050,000 / 922,000 / 128,000 [3] | 1,050,000 / 922,000 / 128,000 [4] |
| Knowledge cutoff | 2026-06-01 [3] | 2026-05-18 [4] |
| Endpoints | Responses, Chat Completions, Batch. No Realtime [3] | Responses, Chat Completions, Batch. No Realtime [4] |
| Reasoning effort | `low` / `medium` / `high` / `xhigh` / `max`. **`none` is rejected** [6][12] | same [6][12] |
| AI Gateway slug | `openai/gpt-6.2-sol` (served by openai, azure, bedrock) [12] | `openai/gpt-6.2-astra` (served by openai, azure, bedrock) [12] |

- OpenAI's announcement gives the API names as `gpt-6.2-astra` and `gpt-6.2-sol` [2]. Vercel's catalog dates the release to 17 November 2026 [12].
- The pricing page also lists industry-tuned versions (`gpt-6.2-astra-law`, `gpt-6.2-astra-healthcare`, `gpt-6.2-sol-healthcare`). There is **no finance version** [1].
- Other current OpenAI models worth knowing as cheaper fallbacks are `gpt-6.1-terra` ($1 / $5) and `gpt-6-luna` ($0.10 / $0.50). Both accept reasoning effort `none` [1][12].
- OpenAI's migration guide says: "Use GPT-6.2 Astra for the most demanding tasks or GPT-6.2 Sol for complex work at lower cost" [5].
- Safety: both models launched with tighter safeguards on cyber and bio requests [2]. Nothing in the announcement targets finance, so a finance Tutor is unlikely to hit these refusals, though OpenAI does not say so explicitly.

## 2. Pricing (OpenAI list price, per 1M tokens)

| Model | Input | Cached input (read) | Cache write (30-min TTL) | Output |
|---|---|---|---|---|
| gpt-6.2-astra | $8.00 | $0.40 | $10.00 | $40.00 |
| gpt-6.2-sol | $2.00 | $0.10 | $2.50 | $10.00 |
| gpt-6.1-terra | $1.00 | $0.05 | $1.25 | $5.00 |
| gpt-6-luna | $0.10 | $0.01 | $0.125 | $0.50 |

Source: [1]. AI Gateway charges exactly these rates [12][13].

- **Long context:** requests over 272K input tokens cost 2x on input and 1.5x on output [1]. A Lesson stays far below this, at roughly 10–30K tokens of context.
- **Batch:** 50% of Standard. It is useful for offline jobs such as drafting Lesson content, but not for live chat [1].
- **Flex:** not offered for GPT-6.2 [1][5].
- **Fast** (formerly "Priority"): 2x Standard [1][3][11].
- **Ultrafast:** 3x Standard until 2027-02-28, then 6x (list price). It is US-only for GPT-6.2 [1][3][10].
- **Data-residency (regional) endpoints:** +10% [1].
- **Reasoning tokens:** they are hidden, but they are billed as output and count against the context window [6].

## 3. Latency (time to first token, tokens/sec)

OpenAI does not publish TTFT or tokens/sec for GPT-6.2 [2][3][4]. The only primary data is Vercel AI Gateway's live per-endpoint metrics: a snapshot of the last hour on 2026-12-02, so treat it as indicative [12]. The Gateway's routing docs treat "latency" as TTFT (its `sort: 'ttft'` option) [15].

| Model (endpoint) | Latency p50 / p95 | Throughput p50 |
|---|---|---|
| gpt-6.2-sol (openai) | 0.84 s / 3.37 s | 124 tok/s |
| gpt-6.2-sol (azure) | 1.86 s / 19.9 s | 155 tok/s |
| gpt-6.2-sol (bedrock) | 1.82 s / 19.7 s | 135 tok/s |
| gpt-6.2-astra (openai) | 1.01 s / 2.08 s | 71 tok/s |
| gpt-6.2-astra (bedrock) | 1.09 s / 1.62 s | 64 tok/s |
| gpt-6.1-terra (openai) | 0.65 s / 5.41 s | 197 tok/s |
| gpt-6-luna (openai) | 0.73 s / 3.41 s | 185 tok/s |

**Widget arithmetic (my estimate, not measured):** time ≈ TTFT + (reasoning tokens + visible tokens) ÷ throughput.

| Widget type | Sol | Astra |
|---|---|---|
| Props-only, ~400 tokens of JSON plus ~300 reasoning tokens at `low` | ≈ 0.8 + 700/124 ≈ **6 s** | ≈ 1.0 + 700/71 ≈ **11 s** |
| Code-writing, ~2,500 tokens | ≈ **20+ s** | ≈ **35+ s** |

- Streaming hides part of this delay. The AI SDK streams partial tool input, so the UI can draw a Widget skeleton during the `input-streaming` state and fill it in at `input-available` [23].
- OpenAI's reasoning guide suggests asking the model for a short visible preamble first, which brings the first visible token sooner [6].
- **Fast mode** advertises "up to 2.5× faster" [11]. **Ultrafast** is "the fastest service tier", with no published multiplier for GPT-6.2 [10].

## 4. Capabilities that matter for the Tutor

- **Tool (function) calling:** supported [3][4]. **GPT-6.2 requires the Responses API for tool calling.** Chat Completions works for plain chat only [5]. The AI SDK's `openai('…')` uses the Responses API by default [22]. The Gateway catalog lists `tools` and `tool_choice` as supported on all three GPT-6.2 endpoints [12].
- **Structured Outputs:** this is what makes Widget props reliable.
  - With `strict: true`, OpenAI guarantees that completed, non-refusal output matches your JSON Schema [8].
  - Every field must be `required`, objects must set `additionalProperties: false`, and the root must be an object.
  - Size limits: up to 10 levels of nesting, 5,000 properties and 1,000 enum values in total [8].
  - The first request with a new schema has extra latency; later requests don't [8].
  - Refusals arrive in a separate `refusal` field [8].
  - The AI SDK's OpenAI provider defaults to `strictJsonSchema: true` [22].
- **Streaming:** supported [3][4]. Structured output and function-call arguments can be streamed and parsed as they arrive. Check the final response status, though: text deltas don't mean the response completed [8].
- **Prompt caching** (GPT-5.6 and later, including 6.2) [7]:
  - It is on by default ("implicit") once a prompt reaches **1,024 tokens**.
  - The cache lasts 30 minutes by default, or 12 hours if you ask (12-hour writes cost 2.5x input).
  - Cache writes cost 1.25x input. **Cache reads on GPT-6.2 cost 0.05x input, a 95% discount.**
  - Practical rules:
    - Put stable content first: Tutor persona, Lesson Steps, Widget tool definitions.
    - Append turns instead of rewriting history, and keep the tool list the same on every turn.
    - Don't put reusable text in the top-level `instructions` field. On GPT-6.2 it sits past the cache breakpoint and is billed uncached on every request; use a leading `developer` message instead [7][5]. The AI SDK already turns `system` into a `developer` message for reasoning models [22].
- **Sampling knobs:** GPT-6 and later reject `temperature`, `top_p` and `logprobs`. The AI SDK drops them and shows a warning [5][22]. "Simplify when the Learner struggles" therefore has to come from the prompt or the Lesson logic, not from a temperature setting.
- **Inputs:** both models accept text, images and files. Both have built-in Responses tools (web search, file search, code interpreter, MCP and more) that the MVP doesn't need [3][4][12].

## 5. Rate limits (direct OpenAI key)

OpenAI renamed its usage tiers: they are now Free, Build, Launch and Grow. Your org moves up automatically as its **total credit purchases** grow [9].

| Tier | Qualifies at | Monthly usage cap | GPT-6.2 Sol / Astra limits (Standard) |
|---|---|---|---|
| Free | allowed geography | $100 | not listed for GPT-6.2 [3][4][9] |
| Build | $5 purchased | $500 | 5,000 RPM / 1M TPM [3][4] |
| Launch | $100 purchased | $5,000 | 10,000 RPM / 4M TPM [3][4] |
| Grow | $500 purchased | $200,000 | 15,000 RPM / 40M TPM [3][4] |

Source: tier rules [9], per-model limits [3][4].

- Limits apply per organization and per project. Some model families share one limit [9].
- Fast mode counts against the same limit as Standard. Ultrafast has separate limits, and OpenAI hasn't published defaults for GPT-6.2 [10][11].
- **What this means for the MVP** (my arithmetic):
  - At Build tier, 1M TPM ÷ ~11K tokens per request ≈ 90 requests a minute. A Learner sends about 2 requests a minute, so that is roughly 40–50 Learners at the same time.
  - The $500 monthly cap covers about 1,100–2,400 Sol Lessons.
  - Moving to Launch takes $100 of cumulative purchases.

**Through AI Gateway:**

- The free tier has lower limits per model and covers only some models; it is unclear whether GPT-6.2 is one of them.
- Buying any credits moves your team to the paid tier, which removes the Gateway's own limits [13][14].
- The upstream provider's limits still apply [14].
- A `429` can come from the Gateway or from the provider. The AI SDK retries twice by default [14].

## 6. Vercel AI SDK and AI Gateway support

- **AI SDK:** the current release is `ai@7.0.187`, with `@ai-sdk/openai@4.0.127` and `@ai-sdk/gateway@4.0.160` [24].
  - With a `creator/model` string (`model: 'openai/gpt-6.2-sol'`), the SDK uses AI Gateway automatically [21].
  - With `@ai-sdk/openai` (`openai('gpt-6.2-sol')`), it calls OpenAI directly over the Responses API [22].
  - The OpenAI provider's docs mention GPT-6.2 by name. Example: GPT-6.2 Astra and Sol "do not support `'none'`" reasoning effort [22].
  - OpenAI settings pass through `providerOptions.openai`, for example `reasoningEffort`, `serviceTier`, `promptCacheOptions` and `textVerbosity` [22][21].
- **Building blocks for the Tutor:**
  - On the server, `streamText` with `tools` in a Next.js route handler.
  - On the client, `useChat`, which renders typed tool parts through the states `input-streaming`, `input-available` and `output-available` [23].
- **AI Gateway:** lists `openai/gpt-6.2-sol` and `openai/gpt-6.2-astra`, each served by openai, azure and bedrock endpoints. It also lists `-fast` slugs at Fast-mode prices [12].
- **Docs lag:**
  - Vercel's service-tier page, last updated 2026-09-10, still says Ultrafast is "currently available for GPT-6 Astra" [18].
  - The AI SDK OpenAI page says `ultrafast` is only for gpt-5.6-sol [22].
  - Meanwhile OpenAI [10] and the Gateway price catalog [12] both list Ultrafast for GPT-6.2.
  - Not a blocker, since the MVP shouldn't use Ultrafast. It does show that new OpenAI-only features reach Gateway docs late.

## 7. Gateway vs direct OpenAI key

| | Vercel AI Gateway (Vercel's credentials) | Direct OpenAI key |
|---|---|---|
| **Token price** | OpenAI list price, **zero markup**. You pay any payment-processing fees [13] | OpenAI list price [1] |
| **Billing** | Buy AI Gateway Credits in Vercel, with optional auto top-up; it shows up on the Vercel bill [13] | Prepaid credits on OpenAI. Tier and monthly cap depend on total purchases [9] |
| **Keys / secrets** | On Vercel deployments, **OIDC is automatic: no API key stored at all**. Locally, `vercel env pull` writes a `VERCEL_OIDC_TOKEN` that lasts 12 hours, or set `AI_GATEWAY_API_KEY` [19][21] | `OPENAI_API_KEY` stored as a Vercel env var (mark it Sensitive). You rotate it yourself |
| **Fallbacks** | Automatic failover across providers serving the same model (openai, azure, bedrock). Optional `order`/`only`, model fallback chains (`models: [...]`), per-provider timeouts [15][16] | None built in. You write your own retries |
| **Prompt-cache safety** | `sessionId` keeps a conversation on the provider holding its cache [15] | Single provider, so not an issue |
| **Observability** | Built-in dashboard per team and project: requests by model, TTFT, tokens, spend. Request logs and a generation lookup API. Custom Reporting by user or tag (Pro, $0.075 per 1K tag writes) [17][13] | OpenAI usage dashboard. Anything else you build yourself |
| **Spend caps** | Budgets per team, project, API key or user, refreshed daily, weekly or monthly [17] | OpenAI project or org limits |
| **Rate limits** | Paid tier removes the Gateway's limits; provider limits still apply [14] | Your org's tier limits [3][9] |
| **Newest OpenAI features** | Sometimes lag (see the docs-lag note in §6); some provider-run tools need your own key [21] | Available on day one |
| **Data handling** | The Bedrock endpoint for GPT-6.2 has no ZDR flag. Ask for ZDR per request (free on Pro) or set `order`/`only` [12][13] | OpenAI's data controls |

- **BYOK middle ground:** you can store your OpenAI key in AI Gateway and keep Gateway routing and observability, with no markup [20][13].
- BYOK needs purchased Gateway credits. If your key fails, the Gateway falls back to Vercel's keys by default and bills that to your credits.
- Gateway budgets **don't count BYOK spend** [13].
- Not worth it for the MVP. It makes sense later if you want OpenAI volume discounts or OpenAI tier history.

## Cost-per-Lesson estimate

**Assumptions** (mine; adjust once real Lessons exist):

- 20 Tutor turns in a 15-minute Lesson, 5 of them showing a Widget.
- Each Widget turn costs one extra model step: the tool call, then the continuation.
- 6,000-token stable prefix: Tutor persona, Lesson Steps, Widget tool schemas.
- Each Learner message is ~100 tokens. Each visible Tutor reply is ~250 tokens. Widget props are ~400 tokens and the tool result ~100.
- Hidden reasoning of ~300 tokens per step at `low` and ~1,200 at `medium`. OpenAI only says reasoning ranges from "a few hundred to tens of thousands" of tokens [6], so this is the shakiest assumption.
- Caching is implicit with a 30-minute TTL: new tokens billed at the write rate, the repeated prefix at the read rate [7].

That adds up to about 268K input tokens (mostly cache reads) and 14.5K output tokens per Lesson at `low` effort.

| Scenario | gpt-6.2-sol | gpt-6.2-astra | gpt-6.1-terra | gpt-6-luna |
|---|---|---|---|---|
| Baseline, `low` effort, cached | **$0.21** | $0.83 | $0.10 | $0.01 |
| `medium` effort, cached | **$0.43** | $1.73 | $0.22 | $0.02 |
| `low` effort, **no** cache hits | $0.68 | $2.72 | $0.34 | $0.03 |
| Code-writing Widgets (2,500 tokens each), `low` | $0.35 | $1.41 | $0.18 | $0.02 |
| Heavy: 40 turns, 8 Widgets, `medium` | $0.84 | $3.35 | $0.42 | $0.05 |

**What drives the cost:**

1. **Output tokens dominate.** Visible and reasoning tokens together are about 70% of the Sol baseline. So reasoning effort is the biggest cost lever, and Sol over Astra is the second.
2. **Caching cuts input cost about 8x, and the whole Lesson about 3x.** Keep the prefix stable.
3. **Over 1,000 Lessons a month**, Sol at `low` costs about $210 and Astra about $830.

## Open questions / verify in a spike

- **Confirm end-to-end** that `streamText` → AI Gateway → `openai/gpt-6.2-sol` streams tool calls and strict-schema Widget props correctly. Measure real TTFT, Widget latency and reasoning-token counts, then rerun the cost table with the real numbers.
- **Free tier:** check whether GPT-6.2 is in the AI Gateway free tier, and how big the free monthly credit is. The pricing page says only "a subset of models" [13].
- **Ultrafast through the Gateway:** check whether it works for GPT-6.2, given the docs lag in §6. This only matters if you later want sub-second Widgets.
- **Fail-over vs caching:** check how much provider fail-over (openai → azure) costs in cache misses during a single Lesson, even with `sessionId`.

## Sources

1. OpenAI, API pricing: https://developers.openai.com/api/docs/pricing
2. OpenAI, "Introducing GPT-6.2 Astra and Sol": https://openai.com/index/introducing-gpt-6-2-astra-sol
3. OpenAI, model page `gpt-6.2-sol`: https://developers.openai.com/api/docs/models/gpt-6.2-sol
4. OpenAI, model page `gpt-6.2-astra`: https://developers.openai.com/api/docs/models/gpt-6.2-astra
5. OpenAI, latest-model / migration guide: https://developers.openai.com/api/docs/guides/latest-model
6. OpenAI, reasoning guide: https://developers.openai.com/api/docs/guides/reasoning
7. OpenAI, prompt caching guide: https://developers.openai.com/api/docs/guides/prompt-caching
8. OpenAI, Structured Outputs guide: https://developers.openai.com/api/docs/guides/structured-outputs
9. OpenAI, rate limits guide: https://developers.openai.com/api/docs/guides/rate-limits
10. OpenAI, Ultrafast mode: https://developers.openai.com/api/docs/guides/ultrafast-mode
11. OpenAI, Fast mode: https://developers.openai.com/api/docs/guides/fast-mode
12. Vercel AI Gateway model catalog (live per-endpoint pricing, capabilities, latency and throughput, queried 2026-12-02 through Vercel's catalog tools): https://vercel.com/ai-gateway/models
13. Vercel, AI Gateway pricing: https://vercel.com/docs/ai-gateway/pricing
14. Vercel, AI Gateway rate limits: https://vercel.com/docs/ai-gateway/rate-limits
15. Vercel, provider routing and fallbacks: https://vercel.com/docs/ai-gateway/models-and-providers/provider-options
16. Vercel, model fallbacks: https://vercel.com/docs/ai-gateway/models-and-providers/model-fallbacks
17. Vercel, observability and spend: https://vercel.com/docs/ai-gateway/observability-and-spend
18. Vercel, service tiers: https://vercel.com/docs/ai-gateway/models-and-providers/service-tiers
19. Vercel, authentication / OIDC: https://vercel.com/docs/ai-gateway/authentication-and-byok and https://vercel.com/docs/ai-gateway/authentication-and-byok/oidc
20. Vercel, BYOK: https://vercel.com/docs/ai-gateway/authentication-and-byok/byok
21. AI SDK, AI Gateway provider: https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway
22. AI SDK, OpenAI provider: https://ai-sdk.dev/providers/ai-sdk-providers/openai
23. AI SDK, chatbot tool usage and generative UI: https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-tool-usage and https://ai-sdk.dev/cookbook/next/render-visual-interface-in-chat
24. npm registry (`npm view`, 2026-12-02): https://www.npmjs.com/package/ai, https://www.npmjs.com/package/@ai-sdk/openai, https://www.npmjs.com/package/@ai-sdk/gateway
