# v0.5.80 (2026-12-03)

## Features
- **CodeBuddy Global: `glm-5.4`**: vision (image/video/file input per [Z.AI docs](https://docs.z.ai/guides/llm/glm-5.4)), tool calling, 1M context, 128K max output. Unlike the older GLM entries on CodeBuddy Global, images are **not** stripped. Thinking is always on and cannot be disabled; the only published `reasoning_effort` is `max`, so the level picker exposes just that.

# v0.5.79 (2026-11-03)

## Features
- **CodeBuddy CN: `kimi-k3.1-pro`**: vision, reasoning (low/high/max), 1M context, 262K max output. Registry entry mirrors `kimi-k3`; capabilities live in the `codebuddy-cn` block; thinking levels pinned via `PATTERN_THINKING`; pricing covered by the existing `kimi-*` pattern.

# v0.5.78 (2026-10-31)

## Features
- **Content Filters for custom compatible providers**: the filter engine was only wired through the CodeBuddy executors, and the dashboard section was hard-gated to `codebuddy` / `codebuddy-cn`. `DefaultExecutor` (which serves every `openai-compatible-*` and `anthropic-compatible-*` node) now loads the provider's rule set on `execute()` and rewrites message text in `transformRequest()`, reusing the same engine and the `AsyncLocalStorage` pattern the CodeBuddy executors use — one cache per provider id. The provider detail page shows the Content Filters block for compatible nodes, and `PATCH /api/settings` invalidates the cache so edits apply without a restart. String content, content-part arrays, `null` content and tool results are rewritten; images pass through untouched.

# v0.5.77 (2026-10-31)

## Fixes
- **Custom OpenAI/Anthropic-compatible providers were unusable past creation**: three CodeBuddy-only gates rejected their opaque provider IDs before any network call — the connection Test (`Provider … not supported in this build`), Import from `/models` (`Provider … is not supported`), and the Add API Key validation (`Provider validation not supported`). All three now probe the node's own `baseUrl` with the stored credential instead.
- **Compatible providers in logs**: request lines used the opaque id (`openai-compatible-chat-<uuid>/…`) on both sides of the arrow. They now use the node prefix and collapse the arrow when identical: `POST inf/ali/deepseek-v4.1-flash`. RETRY / ERROR / TOKEN REFRESHED lines follow the same format.

# v0.5.76 (2026-10-29)

## Changes
- **CodeBuddy CN quota tracker disabled**: both `usage` flags are off again, so CN drops out of `USAGE_SUPPORTED_PROVIDERS` and the Tencent billing endpoint is never called. The Bearer + hourly-cache implementation stays in `open-sse/services/usage/codebuddy-cn.js`; re-enabling is a two-line change in the registry.

# v0.5.75 (2026-10-29)

## Fixes
- **Quota Tracker pagination resetting to page 1**: `QuotaTable` reset its page whenever the `quotas` prop changed identity. The prop comes from `filterQuotasByVisibility(...)`, which rebuilds the array on every parent render once any row is hidden — so each 60s auto-refresh tick (and any parent state update) threw the user back to page 1. Reset is now keyed on row identity (quota names), so it only fires when the row set genuinely changes. Reported on a CodeBuddy-CN card with 79 quotas and one hidden row.

# v0.5.74 (2026-10-27)

## Chores
- **Next.js 16.4.0 → 16.4.3** (security advisory). Also unblocks releases: under 16.4.0 every `next build` was gated by a one-shot `SecurityFatalError` receipt, so `prepublishOnly` could never complete twice and publishing required `--ignore-scripts`. Builds now run clean and repeatedly.
- No functional change — 0.5.73's fixes are identical; this release only ships the upgraded runtime.

# v0.5.73 (2026-10-27)

## Features
- **CodeBuddy CN quota tracker restored (Bearer + hourly cache)**: the tracker was disabled in `dbf76c58` over billing-endpoint fingerprint risk, not because the API broke. Re-probing with the same Bearer CLI credential the chat path already uses returns 200 and the full payload — no web cookie or browser UA needed. The reference implementation in `~/Documents/Github/codebuddy-cn` authenticates with browser session cookies, `Origin`/`Referer` and a Chrome UA; that profile is *more* detectable on an account whose other traffic is CLI, so none of it was adopted. Its "Bearer gets 403" note applies to the web domains, not `copilot.tencent.com`. Risk is bounded by a server-side TTL cache: **one billing call per connection per hour**, shared by every dashboard refresh (the quota page polls every 60s while visible — uncached that would be ~1440 calls/day/account).

## Fixes
- **Disabled providers no longer appear in the Quota Tracker**: a provider whose every connection is turned off reads as "Disabled" on the Providers page but still filled the Quota Tracker (280 dead CN rows, 646 qwencloud rows). Provider-level rule now mirrors `providers/page.js`: all connections inactive ⇒ provider hidden from the table, the provider dropdown, and `totals.eligibleConnections`. Providers with at least one active connection still list their off accounts, so the "Turned off" filter keeps working.
- **`THINK:max` for codebuddy-cn `deepseek-v4*`**: `PATTERN_THINKING` capped all three at `xhigh` while the registry declares `low→max (5 level)`. Live probes confirmed upstream honors `max` — reasoning_tokens hit the `max_tokens` ceiling at `max` (2500/2500/8000) but stopped well below at `xhigh` (1542/1854/5675), twice per model.

# v0.5.72 (2026-10-09)

## Fixes
- **CodeBuddy 6004 "usage exceeds frequency limit"**: the realm's per-model quota 429 was unclassified. ERROR_RULES had no text match and the body uses `msg` instead of `message`, so the generic 429-backoff path ran: account stayed `isActive: true` and was re-tried every 2s→5min cap for the whole limit window (often 12h+). Classifier now recognizes code 6004 as `FREQUENCY_LIMITED`, the connection is auto-disabled with the reset time in `lastError`, and traffic rotates to the next account. `readBodyCode` also reads the `msg` field so text-fallback matching works for this shape.

## Features
- **CodeBuddy pool auto-revive**: when every codebuddy connection has been disabled (full-pool frequency-limit sweep, exhausted credits, etc.), the next request re-enables the pool once and retries the selection loop. Banned connections (403 11140) are left disabled — that state is unrecoverable by design. Avoids the provider going dark until a manual dashboard toggle.

# v0.5.71 (2026-10-09)


## Notes
- Republish of v0.5.66 fixes. v0.5.66 got staged on npm without completing (auth token missed publish scope); bumped past it.

# v0.5.66 (2026-09-16) — staged only, not on npm

## Fixes
- **CodeBuddy prompt-cache misses (cb/gpt-6-astra)**: `prompt_cache_key` was stripped in the Responses → Chat Completions translation (`openai-responses.js`), and the CodeBuddy Global executor's `ALLOWED_FIELDS` didn't forward it either — so Codex CLI traffic via 9Router could never group into upstream prompt-cache entries and cache hits rarely fired. The key is now preserved end-to-end; `user` and `safety_identifier` are also forwarded as cache-grouping fallbacks. CodeBuddy CN untouched.

# v0.5.65 (2026-09-13)

## Notes
- Republish of v0.5.63 fixes. Earlier v0.5.63 and v0.5.64 attempts got stuck as "staged" on npm without completing (auth token missed publish scope). Bumping past both burned versions.

# v0.5.64 (2026-09-13) — staged only, not on npm

# v0.5.63 (2026-09-13) — staged only, not on npm

## Fixes
- **CodeBuddy `tool_choice` object → 400 (code 11101)**: CodeBuddy backend types `tool_choice` as `string` only. When client sends an object form (e.g. `{type:"function", function:{name:"X"}}` after -to-openai translation), upstream rejects with `json: cannot unmarshal object into Go struct field Request.tool_choice of type string` and every fallback key gets locked. `codebuddy.js` + `codebuddy-cn.js` now coerce object `tool_choice` to `"required"` in `transformRequest`.
- **Undici `TypeError: terminated` mid-stream**: upstream TLS half-close during long reasoning streams (e.g. `claude-opus-4.7-1m` at `THINK:max`) surfaced as a fatal error to CLI clients instead of a graceful close. `chatCore.js` now auto-retries transient network-layer failures (`terminated`, `socket hang up`, `UND_ERR_SOCKET`, `UND_ERR_CLOSED`, `ECONNRESET`, `EPIPE`) — tunable via `TERMINATED_RETRY_MAX` (default 2) and `TERMINATED_RETRY_DELAY_MS` (default 500ms). `custom-server.js` also configures process-wide undici `Agent` with long headers/body timeouts and short keep-alive, matching `instrumentation.js`.

# v0.5.62 (2026-09-12)

## Features
- **GPT-6 Astra**: add to CodeBuddy Global registry. 1.05M context, 128K output, vision + reasoning + search. Thinking levels: none/minimal/low/medium/high/xhigh/max.
- **DeepSeek-V4.1-Flash**: add to CodeBuddy Global registry. 1M context, 128K output, vision + reasoning, thinkingCanDisable: true. Server-verified capabilities matching CN.
- **Thinking pipeline refactor**: `normalizeOpenAILevel()` clamps max/ultra → xhigh when model doesn't support. `extractThinking()` reordered: OpenAI reasoning_effort checked before Claude thinking shape (z.ai sends both). `NATIVE_ONLY_FORMATS` guard prevents non-openai formats from overriding on openai wire. `ultra` level support in `parseSuffix()`.
- **Provider-scoped thinking levels**: `PATTERN_THINKING` entries support optional `provider` field for scoping. CodeBuddy-CN per-model effort sets from server `supportedEfforts` (glm-5.3*, glm-5.2, deepseek-v4*, hy3*, hy4*).

## Fixes (backported from official decolua/9router)
- **Claude cache_control 4-marker budget**: cap re-anchored cache_control at Anthropic's 4-marker limit. Over-budget requests now trim instead of forwarding a 5th marker that 400s and locks the entire account pool. Also strips invalid cache_control from defer_loading tools.
- **Claude server_tool_use foreign ID**: drop `server_tool_use` blocks carrying non-Anthropic IDs (e.g. GLM `call_` IDs) that poison conversation history and trigger 400 rejections. Orphaned `tool_result` blocks referencing dropped IDs are also removed.
- **Claude defer_loading cache anchor**: never anchor cache breakpoint on `defer_loading: true` tools (#3567). MCP clients put deferred tools at the tail where the anchor lands — now anchors on the last cacheable tool.
- **Claude single-object content**: wrap bare `content: {block}` as one-element array `[{block}]` before all processing paths. Previously dropped/zeroed conversation turns silently.
- **Model context marker `[1m]`**: strip `[1m]` suffix from model names (Claude Code 1M-context beta) before resolution. Capability travels in `anthropic-beta` header, forwarded untouched.
- **IDE version bump**: CodeBuddy Global `CLI/2.105.2` → `CLI/2.108.1` (User-Agent, X-IDE-Version, oauth.userAgent).
- **`x-codebuddy-request: "1"` header**: add to CodeBuddy Global registry transport headers (CN already had it).
- **Claude adaptive auto effort**: normalize `output_config.effort: "auto"` → `"high"` instead of forwarding literal `"auto"` that Anthropic 400 rejects (#3792).
- **Usage nested cached_tokens**: preserve `prompt_tokens_details.cached_tokens` in `canonicalizeUsage()` — previously dropped for Responses-format providers, billing cache hits at full input rate.
- **Stream disconnect logging**: stop printing "DISCONNECT" for every completed Responses call — Responses API has no `[DONE]` sentinel so clients close the socket normally.
- **Minimax transport target format**: prefer source-format-matched transport over model's declared targetFormat — MiniMax-M3 on OpenAI wire no longer drops `image_url` blocks (#3418).

## Capabilities corrections (server-verified)
- **CodeBuddy CN + Global GLM models**: `thinkingCanDisable: false` → `true` (glm-5.3, glm-5.3-flash, glm-5.2). `maxOutput: 131072` → `48000/32000` (server maxOutputTokens, not Zhipuai spec). `vision: missing` → `true` (server supportsImages). `glm-5v-turbo maxOutput: 38000` → `64000`. `minimax-m3 maxOutput: 48000` → `128000`. `deepseek-v4*: thinkingCanDisable: false` → `true`.
- **CodeBuddy CN model IDs**: `kimi-k3` → `kimi-k3-1` (server model ID). `deepseek-v4-flash` → `deepseek-v4.1-flash` (server-side replacement, deprecated).

# v0.5.61 (2026-08-27)

## Features
- **GLM-5.3-Flash**: add to CodeBuddy CN + CodeBuddy Global registries. Native multimodal (vision), 320B total (18B activated), 1M context, 131K output, hybrid sparse+linear attention. Thinking cannot be disabled. Added to medium→max upgrade list. CodeBuddy Global variant does NOT strip image/audio (vision enabled).

## Fixes (backported from official decolua/9router)
- **Empty tool_calls**: `openai-responses.js` response translator — empty `tool_calls: []` array is truthy in JS, caused `closeMessage()` to fire prematurely and truncate the stream. Now requires `.length` check.
- **prompt_cache_key lost**: `openai-responses.js` request translator — `prompt_cache_key` was not forwarded when converting Chat Completions → Responses format, causing cache misses and 2-10x cost inflation. Now preserved.

# v0.5.60 (2026-08-26)

## Fixes
- **MiMo Code Free**: filter `hidden` providers from combo model picker. Registry `hidden: true` now actually hides provider from `ModelSelectModal` (previously `byCategory` in `providers.js` did not filter hidden entries, so `mimo-free` appeared in combo picker despite being marked hidden).

# v0.5.59 (2026-08-26)

## Fixes
- **CodeBuddy CN quota tracker**: disabled — no Tencent billing API call. `getCodeBuddyCnUsage` returns early no-op. Registry `features.usage` and `features.usageApikey` set to `false`. Eliminates billing endpoint fingerprint risk (see Security Fix Guide).
- **Qwen Cloud quota tracker**: disabled — no local DB query. `getQwenCloudUsage` returns early no-op. Registry `features.usage` and `features.usageApikey` set to `false`.
- **MiMo Code Free**: hidden from UI (combo model picker, provider list). Registry `hidden: true`. Executor and chat still functional.

# v0.5.58 (2026-08-14)

## Features
- **CodeBuddy Global**: add `glm-5.3` model (1M ctx, 131K out, text-only, coding+cybersecurity focus). Added to medium→max upgrade list.

## Fixes
- **CodeBuddy Global quota tracker**: port official refill/bonus model from decolua/9router. Fixes "Other Credits" bug where remaining stayed at 100 after credits were fully consumed — root cause was reading stale `CapacityRemain*` fields instead of deriving `remaining = total - used`. Now classifies packs as refill (recurring, Cycle* fields, "Resets in") vs bonus (one-shot, Capacity* fields, "Expires in").

# v0.5.57 (2026-08-14)

## Fixes
- Rebuild Next.js UI with correct version string (previous 0.5.56 shipped with stale 0.5.55 baked into webpack chunks).

# v0.5.56 (2026-08-14)

## Fixes
- Rebuild Next.js UI to sync version display (UI showed stale 0.5.54 after bump to 0.5.55).

# v0.5.55 (2026-08-14)

## Changes
- **Thinking**: add `codebuddy:claude-opus-5` and `codebuddy-cn:glm-5.3` to the medium→max upgrade list.

# v0.5.54 (2026-08-14)

## Features
- **CodeBuddy CN**: add `glm-5.3` model — GLM-5.3 (743B base, coding + cybersecurity focus). 1M context, 131K output, reasoning with OpenAI thinking format.
- **CodeBuddy Global**: add `claude-opus-5` model — Claude Opus 5 with 1M token context window, 128K max output, vision + reasoning + search.

# v0.5.53 (2026-07-26)

## Changes
- **Thinking**: add `codebuddy-cn:glm-5.2` to the medium→max upgrade list. Now `medium` → `max` for both `codebuddy:claude-opus-4.7-1m` and `codebuddy-cn:glm-5.2`.

# v0.5.52 (2026-07-26)

## Changes
- **Thinking**: revert medium upgrade back to max (was xhigh) for `codebuddy:claude-opus-4.7-1m`. Scope unchanged — only this single model gets the upgrade.

# v0.5.51 (2026-07-26)

## Changes
- **Thinking**: change medium→max upgrade to medium→xhigh, and scope it to only `codebuddy:claude-opus-4.7-1m`. Removed `codebuddy:glm-5.2`, `codebuddy-cn:kimi-k3`, `codebuddy-cn:glm-5.2` from the upgrade list.

# v0.5.50 (2026-07-26)

## Fixes
- **CodeBuddy Global**: update `claude-opus-4.7-1m` maxOutput 24K → 128K and `claude-opus-4.6` contextWindow 176K → 1M, maxOutput 24K → 128K. Both models accept 1M context and 128K output on the codebuddy upstream.
- **CodeBuddy CN**: update `glm-5.2` maxOutput 48K → 131072 to match the global variant (Zhipuai Coding Plan spec: 1M context, 131K output).

# v0.5.49 (2026-07-26)

## Features
- **CodeBuddy Global**: add 5 new models — `kimi-k3` (1M ctx, 1M out, vision, reasoning), `kimi-k2.5` (164K ctx, 32K out, vision, reasoning), `minimax-m3` (512K ctx, 48K out, vision, reasoning), `gpt-5.6-luna` (1.05M ctx, 128K out, vision, reasoning), `gpt-5.6-terra` (1.05M ctx, 128K out, vision, reasoning). All tested live: text + vision confirmed working via gateway.

## Fixes
- **CodeBuddy Global**: use non-empty system placeholder (`" "`) instead of empty string — kimi models reject empty-string system content with `11133: invalid_parameter_value`.
- **CodeBuddy Global**: add provider-specific capability entries for the 5 new models so `stripUnsupportedModalities` preserves image data (without these, vision was silently stripped).

# v0.5.48 (2026-07-26)

## Fixes
- **CodeBuddy Global**: show Content Filters UI section on the provider dashboard page — the condition was hardcoded to `codebuddy-cn` only; now `codebuddy` (global) also renders the filter management card (add/edit/toggle/import/export).

# v0.5.47 (2026-07-26)

## Features
- **CodeBuddy Global**: wire content filters — the global executor now loads and applies per-provider content filter rules (same mechanism as the CN variant). Filters are user-configured in Dashboard → Provider → Content Filters and hot-reload on settings save.

# v0.5.46 (2026-07-26)

## Fixes
- **CodeBuddy Global**: inject neutral system-message placeholder when the client doesn't send one — CodeBuddy upstream rejects systemless requests with `11101: Parse message failed`. Client system prompts still pass through untouched; the empty placeholder only fills the gap when absent. Fixes 400 errors on all CodeBuddy Global accounts when routing systemless clients.

# v0.5.45 (2026-07-26)

## Fixes
- **CodeBuddy Global**: remove persona injection — the global executor no longer prepends `"You are CodeBuddy Code."` as a system message and no longer strips the client's original `system`/`developer` messages. System prompts from the client now pass through untouched, matching the behaviour of the CN variant.

# v0.5.44 (2026-07-23)

## Features
- **CodeBuddy Global**: add `gpt-5.6-sol` model — 1,050,000-token context, max output 128k, vision + reasoning (OpenAI `reasoning_effort`; valid levels `low|medium|high|xhigh|max`, `minimal` rejected upstream). Verified live via gateway (text, vision on red-pixel PNG, all reasoning levels including `max`).

# v0.5.43 (2026-07-20)

## Features
- **Providers**: test a model using the selected account — when one or more connections are selected, "Test" on a model in Available Models now probes via that account (falls back to normal routing when nothing is selected)

# v0.5.42 (2026-07-20)

## Features
- **CodeBuddy**: add `glm-5.2` model — 1M-token context, max output 131k, reasoning (text-only)
- **Thinking**: upgrade `medium`→`max` for codebuddy-cn `kimi-k3` + `glm-5.2` and codebuddy `glm-5.2`

## Fixes
- **Capabilities**: resolve provider short aliases (e.g. `cbcn`, `cb`) to canonical ids before the capability lookup — `kimi-k3` (and other alias-routed models) now correctly show vision/reasoning badges instead of falling through to the lossy pattern match

# v0.5.41 (2026-07-19)

## Features
- **CodeBuddy**: auto-disable accounts on trial-not-activated (429 code 14017)

## Fixes
- **CodeBuddy bulk-add**: new API keys now append at the bottom priority instead of stealing the top slot (root cause: `priority || 1` in the POST route forced every bulk-imported key to priority 1)
- **CodeBuddy bulk-add**: skip duplicate API keys — returns 409 "API key already exists", counted as "skipped" in the bulk-add result

# v0.5.40 (2026-07-19)

## Features
- **CodeBuddy-CN**: add `kimi-k3` model — 1M-token context window, max output up to 1,048,576, vision + reasoning (OpenAI `reasoning_effort` shape). Validated live via gateway.

# v0.5.39 (2026-07-19)

## Fixes
- **Tunnel**: drop hard health-check gate on enable

# v0.5.38 (2026-07-19)

## Features
- **Thinking**: upgrade `medium`→`max` effort for codebuddy and `claude-opus-4.7-1m`

# v0.5.37 (2026-07-19)

## Features
- **Console-log**: highlight request start/end lines

## Improvements
- **CLI**: rebrand npm package to `9router-gacor` (from `9router`)
- **Content-filter**: scope engine to `codebuddy-cn` only

# v0.5.36 (2026-07-18)

## Features
- **Providers**: port `codebuddy`, `qwencloud` providers + content filter engine
- **Provider-test**: test endpoints for `codebuddy`, `codebuddy-cn`, `qwencloud`
- **Thinking**: `max` effort for OpenAI-compatible gateways + capabilities entries
- **Quota-tracker**: masked apiKey display + qwencloud dedupe
- **Providers-detail**: bulk actions, safe Apply Proxy, Content Filters UI
- **Settings**: deep-merge nested per-provider maps
- **Auth**: auto-disable accounts on well-known upstream failure modes

## Fixes
- **Providers**: count both OAuth and apikey rows for hybrid OAuth providers

# v0.5.35 (2026-07-16)

## Features
- **xAI**: Grok Imagine video generation (`/v1/videos`) + CLI
- **CLI tools**: Grok Build setup — writes `[model.9router]` to `~/.grok/config.toml`
- **GitHub Copilot**: route Claude models through Copilot's native `/v1/messages`
- **Kiro**: add GPT-5.6 model family (#2596)
- **RTK**: `X-9Router-Token-Saver` header to bypass token savers per request
- **Providers**: quota visibility settings
- **Translator**: drop temperature for all Claude models
- **i18n**: Thai (th) + Persian (fa) translations / README

## Fixes
- **Providers**: bulk-add API keys no longer overwrite existing keys (gap-fill `Key N`)
- **Anthropic**: lowercase `anthropic-version` header to prevent duplication on `/v1/messages`
- **Alicode-intl**: use DashScope compatible-mode endpoint so standard keys work
- **Grok CLI**: align Grok Build with current subscription protocol (#2590)
- **Grok CLI**: surface `expiresAt` so proactive token refresh fires (#2546)
- **Kiro**: improve direct session cache reuse
- **Models**: populate capabilities for live-catalog LLM models
- **Models**: list compatible provider models in `/v1/models`
- **Thinking**: send explicit `thinking:{type:adaptive}` alongside `output_config.effort`
- **Translator**: strip `client_metadata` when converting openai-responses → openai

## Improvements
- **Perf**: skip inactive background services on startup

## Docs
- README: Persian YouTube tutorial

# v0.5.30 (2026-07-10)

## Features
- **Perplexity**: add Agent API provider (#2492)
- **Grok CLI**: add Grok CLI / Grok Build provider with OAuth device-code flow (#2502)
- **Featherless**: add OpenAI-compatible provider presets
- **SearXNG**: configure endpoint via SEARXNG_URL env (#2499)
- **Providers**: add max thinking level for gpt-5.6-sol (#2500)
- **Headroom**: add extras detection and install UI (#2403)
- **Headroom**: activate/uninstall extras + fix interpreter detection
- **PXPipe**: PXPIPE token saver — multimodal prompt compression (#2465)
- **Proxy-Pools**: auto-rotate strategy for no-auth providers (#2409)

## Fixes
- **Cloudflare-AI**: support accountId in bulk key import (#2449)
- **DB**: backup on schema change, MCP child cleanup, codex models, usage providers OOM
- **Codex**: avoid bare-email OAuth dedup (#2477)
- **CLI**: allow staged app bundle builds (#2479)
- **Headroom**: compress Kiro conversation state (#2488)
- **Gemini-CLI**: raise output floor for thinking and add validated toolConfig (#2486)
- **GitHub**: label Copilot profiles by account identity (#2498)
- **OpenAI-to-Claude**: unwrap bare {function:{…}} tools without parent type (#2473)
- **Translator**: clamp thinking effort max->xhigh for OpenAI format (#2466)
- **RTK/find**: detect and group Windows backslash-style find output (#2448)
- **Codex**: handle fast tier and capacity SSE (#2452)
- **Volcengine-ark**: clamp Kimi max_tokens to 32768 endpoint cap
- **Antigravity**: align provider fingerprint with IDE Desktop 2.1.1 (#2389)
- **Pricing**: update Claude/Codex model rates and add new models

## Improvements
- **i18n(zh-CN)**: complete Chinese translations for all UI strings (#2436)
- **API**: caching for tunnel and version status endpoints
- **Perf**: faster dev startup and lighter bundle

# v0.5.20 (2026-07-07)

## Features
- **Thinking**: per-model thinking level picker on provider page — appends `(level)` suffix to copied model names for forced reasoning effort across all formats (openai, claude, gemini, deepseek, kimi, qwen, zai, minimax, hunyuan, step)
- **RTK**: add JS-native git-log filter (#2423)
- **Caveman**: add targeted upstream-aligned style rules (#2424)
- **i18n**: add Farsi (fa) language support (#2385)

## Fixes
- **Thinking**: strip `(level)` suffix from upstream `body.model` so providers no longer reject requests
- **Translator**: preserve developer instructions in openai-responses conversion (#2434)
- **count_tokens**: count structured Anthropic blocks (#2419)
- **Volcengine-ark**: clamp GLM-5 max_tokens to model output ceiling (#2428)
- **Kimi**: normalize reasoning_effort to backend enum (#2427)
- **Claude**: reconcile max_tokens vs thinking budget and lift per-model ceiling (#2381)
- **Kiro**: deliver system prompt natively, add Opus 4.5/4.7/4.8, tolerate dash version ids (#2366)
- **Headroom**: proxy dashboard through app (#2372)
- **MITM**: recover from stale lock file on server start

# v0.5.18 (2026-07-03)

## Features
- **Usage**: track cached tokens + correct input/output/cache cost (#2209) — hodtien
- **Codex**: show reset credit expiry details (#2290) — Rafli Ahmad Zulfikar
- **NVIDIA**: add new models and capabilities — decolua
- **ClinePass**: add provider support — sternelee

## Fixes
- **Usage**: dedupe streaming request-details log entries — Qin Li
- **Claude**: drop foreign thinking signatures in passthrough — decolua
- Prevent non-SSE stream pipe crash and cross-IdP account overwrites (#2244) — KunN-21
- **Kiro**: route IdC auth to regional CodeWhisperer surface (#2297) — Volodymyr Saakian
- **Kiro**: add Claude Sonnet 5 model support (#2264) — Edison42
- **Xiaomi-tokenplan**: region selector, key validation, multi-connection (#2251) — MiQieR
- **Translator**: strict Anthropic content block compliance (#2225) — Sahrul Ramadhan Hardiansyah
- **Kimchi**: strip reasoning_content echo to bound multi-turn input tokens — KunN-21
- **Kimchi**: bump User-Agent to kimchi/0.1.40 (#2256) — Ansh7473
- **Codebuddy-cn**: strip empty tool_calls arrays to preserve reasoning — zmf
- **Antigravity**: preserve Claude tool delta index (#2223) — Sutarto Jordan Chrisfivo
- **MITM**: generate root CA on server startup (#2228) — Sutarto Jordan Chrisfivo

# v0.5.15 (2026-06-29)

## Features
- Add Kimchi OAuth provider — Nant361
- Refine Qwen vision/video + thinking model patterns — decolua
- Opt-in Codex auto-ping quota keep-alive — Emirhan

## Fixes
- **Responses**: handle response.done terminal events (#2142) — rifuki
- **Headroom**: skip unsafe responses tool history (#2132) — Sutarto Jordan Chrisfivo
- **Translator**: map mid-conversation system message to user (claude→openai) — decolua
- **Gemini**: normalize contents to prevent 400 invalid_argument (#2192) — warelik
- **Gemini**: backfill thoughtSignature + suppress stream done sentinel — WARELIK
- **Alicode**: preserve cache_control for DashScope providers (#2069) — Rex
- **Antigravity**: strip deprecated/readOnly/writeOnly from tool schemas — iletai, Yudhistira-Official
- **CodeBuddy CN**: show bonus packs as one-time, not monthly-replenishing — whale9820
- **Kiro**: strip leaked <thinking> tags from content stream (#2158) — hamsa0x7
- **Tray**: make Windows context menu DPI-aware — Emirhan
- **Kilocode**: expose full gateway catalog in combo model picker — jellylarper
- **OpenCode**: fix Go GLM — decolua

# v0.5.12 (2026-06-26)

## Features
- Add token-saver dashboard page — decolua
- Add bulk delete for provider connections — teddytkz
- Resolve GitHub Copilot model catalog from upstream — caiqinzhou
- Add Venice AI provider — Brokenc0de
- Add Kiro external_idp import for Microsoft SSO (CLIProxyAPI) — Stevanus Pangau
- Overhaul Blackbox provider catalog + WebUI test support — suryacagur

## Fixes
- Provider thinking compatibility (DeepSeek/Gemini) — Mink Nguyen
- Stop double-counting streaming usage at source — decolua
- Usage logging dedupe to reduce stats churn — Mink Nguyen
- Prevent non-JSON SSE lines / duplicate [DONE] from breaking clients (PR #2046) — qianze
- Resolve Gemini TTS models from catalog — nguyenha935
- Support Kiro IDC (organization) token import — quanturbo
- Preserve forced streaming for JSON clients (#2031) — Joseph Yaksich
- Preserve Responses text format (Codex) — tenglong
- Support Gemini native TTS generateContent endpoint — nguyenha935
- Add missing zh-CN endpoint key label (i18n) — weimaozhen
- CodeBuddy: only send reasoning params when client requests reasoning (#2071) — Rex
- CodeBuddy CN: show one-shot bonus packs as expiring, not monthly-replenishing
- Show custom provider models in combo picker — Sapto
- Docker: add docker-compose.yml with headroom enabled by default — nitsuahlabs
- Clarify token diagnostics vs provider billing (headroom, #1998) — Sutarto Jordan Chrisfivo
- Translate openai-responses input through OpenAI for compression (#1998) — Ankit
- Kiro: report 1M context window for claude-opus-4.8 — EdisonPVE
- Avoid stale redirects after auth changes (#2100) — Emirhan
- Mark Claude Opus 4.7 (dashed id) as 1M context — Brokenc0de
- Preserve reasoning effort through Codex translations — ntdung6868
- Token-saver: full width card layout — decolua
- Antigravity: retry transient upstream failures — Sutarto Jordan Chrisfivo
- Param-support: handle strip rules without match/drop (#1960) — Joseph Yaksich
- Translator: resolve custom provider prefix in debug endpoint (#1083) — hamsa0x7

# v0.5.8 (2026-06-21)

## Features
- **Antigravity**: native image generation support (image models tagged kind:image, hiển thị trong media-providers UI)
- **CodeBuddy CN**: API key auth + credit quota tracker
- **CodeBuddy CN**: short model prefix alias "cbcn"

## Fixes
- **MiniMax-M3**: enable vision capability
- **Headroom**: support Docker sidecar proxy
- **Antigravity**: image executor fixes
- **mimo-free**: Chrome User-Agent rotation to bypass anti-abuse gate
- **cloudflare-ai**: flatten content-part arrays to string to avoid oneOf 400 (#1926)
- **Translator**: normalize tools to Anthropic-native shape for non-Anthropic providers
- **CLI**: handle Next.js 16 nested standalone output path (#1940)
- **Codex**: preserve custom tools during request normalization
- **next.config**: add new route for responses endpoint to API

# v0.5.6 (2026-06-20)

## Features
- **Ponytail**: minimalist code generation feature
- **Headroom**: proxy lifecycle management + dashboard UI (one-click start/stop, install detection, status probing, token saver, claude↔openai shape conversion)
- **CodeBuddy CN**: new OAuth provider (copilot.tencent.com) — 15-model catalog, /v2 inference, forced streaming, OpenAI-style reasoning
- **OpenCode-Go**: align models with official endpoints; route Qwen 3.7 MiniMax via /v1/messages, GLM/Kimi/DeepSeek/MiMo via /chat/completions

## Fixes
- **Anthropic-compatible validation**: use POST /v1/messages (GET /models not spec, false "invalid" for valid keys)
- **CLI tools**: tolerate JSONC configs in all 8 settings routes (opencode, openclaw, kilo, droid, cowork, copilot, claude, cline)
- **Gemini/Antigravity**: preserve 'pattern' in tool schema translation (glob/grep)
- **Combo/Fusion**: flatten Anthropic-style tool messages in panel calls (prevent 503)
- **Models**: store provider custom models by provider scope
- **Perplexity**: use /v1/models endpoint for key validation

# v0.5.4 (2026-06-18)

## Fixes
- **Kiro**: honor thinking effort budgets
- **AG/Kiro/Xiaomi**: provider fixes
- **Combo/Fusion**: flatten tool history in panel calls to prevent 503
- **LLM selector**: show custom vision models in selector and model list
- **Image**: prevent compatible nodes from shadowing provider aliases

# v0.5.2 (2026-06-17)

## Features
- **Combo Fusion strategy** — fans the prompt out to all member models in parallel, then a configurable judge model synthesizes one final answer (quorum-grace, anonymized sources, graceful degradation)
- **Per-combo strategy selector** — pick `fallback` / `round-robin` / `fusion` / `capacity` per combo (replaces the old round-robin toggle), with a judge picker for fusion
- **Capacity auto-switch** — reorders models per request so images/PDFs route to capable models first
- **Kiro headless API-key auth** (`ksk_`) + direct `claude↔kiro` route that avoids the lossy OpenAI two-hop pivot
- **Claude auto-ping** — warms the 5h quota window right after reset so a fresh window starts immediately (per-connection toggle)

## Fixes
- **Claude 429**: stop hammering the OAuth usage endpoint — cache resetAt, throttle quota refresh to 3 min, cool down after a 429 (chat unaffected)
- **Usage logs always empty**: missing `await` on `getAdapter()` in `getRecentLogs` made `/api/usage/logs` & `/api/usage/request-logs` return nothing
- **Executors**: strip params unsupported by the provider/model (drops deprecated `temperature` for claude-opus-4 → Anthropic 400)
- **Translator**: derive deterministic tool_call ids for gemini/antigravity → OpenAI so function call/response pair correctly (fixes tool-pairing 400s)
- **Antigravity**: strip `optional` from tool schemas before sending to Gemini
- **Claude-to-OpenAI**: handle OpenAI-format responses in the non-streaming path (e.g. xiaomi-tokenplan)
- **Usage views**: show edited connection names consistently across Providers & Quota Tracker
- **Security**: hardened reverse-proxy local-access trust
- **Security**: SSRF hardening on web fetch

## Internal
- Large **open-sse / translator refactor** (~40 commits): unified provider/model registry (LiteLLM-style `models[]` + `kind` field, 100 co-located registry files), single-sourced media/OAuth/refresh/token URLs, registry-based dispatch for usage & token-refresh, DRY translator concerns (buildUsage, encodeDataUri, finishReasonMap, chunkBuilder, reasoningDelta…), ESM-safe registry init, large-file splits, dead-code removal, and golden/no-regression test gates

# v0.4.80 (2026-06-13)

## Features
- Vercel AI Gateway: support embeddings, images and credit usage (#1183)
- Add MiMo Free no-auth provider (#1789)
- Vertex: support ADC `authorized_user` credential
- Cowork: re-enable Claude Cowork with preset-only stdio MCP
- Codex: bulk add accounts via JSON (#1719)
- Kiro: enable multi-endpoint failover for GenerateAssistantResponse (#1722)

## Fixes
- Security: re-auth on DB export/import + SSRF guard on web fetch
- Auth: real client IP rate-limiting + remote default-password guard
- Cerebras/Mistral: strip unsupported `client_metadata` from downstream requests (#1742)
- SiliconFlow: update baseUrl `.cn` -> `.com` + curate verified model list (#1760)
- Gemini-to-OpenAI: route unsigned thought parts to `reasoning_content` (#1752)
- Claude-to-OpenAI: strip Anthropic billing header from system prompt (#1765)
- Anthropic-compatible: send Bearer auth for third-party gateways (#1795)
- Usage-stats: avoid partial stats on initial SSE race (#1767)
- Proxy: use `export default` in proxy.js for Next.js 16 middleware detection
- Claude passthrough: add body normalization
- GitHub Copilot: refresh missing/expired token on models discovery (#1727) + add mappable gpt-5-mini/gpt-5.4-nano slots for Copilot MITM (#1653)
- Kiro: auto-resolve profileArn to prevent 403 on IDC login, enhance profile ARN resolution, update endpoint to `runtime.us-east-1.kiro.dev` (#1713)
- Tunnel: detect system-installed Tailscale via dual-socket probe (#1723) + non-blocking probes to prevent UI freeze
- CommandCode: force `stream=true` in transformRequest (#1706)
- Qoder: increase timeouts for reasoning models and improve stream handling
- Dashboard: show provider node name instead of connection name in topology (#1770) + show explicit `kind="llm"` combos on combos page (#1684)

## Docs
- README: add Indonesian 9Router tutorial video (#1709)

# v0.4.71 (2026-06-06)

## Features
- Caveman: add wenyan classical Chinese levels and sync upstream prompts; locale-based visibility on endpoint page
- i18n: endpoint exposure notice across multiple languages + Russian README
- Antigravity: add gemini-3.5-flash-extra-low (Low) model
- xiaomi-tokenplan: add Claude-native MiMo V2.5 Pro alias via dedicated executor
- Qoder: fetch latest model + dashboard import-model button (#1642)
- MiniMax: add MiniMax-M3 + update Quota Tracker coding/CN (#1631)

## Fixes
- Codex: harden streaming timeouts (stall/connect raised to 60s, configurable per-provider), accept `response.done` event, and always emit a terminal `response.failed` + `[DONE]` for Responses passthrough when a stream closes, stalls, or aborts before a terminal event — prevents codex clients from hanging (#1648, #1680, #1688, #1618)
- Codex: durable OAuth refresh lifecycle (#1664)
- Tunnel: skip virtual interfaces to prevent false netchange watchdog
- Claude: fix forced tool_choice 400 on cc/ OAuth route (#1592)
- Proxy: raise Next client body limit to 128MB via `NINEROUTER_PROXY_CLIENT_MAX_BODY_SIZE` (#1529, #1572)
- MiniMax: echo `reasoning_content` on follow-up turns to avoid 400 (#1543)
- Kiro: handle 400 on tool-bearing history without client tools; add mappable "auto" model slot; fix binary EventStream crash + add models & TTS tool filtering
- Antigravity: passthrough tab-autocomplete + mark default agent slot mandatory
- Qoder: allow `qmodel_latest` model key (#1638)
- Providers: restore one-connection guard for compatible/embedding nodes
- Model-test: route image/STT probes to their real endpoints, harden STT ping; add opencode-go + xiaomi-tokenplan to connection test (#1576, #1628)

## Improvements
- Dashboard: reorganize menu actions across sidebar/header/profile
- Translator: add data-driven coverage, bug-exposing cases, and real provider smoke tests

# v0.4.66 (2026-05-29)

## Features
- Add Qoder provider: device-flow OAuth, COSY signing, WAF-bypass body encoding, live model catalog, dashboard quota tracker, 11 models (#1372)
- Add new models: Claude Opus 4.8 (Claude Code), GPT 5.4 Mini (Codex)

## Fixes
- DeepSeek thinking mode: echo `reasoning_content` back on follow-up/tool-call turns so OpenCode-free and custom providers no longer 400 with "reasoning_content must be passed back" (#1543)
- Reasoning injector: match deepseek/kimi model ids case-insensitively (covers custom providers using capitalized model names)
- OpenCode suggested-models: include free models without the `-free` suffix, e.g. `big-pickle` (#1535)

## Improvements
- Codex: trim sunset models, keep gpt-5.5 / gpt-5.4 / gpt-5.3-codex family, add gpt-5.4-mini
- volcengine-ark: refresh model list (add DeepSeek-V4-Flash/Pro, drop EOL entries)
- Lower stream stall timeout 35s → 30s for faster hang detection

# v0.4.63 (2026-05-26)

## Fixes
- GitHub Copilot: never route Gemini/Claude models to the `/responses` endpoint; prevents misleading "does not support Responses API" 400s (#1062)
- proxyFetch: restore missing `Readable` import causing runtime `ReferenceError` in DNS-bypass fetch path

## Improvements
- Lower stream stall timeout from 60s → 35s for faster hang detection

# v0.4.62 (2026-05-26)

## Fixes
- Codex: auto-retry when upstream drops mid-stream (no more hangs)
- Codex: fix random 400/404 errors, tool-calling failures, and unstable prompt cache
- MITM: support Antigravity 2.x 
- Sanitize Read tool args to prevent retry loops from non-Anthropic models (#1144)
- Implement json_schema fallback for OpenAI-compatible providers without native Structured Output (#1343)
- Strip empty Read pages argument in OpenAI-to-Claude translator (#1354)
- Forward Gemini output dimensions for embeddings (#1366)
- Resolve setState-in-effect errors in dashboard components (#1362)
- Gemini CLI: reuse stored OAuth project IDs for quota checks and show clearer setup guidance when the project is missing (#1271, #1428)

## Features
- Add Cloudflare Workers proxy deployer and pool integration (#1360)
- Add Deno Deploy relays support and improved proxy pools dashboard layout (#1437)

## Improvements
- Refactor Tunnel into dedicated Cloudflare and Tailscale manager modules
- Refactor tokenRefresh service with in-flight dedup to prevent refresh_token_reused errors

# v0.4.59 (2026-05-21)

## Fixes
- OAuth: fix login flow on Windows

# v0.4.58 (2026-05-21)

## Features
- xAI Grok provider (OAuth, API key, image)
- Provider limits: paginated accounts with page size controls

## Fixes
- Tailscale: fix connection status on Windows (#1300)
- Tunnel: fix false "checking" when tunnel URL is reachable
- Stream: fix pipe errors on client disconnect/abort

# v0.4.55 (2026-05-18)

## Features
- Xiaomi MiMo Token Plan: region selector (Singapore / China / Europe) — keys are cluster-specific
- Antigravity: risk confirmation dialog before first connection
- Gemini CLI: surface upstream retry delay on 429 errors

## Fixes
- MITM: cannot kill process on macOS under sudo (lsof not found in PATH)
- Stream: false-positive stall timeout on Claude reasoning / Kiro responses
- Tunnel: cannot re-enable after disable (stuck state)
- Tunnel: cloudflared error messages now include log tail for easier debugging
- Language switcher: applies selected locale immediately on close (#1234)
- Antigravity OAuth: metadata now matches the official client

## Improvements
- Gemini CLI: bump engine to 0.34.0
- Re-hide `qwen` (OAuth EOL) and `iflow` (not ready) providers

# v0.4.52 (2026-05-17)

## Features
- Add Vercel AI Gateway provider support (#1183)
- rtk: Kiro format tool result compression — handle conversationState.history & currentMessage, preserve error results, ~13.6% savings (#1194)

## Fixes
- openclaw: normalize agent.model object form `{primary, fallbacks}` before .startsWith → fix TypeError & 'not configured' status (#1216)
- Usage Details pagination: stay inside mobile viewport <640px (#1218)
- Fix test model error
- Fix MIMO provider in Codex
- Disable log file creation when using MITM AG

# v0.4.50 (2026-05-16)

## Fixes
- Fix duplicate tray icon on macOS when hiding to tray
- Fix tray not showing in background mode on macOS
- Fix hide to tray broken on Windows/Linux
- Fix Shutdown button in web UI not working

# v0.4.49 (2026-05-16)

## Features
- Add Kiro provider support: full request/response translation, live model listing, reasoning content support
- Add `buildOutput` RTK filter with autodetect for npm/yarn/cargo build logs
- Add MITM warning notification in tray and dashboard

## Improvements
- Add modalities (input/output) to model configuration for OpenCode
- Fix tray hide-to-tray: keep current process alive instead of spawning detached child (fixes macOS NSStatusItem ghost icon)
- Fix tray kill: graceful shutdown with SIGTERM/SIGKILL escalation
- Fix SIGHUP handling so macOS terminal close doesn't kill tray process
- Hide deprecated providers (qwen, iflow, antigravity)
- Update i18n across 32 languages

## Fixes
- Fix model check (test-models) blocked by dashboardGuard: pass machineId-based CLI token in internal self-calls

# v0.4.46 (2026-05-15)

## Breaking Changes
- Tunnel public URL changed — old tunnel links no longer work, please reconnect to get the new URL