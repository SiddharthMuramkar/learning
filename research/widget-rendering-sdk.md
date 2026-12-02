# Which approach and SDK should render the Tutor's live Widgets?

Research for [#2](https://github.com/SiddharthMuramkar/learning/issues/2) (feeds the prototype ticket [#8](https://github.com/SiddharthMuramkar/learning/issues/8)). Surveyed 2 December 2026 against official docs, specs, repos and the npm registry. Vocabulary follows `GLOSSARY.md`: a **Widget** is the interactive panel; "React component" below means code, not the domain concept.

## TL;DR

**Recommendation (pending the #8 prototype):** build Widgets as **our own React components**, put them on screen with the **Vercel AI SDK 7** (`ai` + `@ai-sdk/react`'s `useChat`, typed tool parts), and add **json-render** (Vercel Labs) as a second layer that lets the Tutor *compose* simpler or novel Widgets from those same polished parts. Do **not** let the model write Widget code at runtime.

- **Answer to "which SDK are we using for building the live widgets?"** The Vercel AI SDK (v7) is the backbone: it runs the Tutor, turns the Tutor's tool calls into our React Widgets, and carries the Learner's answers back to the Tutor. The Widgets themselves are hand-built with **Motion** (animation), **visx**/**Recharts** (charts) and **dnd-kit** (drag). **json-render** is the add-on for AI-composed Widgets. Confirm in #8.
- **Why not "AI writes the code"?** It is the slowest (Google's own generative-UI system "can often take a minute or two" per page) and the least reliable: on a 2026 benchmark the best model completed only 37.3% of five-turn interactive-UI sessions, and the typical failures were "controls that appear functional but are not wired to behavior", exactly the buggy-mechanics problem that sank the dev's past attempts.
- **Why this fits the product:** Lessons are fixed, ordered Steps, so most Widgets are knowable in advance. Pre-authored Widgets render instantly and are reviewable; the model is only needed to *pick*, *fill*, *simplify* and *react*. Check widgets can grade in code, so the Tutor can never mark a wrong answer right.

**Shortlist for #8** (build the same concept, e.g. the balance sheet, three ways):

1. **A: Hand-built Widget library + AI SDK tool calls** (model fills props). Expected winner on polish, speed and reliability.
2. **B: json-render composition** from a catalog of our polished primitives (model composes the Widget). Tests whether AI-composed and AI-simplified Widgets feel good enough. A2UI 1.0 is the fallback SDK for this slot.
3. **C (control only): AI-written HTML/JS in a sandboxed iframe.** A one-day spike to see the visual ceiling and measure its latency and breakage; not expected to ship.

---

## 1. What the product needs from a Widget renderer

From map [#1](https://github.com/SiddharthMuramkar/learning/issues/1) and the glossary:

| Need | Why it matters here |
| --- | --- |
| Never breaks mid-Lesson | The dev's past attempts failed on buggy, opaque mechanics. |
| Beautiful, sophisticated, fun | Widgets are the product's core novelty. |
| Rich interactivity (state, drag, animation) | Explainer widgets are played with; a balance sheet wants drag-and-drop. |
| Learner input flows back to the Tutor | The Tutor adapts to struggle; Check widgets gate each Step. |
| "Simpler version on demand" | When the Learner struggles the Tutor renders simpler Widgets. |
| Correct finance | A Check widget that mis-grades teaches wrong finance. |
| Fast first render | A chat Tutor that stalls for a minute breaks flow. |
| Beginner-friendly stack | The dev is learning Next.js/TS on Vercel while building. |

A key structural fact: **Lessons are authored ahead of time** (fixed Steps stored in Neon). That means generation can happen at *authoring* time (reviewed by the Admin) instead of at *runtime* (in front of a Learner), which changes the reliability maths for every approach below.

## 2. The three approaches at a glance

| | **A. Fixed Widget library, model fills props** | **B. Model composes from a kit of primitives** | **C. Model writes full Widget code, sandbox runs it** |
| --- | --- | --- | --- |
| Who writes the UI code | Us | Us (primitives); model writes a JSON/DSL layout | The model |
| Maturity | Highest: plain React + AI SDK tool calls, stable since AI SDK 5 | Medium: A2UI hit 1.0 (stable protocol) in Nov 2026; json-render, CopilotKit's version are pre-1.0 / experimental | Low for runtime use; research-grade and experimental hosts |
| Latency to first render | Lowest: small props payload; can render a skeleton while args stream; zero model time if the Step's Widget is pre-authored | Medium: hundreds of tokens of layout, streamed progressively | Highest: thousands of tokens; Google reports "a minute or two" |
| Reliability | Highest: strict schema-checked args into tested code | Good: catalog-constrained, validated, but layout is free-form text (not constrained decoding) | Lowest: best model 74.9% turn pass, 37.3% full 5-turn episodes |
| Visual ceiling | Highest and most consistent (bespoke, designed) | High *if* primitives are polished; layouts can look generic | High in theory, inconsistent in practice; off-brand |
| Interactivity | Unlimited (our code) | As rich as the primitives; model can't invent new mechanics | Unlimited in theory; wiring bugs common |
| Learner input → Tutor | Native (`addToolOutput`, `sendMessage`) | Actions/events wired to our handlers | Via postMessage bridge |
| "Simpler version" | Variant prop or simpler sibling Widget | Natural: recompose with fewer parts | Regenerate (slow, may break) |
| Security | No code execution | No code execution | Arbitrary JS; needs a hardened sandbox |
| Cost per Widget (illustrative, GPT-6.2 Sol) | ~$0.002 | ~$0.01 | ~$0.06 |
| Fit with AI SDK + GPT-6.2 | Native | json-render: built for it; A2UI/CopilotKit: via adapters | AI SDK 7 MCP Apps renderer (experimental) or hand-rolled iframe |

Sources and reasoning for each cell follow.

## 3. Approach A: fixed Widget library, model fills props

**How it works with the Vercel AI SDK.** "Generative UI is the process of connecting the results of a tool call to a React component" ([AI SDK: Generative UI](https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces)). Each Widget type becomes a tool with a Zod `inputSchema`; `useChat` exposes the call as a typed message part (`tool-<name>`) whose `state` moves through `input-streaming` → `input-available` → `output-available` / `output-error` (plus approval states), so the page can render a skeleton while the props are still streaming ([Chatbot Tool Usage](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-tool-usage)).

- **Learner input back to the Tutor.** Tools without a server `execute` are client-side: the Widget calls `addToolOutput({ tool, toolCallId, output })` with the Learner's answer, and `sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls` resubmits so the Tutor sees it; tools "that require user interaction" are a documented pattern ([Chatbot Tool Usage](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-tool-usage), [useChat reference](https://sdk.vercel.ai/docs/reference/ai-sdk-ui/use-chat); `addToolResult` is deprecated in favour of `addToolOutput`).
- **Reliability lever.** OpenAI strict function calling "will ensure function calls reliably adhere to the function schema, instead of being best effort"; it requires `additionalProperties: false` and all fields `required` (nullable for optional) ([OpenAI function calling](https://developers.openai.com/api/docs/guides/function-calling?api-mode=responses)). With GPT-6.2, "tool calling requires the Responses API" ([OpenAI changelog, Nov 17 2026](https://developers.openai.com/api/docs/changelog)), which is what the AI SDK OpenAI provider uses by default since AI SDK 5 ([AI SDK OpenAI provider](https://ai-sdk.dev/providers/ai-sdk-providers/openai)). So props arrive schema-valid; what can still go wrong is *semantic* (a wrong number), which our code can check.
- **Avoid the old path.** AI SDK RSC (`streamUI`) "is currently experimental and we recommend using AI SDK UI"; it can't abort streams and components "remount on `.done()`, causing them to flicker" ([Navigating the Library](https://ai-sdk.dev/docs/getting-started/navigating-the-library), [Migrating from RSC to UI](https://ai-sdk.dev/docs/ai-sdk-rsc/migrating-to-ui)).

**Assessment.**

- *Maturity:* the AI SDK is at v7 (released 25 June 2026), `ai` 7.0.187 published 1 Dec 2026, ~42.5M downloads last week, Apache-2.0 ([Vercel: AI SDK 7](https://vercel.com/blog/ai-sdk-7); [npm `ai`](https://www.npmjs.com/package/ai)).
- *Latency:* the model only emits a tool name and a small props object; with a pre-authored Widget per Step stored in Neon, the default path needs no model call at all.
- *Reliability:* the mechanics are our tested code; the model cannot break a drag interaction it never wrote.
- *Visual ceiling:* as high as our design and engineering effort. This is where "sophisticated" is won.
- *Cost of this approach is engineering time:* every new Widget type is hand-built. Mitigation: let AI help *write* Widget code at authoring time, reviewed and committed (approach C's strength, without its runtime risk).
- *Simpler versions:* a `level` / `variant` prop, or a simpler sibling Widget per Step, chosen by the Tutor.
- *Check widgets:* grading logic lives in the React component, so correctness doesn't depend on the model.

## 4. Approach B: model composes a Widget from a kit of primitives

The model emits a declarative spec (JSON or a compact DSL) naming only components from a **catalog** we register; a renderer maps it to our React components. OpenAI's own ChatGPT "Intelligent UI" (launched with GPT-6, 7 Oct 2026) works this way: "a library of native, streamable components, along with a compiler that processes the interface as the model generates it" ([OpenAI: GPT-6 and Intelligent UI](https://openai.com/index/gpt-6-for-everyone)). It is not available as an API; only ChatKit widgets and MCP-based app UI are documented for developers ([ChatKit widgets](https://developers.openai.com/api/docs/guides/chatkit-widgets), [Apps SDK: Add UI to your MCP server](https://developers.openai.com/apps-sdk/build/chatgpt-ui)).

### 4.1 json-render (Vercel Labs): best fit for this stack

- **What it is.** "You define a catalog of components and actions. AI generates JSON constrained to that catalog. Your components render the result natively ... with full type safety and no arbitrary code execution" ([json-render docs](https://json-render.dev/docs)). Catalog entries are Zod schemas plus descriptions; `catalog.prompt()` generates the system prompt ([Catalog](https://json-render.dev/docs/catalog), [repo](https://github.com/vercel-labs/json-render)).
- **AI SDK fit.** Documented inline mode for chat: `streamText` with `catalog.prompt({ mode: "inline" })`, `pipeJsonRender` splits prose from spec patches into data parts, and `useJsonRenderMessage` reads them inside `useChat` ([AI SDK integration](https://json-render.dev/docs/ai-sdk), [Generation Modes](https://json-render.dev/docs/generation-modes); the docs list "educational assistants" as an inline-mode use case).
- **Streaming.** SpecStream: JSONL lines of RFC 6902 JSON Patch ops that build the spec progressively; the `Renderer` updates as patches arrive ([Streaming](https://json-render.dev/docs/streaming)).
- **Interactivity.** State model with `$state` reads, `$bindState` two-way binding, `$cond`/`$computed` props, visibility rules, watchers, a built-in `setState` action and app-defined actions handled by an `ActionProvider`; components receive `emit` ([repo README](https://github.com/vercel-labs/json-render), [React API](https://json-render.dev/docs/api/react)). Our action handler can call the AI SDK's `sendMessage`/`addToolOutput` to tell the Tutor what the Learner did (our wiring, not a built-in).
- **Safety nets.** `Renderer` takes a `fallback` for unknown types ([React API](https://json-render.dev/docs/api/react)); devtools show spec tree, state, actions and stream ([repo](https://github.com/vercel-labs/json-render)).
- **Maturity.** "Vercel Labs" product, pre-1.0: `@json-render/core` 0.23.2 (19 Nov 2026), ~4.0M downloads last week, Apache-2.0; ships 36 prebuilt shadcn/ui components ([npm](https://www.npmjs.com/package/@json-render/core), [releases](https://github.com/vercel-labs/json-render/releases)). Pin exact versions.
- **Caveat (inference).** The documented integration has the model write JSONL in its text reply, guided by the prompt; it is not constrained decoding. The spec's `elements` map uses arbitrary keys, which OpenAI strict mode (all properties declared, `additionalProperties: false`) can't express, so validity relies on prompting plus render-time validation and fallback. Measure the breakage rate in #8.

### 4.2 A2UI 1.0 (Google): strongest open standard, heavier for us

- **Status.** "The first stable version of our open protocol for generative UI" (11 Nov 2026), Apache-2.0, renderers for React, Angular, Lit, Flutter, SwiftUI (Compose at v0.9.1) and agent SDKs for Python, TypeScript and Dart ([Google Developers Blog](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences), [spec v1.0](https://a2ui.org/specification/v1.0-a2ui)).
- **Model.** Agent sends `createSurface` / `updateComponents` / data-model messages over a flat component list; renderer sends `action` events (context resolved from the local data model) and, new in 1.0, two-way function RPC (`callAgentFunction`, `callRendererFunction`) ([Messages](https://a2ui.org/concepts/messages), [Evolution guide](https://a2ui.org/specification/v1.0-evolution-guide)). Custom components are Zod-typed via `createComponentImplementation` in `@a2ui/react` ([React renderer README](https://github.com/a2ui-project/a2ui/blob/main/typescript/renderers/react/README.md)).
- **Speed.** The new **A2UI Express** inference format (Python-like constructor calls compiled server-side to wire JSON) cuts latency "by up to 3x" and needs "up to 3x fewer tokens" than direct JSON ([Fast, reliable A2UI](https://developers.googleblog.com/en/fast-reliable-a2ui), [Inference formats](https://a2ui.org/concepts/inference-formats/)). `parseResponse` rolls back and raises on unknown components or dangling children so you can retry ([Integrate A2UI into an agent](https://a2ui.org/guides/a2ui-with-any-agent-framework/)).
- **Why not first choice here.** Its headline strengths are one agent rendering natively on web, Android and iOS, and in third-party assistants that host MCP Apps ([Google Developers Blog](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences)); we have one Next.js web app talking to our own Tutor. The pieces we'd touch are young: `@a2ui/react` 0.17.0, `@a2ui/agent` 0.3.0 with a [known-gaps list](https://github.com/a2ui-project/a2ui/blob/main/typescript/agents/a2ui_agent/KNOWN_GAPS.md) (npm, 1 Dec 2026). A2UI is transport-agnostic, so we would either wire the TypeScript agent SDK into our own streaming route by hand or go through AG-UI/CopilotKit ([guide](https://a2ui.org/guides/a2ui-with-any-agent-framework/)), which adds a layer. Good fallback if json-render disappoints.

### 4.3 CopilotKit: covers all three approaches, adds a runtime layer

- Ships seven primitives spanning "Controlled" (components as tools), "Declarative" (A2UI) and "Open-Ended" (MCP Apps, Open Generative UI) ([Generative UI overview](https://docs.copilotkit.ai/concepts/generative-ui-overview)). Its new catalog of 70 components built on A2UI 1.0 is labelled experimental; "the API of this feature can change" ([blog, 29 Oct 2026](https://www.copilotkit.ai/blog/new-generative-ui), [Components and surfaces](https://docs.copilotkit.ai/generative-ui/components)).
- Requires a Copilot Runtime speaking AG-UI; the quickstart uses TanStack AI, but factory mode accepts an AI SDK `streamText` backend ([Use any model router](https://docs.copilotkit.ai/built-in-agent/custom-agent)).
- MIT, `@copilotkit/react-core` 1.91.0, ~0.79M downloads last week (npm, 1 Dec 2026).
- *Verdict:* capable, but one more protocol and runtime for a beginner to learn; revisit only if #8 wants Open Generative UI or A2UI surfaces with less wiring.

### 4.4 Thesys C1 and OpenUI

- **C1** is a hosted, OpenAI-compatible endpoint that returns a UI spec rendered by `<C1Component>` ([How C1 works](https://docs.thesys.dev/guides/how-c1-works)). It says it supports every OpenAI model, but its recommended, tested list tops out at GPT-5.2 ([Models & Compatibility](https://docs.thesys.dev/api-reference/models-and-compatibility)), so GPT-6.2 quality is unverified, and it inserts a paid vendor between us and OpenAI. Not recommended.
- **OpenUI** (same company) is the open-source framework behind C1's newer format: OpenUI Lang, "a compact language" rendered progressively from your own components, with a Vercel AI SDK integration and an optional paid Gateway/Autofix for repairing invalid output ([OpenUI docs](https://www.openui.com/docs), [pricing](https://www.openui.com/pricing)). MIT, `@openuidev/react-lang` 1.2.0, ~1.0M downloads last week (npm). A credible alternative to json-render for slot B; its "3x faster, 67% fewer tokens" claim is the vendor's own benchmark ([openui.com](https://www.openui.com/)).

### 4.5 Others checked

- **Tambo**: Zod-registered "generative" and "interactable" React components ([docs](https://docs.tambo.co/)), but "Tambo Cloud ... shuts down October 31, 2026"; self-host only ([repo README](https://github.com/tambo-ai/tambo)). Avoid.
- **OpenAI ChatKit widgets**: JSON cards/lists inside the ChatKit chat embed, actions handled on your server ([ChatKit widgets](https://developers.openai.com/api/docs/guides/chatkit-widgets)). Too limited for sophisticated Widgets and ties the chat UI to ChatKit.
- **OpenAI Apps SDK / MCP Apps**: for shipping UI into ChatGPT and other MCP hosts ([MCP Apps in ChatGPT](https://developers.openai.com/apps-sdk/mcp-apps-in-chatgpt)). Distribution channel, not our in-app renderer.
- **Hashbrown** (React/Angular, model picks from exposed components, validates props) at 0.8.3 ([blog](https://hashbrown.dev/blog/2026-11-01-web-llms)); **assistant-ui** chat primitives at 0.15.38 (npm). Both pre-1.0, no advantage over the AI SDK here.
- **Decision models (Jev)**: a "System One" model that picks among predefined layouts with probabilities in ~100–300 ms ([Fast, reliable A2UI](https://developers.googleblog.com/en/fast-reliable-a2ui)); json-render has an experimental Jev composer ([repo](https://github.com/vercel-labs/json-render)). Interesting later for fast Widget selection; another vendor today.

**Assessment of B overall.** Reliability is good because the model can only place registered, tested parts; failures are layout-level (odd arrangement, missing element) rather than broken mechanics. Visual quality depends on our primitives; the model's layout choices are the weak point. B is the natural fit for "make it simpler", because recomposing with fewer parts is exactly what it does.

## 5. Approach C: model writes the whole Widget, a sandbox runs it

**Evidence on quality, latency and breakage.**

- Google Research's generative-UI system (Gemini 3 writing full HTML/JS) was preferred over markdown 82.8% of the time and was "at least comparable" to expert-built sites in 50% of cases, *ignoring generation speed*; its stated limits are "slow generation speed, which can often take a minute or two" (streaming roughly halves it) and that "errors (Javascript errors, CSS errors, HTML errors, etc.) can occasionally occur", patched by a list of post-processors ([Leviathan et al., 2026](https://arxiv.org/html/2604.09577)).
- EvoGenUI-Bench (EMNLP 2026) executed generated interactive UIs in a browser across 5-turn revision sessions: the best model reached 74.9% turn pass but completed only 37.3% of episodes; interaction failures centred on "derived-state propagation and affordance binding, producing stale dependent views or controls that appear functional but are not wired to behavior" ([Peng et al., 2026](https://aclanthology.org/2026.emnlp-main.1158.pdf)). That is the exact failure mode this product must avoid.

**Rendering options.**

- **Plain sandboxed iframe** (`srcdoc` / separate origin, `sandbox="allow-scripts"` only). MDN: never combine `allow-scripts` and `allow-same-origin` for same-origin content, as the frame "could use JavaScript to remove the attribute and reload itself", and serve untrusted content from a different domain ([MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/General_embedding_technologies)).
- **MCP Apps via AI SDK 7**: `experimental_MCPAppRenderer` renders an MCP App's `ui://` HTML "inside sandboxed iframes" with a JSON-RPC bridge ([Vercel: AI SDK 7](https://vercel.com/blog/ai-sdk-7), [KB guide](https://vercel.com/kb/guide/ai-sdk-mcp-apps)). MCP Apps is a stable MCP extension whose security model mandates iframe sandboxing and auditable postMessage traffic ([MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview), [SEP-1865](https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp)). Built for third-party server UIs, so it's indirect for model-written code.
- **CopilotKit Open Generative UI**: streams agent-written CSS, then HTML, then JS into an isolated iframe "without same-origin access"; generated UI can load Chart.js/D3/Three.js from CDNs and call host "sandbox functions" (arguments are *not* validated by CopilotKit) ([Open Generative UI](https://docs.copilotkit.ai/generative-ui/open-generative-ui)).
- **Sandpack**: in-browser bundler running in a cross-origin iframe for security ([Hosting the bundler](https://sandpack.codesandbox.io/docs/guides/hosting-the-bundler)). Last npm release 2.20.0 on 14 Feb 2025 (npm), and it defaults to CodeSandbox-hosted infrastructure. Stale for a new build.
- **Vercel Sandbox**: Firecracker microVMs for running untrusted code server-side, billed on active CPU ([Vercel Sandbox docs](https://vercel.com/docs/sandbox)). It suits running agent code or dev servers, not rendering an interactive panel in the Learner's browser. Overkill here.

**Assessment.** Highest *theoretical* ceiling and zero per-Widget engineering, but the worst latency, the worst runtime reliability, styling that drifts from our design system, and real security work (CSP, origin isolation, validating every message from the frame). **Best use: authoring time.** Let AI draft new Widget code that a human reviews, tests and commits into the approach-A library.

## 6. Cross-cutting: GPT-6.2, latency and cost

- **Models.** GPT-6.2 ships as `gpt-6.2-astra` ($8 / $40 per 1M input/output tokens) and `gpt-6.2-sol` ($2 / $10; cached input $0.10) ([OpenAI pricing](https://developers.openai.com/api/docs/pricing)). Both support streaming, structured outputs and function calling ([GPT-6.2 Sol model page](https://developers.openai.com/api/docs/models/gpt-6.2-sol?full=1)) and are listed in the AI SDK OpenAI provider with tool usage and object generation ([AI SDK OpenAI provider](https://ai-sdk.dev/providers/ai-sdk-providers/openai)).
- **Latency floor.** GPT-6.2 Astra and Sol "do not support `'none'`" reasoning effort (minimum `low`) ([AI SDK OpenAI provider](https://ai-sdk.dev/providers/ai-sdk-providers/openai)), so every model-generated Widget costs at least a short reasoning pass, and time grows with output tokens. Ultrafast generates tokens "up to 4.5×" faster on GPT-6.2 at 3× Standard price through 28 Feb 2027 ([Ultrafast mode](https://developers.openai.com/api/docs/guides/ultrafast-mode), [OpenAI blog](https://developers.openai.com/blog/how-i-stay-in-the-flow-with-ultrafast)). This favours approaches that emit few tokens (A) or none (pre-authored Widgets).
- **Token sizes.** Raw wire JSON is "roughly three times longer" than A2UI Express's positional calls, and full JSON Schemas in the prompt use "roughly twice as many input tokens" as compact signatures ([A2UI inference formats](https://a2ui.org/concepts/inference-formats/)). Full HTML/JS pages are larger still (Google's "minute or two").
- **Illustrative cost per model-generated Widget on GPT-6.2 Sol** (assumptions, not measurements: ~5k cached prompt tokens at $0.10/M; output ~150 tokens for A, ~800 for B, ~6,000 for C, at $10/M):
  - A ≈ $0.0005 + $0.0015 ≈ **$0.002**
  - B ≈ $0.0005 + $0.008 ≈ **$0.009**
  - C ≈ $0.0005 + $0.06 ≈ **$0.06**
  - Astra quadruples the output share; Ultrafast triples it. Pre-authored Widgets cost $0 at runtime. Measure real numbers in #8.

## 7. Charting and animation libraries to pair with A/B

All MIT; versions and weekly downloads from the npm registry (week of 24–30 Nov 2026).

| Library | Use | Version / date | Downloads/wk | Notes |
| --- | --- | --- | --- | --- |
| [Motion](https://motion.dev/docs/react) (ex-Framer Motion) | Springs, layout, gesture and drag animation | 14.14.0 / 13 Nov 2026 | 36.9M | Hybrid WAAPI/JS engine "for 120fps performance" ([docs](https://motion.dev/docs/react)) |
| [visx](https://github.com/airbnb/visx) | Bespoke charts (D3 maths + React rendering) | 4.0.0 / 11 Jun 2026 | 10.4M | Low-level; highest ceiling for custom finance visuals |
| [Recharts](https://www.npmjs.com/package/recharts) | Quick standard charts | 3.11.3 / 29 Nov 2026 | 63.4M | Declarative, SVG |
| [dnd-kit](https://dndkit.com/) | Drag-and-drop (e.g. sort items onto a balance sheet) | `@dnd-kit/react` 0.5.3 / 31 Oct 2026; `@dnd-kit/core` 6.3.1 / Dec 2024 | 3.0M / 40.5M | New API is pre-1.0; legacy core is stable but older |
| [React Flow](https://reactflow.dev) (`@xyflow/react`) | Node/flow diagrams (cash flows, T-accounts as graphs) | 13.0.3 / 23 Nov 2026 | 21.0M | |
| D3 | Scales/maths under visx | 7.9.2 / 3 Nov 2026 | n/a | |
| Mafs | Interactive math plots | 0.21.0 / Oct 2024 | 52K | Stale; avoid for new work |

For approach C, generated code typically pulls Chart.js/D3/Three.js from a CDN ([CopilotKit OGUI](https://docs.copilotkit.ai/generative-ui/open-generative-ui)), which bypasses our design system.

## 8. Maturity snapshot (npm registry, 1–2 Dec 2026)

| Package | Latest | Published | Downloads last week | License |
| --- | --- | --- | --- | --- |
| `ai` (Vercel AI SDK) | 7.0.187 | 2026-12-01 | 42.5M | Apache-2.0 |
| `@json-render/core` | 0.23.2 | 2026-11-19 | 4.0M | Apache-2.0 |
| `@openuidev/react-lang` | 1.2.0 | 2026-11-24 | 1.0M | MIT |
| `@copilotkit/react-core` | 1.91.0 | 2026-12-01 | 0.79M | MIT |
| `@a2ui/react` | 0.17.0 | 2026-12-01 | 0.50M | Apache-2.0 |
| `@modelcontextprotocol/ext-apps` | 2.0.4 | 2026-10-27 | 11.2M | MIT |
| `@codesandbox/sandpack-react` | 2.20.0 | 2025-02-14 | 1.5M | Apache-2.0 |
| `@tambo-ai/react` | 1.4.0 | 2026-10-08 | 20K | MIT (cloud shut down) |
| `@thesysai/genui-sdk` | 0.10.3 | 2026-07-01 | 11K | custom (see LICENSE.md) |

## 9. Recommendation and what #8 should measure

**Default architecture to prototype (A + B hybrid):**

1. One **Widget registry**: each Widget type is a React component plus one Zod schema. The same schema serves as (a) the AI SDK tool `inputSchema` (strict), (b) the json-render catalog entry, and (c) validation for Widget specs stored with each Step in Neon. *(Design recommendation, not a library feature.)*
2. **Default path, no model:** each Step stores a pre-authored Widget spec (written by AI at authoring time, reviewed by the Admin), so it renders instantly.
3. **Adaptive path:** the Tutor calls a Widget tool (A) or emits a json-render spec (B) to show a simpler or different Widget.
4. **Learner → Tutor:** Widgets report interactions through `addToolOutput` / `sendMessage`; Check widgets grade in code and report the result.
5. **Never-break guardrails:** strict schemas; Zod-parse before render; a React error boundary around every Widget that falls back to the Step's pre-authored Widget ([React: error boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)); json-render `fallback` for unknown types.

**The three prototypes for #8** (same concept, e.g. building a balance sheet):

| # | Approach | Stack | Main question |
| --- | --- | --- | --- |
| 1 | A: hand-built Widget, model fills props | AI SDK 7 `useChat` + typed tool parts, Motion, visx, dnd-kit | How good can it look and feel? Is a hand-built "simpler" variant enough? |
| 2 | B: model-composed Widget from primitives | json-render inline mode on the same AI SDK route; primitives = pieces of prototype 1 | Do AI-composed and AI-simplified Widgets feel sophisticated, and how often do specs fail? (A2UI 1.0 with Express is the backup SDK.) |
| 3 | C: AI-written HTML/JS (control, 1-day spike) | Sandboxed iframe (`allow-scripts` only, separate origin) | What's the ceiling, and what are real latency and breakage on GPT-6.2? |

**Measure for each:** time to first visible Widget and to interactive (p50/p95, Standard vs Ultrafast); breakage rate over ~50 generations (invalid spec, render error, dead control); "simpler version" quality; whether Learner actions reach the Tutor correctly; tokens and cost per Widget; and a side-by-side "does it feel sophisticated and fun" judgement by the dev.

## 10. Uncertainties and surprises

- **The ecosystem is moving weekly.** A2UI 1.0 (11 Nov), CopilotKit's A2UI catalog (29 Oct), OpenAI Intelligent UI (7 Oct) and AI SDK 7 MCP Apps (June) are all weeks to months old; the "experimental" labels are real. Pin exact versions.
- **json-render is a Vercel Labs project at 0.x.** High adoption (~4M/week) but no stability promise; its output isn't constrained decoding (see 4.1). If it disappoints, swap in OpenUI or A2UI without touching the Widgets themselves, since all three render our own React components.
- **Tambo Cloud shut down on 31 Oct 2026**, a reminder to avoid hosted generative-UI services for a core feature.
- **No public, independent latency numbers for GPT-6.2 + generative UI** were found; the cost and latency figures above are illustrative and must be measured in #8.
- **OpenAI's Intelligent UI validates approach B** (catalog + compiler), but there's no API to use it.

## Sources

Primary sources consulted (all accessed 2 Dec 2026 unless dated):

- Vercel AI SDK: [Generative UI](https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces), [Chatbot tool usage](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-tool-usage), [useChat](https://sdk.vercel.ai/docs/reference/ai-sdk-ui/use-chat), [Navigating the library](https://ai-sdk.dev/docs/getting-started/navigating-the-library), [RSC → UI migration](https://ai-sdk.dev/docs/ai-sdk-rsc/migrating-to-ui), [OpenAI provider](https://ai-sdk.dev/providers/ai-sdk-providers/openai), [AI SDK 7 blog](https://vercel.com/blog/ai-sdk-7), [AI SDK 7 changelog](https://vercel.com/changelog/ai-sdk-7), [MCP Apps guide](https://vercel.com/kb/guide/ai-sdk-mcp-apps)
- json-render: [docs](https://json-render.dev/docs), [catalog](https://json-render.dev/docs/catalog), [streaming](https://json-render.dev/docs/streaming), [generation modes](https://json-render.dev/docs/generation-modes), [AI SDK integration](https://json-render.dev/docs/ai-sdk), [React API](https://json-render.dev/docs/api/react), [repo](https://github.com/vercel-labs/json-render), [releases](https://github.com/vercel-labs/json-render/releases)
- A2UI: [spec v1.0](https://a2ui.org/specification/v1.0-a2ui), [messages](https://a2ui.org/concepts/messages), [evolution guide](https://a2ui.org/specification/v1.0-evolution-guide), [inference formats](https://a2ui.org/concepts/inference-formats/), [agent integration](https://a2ui.org/guides/a2ui-with-any-agent-framework/), [React renderer](https://github.com/a2ui-project/a2ui/blob/main/typescript/renderers/react/README.md), [TS agent known gaps](https://github.com/a2ui-project/a2ui/blob/main/typescript/agents/a2ui_agent/KNOWN_GAPS.md), [A2UI 1.0 launch](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences), [Express/Jev post](https://developers.googleblog.com/en/fast-reliable-a2ui)
- CopilotKit: [generative UI overview](https://docs.copilotkit.ai/concepts/generative-ui-overview), [components and surfaces](https://docs.copilotkit.ai/generative-ui/components), [Open Generative UI](https://docs.copilotkit.ai/generative-ui/open-generative-ui), [custom agent / AI SDK factory](https://docs.copilotkit.ai/built-in-agent/custom-agent), [catalog release blog](https://www.copilotkit.ai/blog/new-generative-ui)
- Thesys/OpenUI: [C1 docs](https://docs.thesys.dev/), [how C1 works](https://docs.thesys.dev/guides/how-c1-works), [C1 models](https://docs.thesys.dev/api-reference/models-and-compatibility), [OpenUI docs](https://www.openui.com/docs), [OpenUI pricing](https://www.openui.com/pricing)
- Tambo: [docs](https://docs.tambo.co/), [repo](https://github.com/tambo-ai/tambo)
- OpenAI: [GPT-6 and Intelligent UI](https://openai.com/index/gpt-6-for-everyone), [release notes](https://openai.com/products/release-notes/rss.xml), [ChatKit widgets](https://developers.openai.com/api/docs/guides/chatkit-widgets), [MCP Apps in ChatGPT](https://developers.openai.com/apps-sdk/mcp-apps-in-chatgpt), [Add UI to your MCP server](https://developers.openai.com/apps-sdk/build/chatgpt-ui), [pricing](https://developers.openai.com/api/docs/pricing), [changelog](https://developers.openai.com/api/docs/changelog), [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol?full=1), [function calling](https://developers.openai.com/api/docs/guides/function-calling?api-mode=responses), [structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs), [Ultrafast](https://developers.openai.com/api/docs/guides/ultrafast-mode), [Ultrafast blog](https://developers.openai.com/blog/how-i-stay-in-the-flow-with-ultrafast)
- MCP Apps: [overview](https://modelcontextprotocol.io/extensions/apps/overview), [SEP-1865](https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp), [ext-apps repo](https://github.com/modelcontextprotocol/ext-apps)
- Sandboxing: [MDN embedding/sandbox](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/General_embedding_technologies), [Sandpack hosting](https://sandpack.codesandbox.io/docs/guides/hosting-the-bundler), [Vercel Sandbox](https://vercel.com/docs/sandbox)
- Research: [Leviathan et al., "Generative UI: LLMs are Effective UI Generators"](https://arxiv.org/html/2604.09577), [Peng et al., "EvoGenUI-Bench", EMNLP 2026](https://aclanthology.org/2026.emnlp-main.1158.pdf)
- Libraries: [Motion](https://motion.dev/docs/react), [visx](https://github.com/airbnb/visx), [dnd-kit](https://dndkit.com/), [React Flow](https://reactflow.dev), [Hashbrown](https://hashbrown.dev/blog/2026-11-01-web-llms), [React error boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- Versions and download counts: npm registry (`registry.npmjs.org`, `api.npmjs.org/downloads`), queried 2 Dec 2026.
