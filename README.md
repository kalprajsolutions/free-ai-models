# 🆓 Free AI Models

[![Models](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FClawLabsAI%2Ffree-ai-models%2Fmain%2Fdata%2Fmodels.json&query=%24.total_free_models&label=free%20models&color=7c3aed&style=flat-square)](data/models.json)
[![Updated daily](https://img.shields.io/badge/updated-daily-4ade80?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**A daily-updated, community-maintained list of every free AI model (free LLM API) available right now.**

No paywalls. No API key required to browse. Updated automatically every 24 hours by GitHub Actions pulling from [OpenRouter](https://openrouter.ai), [Kilo Gateway](https://kilo.ai), [AIHubMix](https://aihubmix.com), [Pollinations AI](https://pollinations.ai), and other public sources.

### [↓ See the full list of free models](#free-models-auto-updated-daily)

> **Don't want to wire up a dozen providers yourself?**
>
> [**ZeroLimitAI**](https://www.zerolimitai.com/developers) — built by the people who maintain this list — gives you **one OpenAI-compatible endpoint** that auto-routes every request to whichever free model is answering best right now, with automatic failover when one hits its rate limit.
>
> [![Get a free API key](https://img.shields.io/badge/Get%20a%20free%20API%20key-OpenAI--compatible-7c3aed?style=for-the-badge)](https://www.zerolimitai.com/developers)
> &nbsp;
> [![Or just chat](https://img.shields.io/badge/Or%20just%20chat-no%20setup-4ade80?style=for-the-badge)](https://www.zerolimitai.com/register)
>
> <sub>Free key · no card · $0 inference — [see how it works ↓](#one-api-for-whichever-model-is-1-today)</sub>

---

## Why this exists

The free AI model landscape changes **every week** — models get added, rate limits change, providers shut down without notice. This repo tracks it all automatically so you don't have to.

**Use it to:**
- Find the best free model for your current task
- Track which providers offer the most generous free tiers
- Get notified of new free models via GitHub Watch → Releases
- Build your own routing logic on top of real-time data

---

## What's in the data

Each model entry includes:

| Field | Description |
|-------|-------------|
| `id` | Full model ID (e.g. `google/gemini-2.5-flash:free`) |
| `name` | Human-readable name |
| `provider` | Who made the model |
| `context_window` | Max tokens in context |
| `max_output` | Max tokens per response |
| `modalities` | text / vision / files |
| `rate_limit` | Known rate limit (req/min or tokens/day) |
| `source` | Where to access it |

→ Raw data: [`data/models.json`](data/models.json)

---

## Free models (auto-updated daily)

<!-- TABLE_START -->
> Last updated: **Wed, 16 Dec 2026 00:02:15 UTC** · 80 models tracked

| # | Model | Provider | Context | Modalities | Rate Limit | Source |
|---|-------|----------|---------|------------|------------|--------|
| 1 | **SubQ Savant 1.4** | Subquadratic | 4M | 💬 text, 🖼️ vision, 📄 files | 200 req/hour (anonymous, no auth) · higher for signed-in accounts | [link](https://kilo.ai/docs/gateway/models-and-providers) |
| 2 | **Meta: Muse Ember 1.1 (free)** | Meta | 1M | 💬 text, 🖼️ vision, video, 📄 files, audio | varies | [link](https://openrouter.ai/meta/muse-ember-1.1:free) |
| 3 | **Z.ai: GLM Latest (free)** | ~z ai | 1M | 💬 text | varies | [link](https://openrouter.ai/~z-ai/glm-latest:free) |
| 4 | **Z.ai: GLM 5.3 (free)** | Z ai | 1M | 💬 text | varies | [link](https://openrouter.ai/z-ai/glm-5.3:free) |
| 5 | **Google: Lyria 3 Pro Preview** | Google | 1M | 💬 text, 🖼️ vision, audio | varies | [link](https://openrouter.ai/google/lyria-3-pro-preview) |
| 6 | **Google: Lyria 3 Clip Preview** | Google | 1M | 💬 text, 🖼️ vision, audio | varies | [link](https://openrouter.ai/google/lyria-3-clip-preview) |
| 7 | **Meta: Muse Ember 1.1** | Meta | 1M | 💬 text, 🖼️ vision, 📄 files | 200 req/hour (anonymous, no auth) · higher for signed-in accounts | [link](https://kilo.ai/docs/gateway/models-and-providers) |
| 8 | **Muse Ember 1.1 (free)** | Meta | 1M | 💬 text, 🖼️ vision, video, audio, 📄 files | varies | [link](https://aihubmix.com/models) |
| 9 | **Xiaomi Mimo V2.6 Pro (free)** | Xiaomi | 1M | 💬 text, 🖼️ vision, video, audio | varies | [link](https://aihubmix.com/models) |
| 10 | **Coding GLM 5.3 (free)** | Zhipu | 1M | 💬 text | varies | [link](https://aihubmix.com/models) |
| 11 | **Xiaomi Mimo V2.6 Flash (free)** | Xiaomi | 1M | 💬 text, 🖼️ vision, video, audio | varies | [link](https://aihubmix.com/models) |
| 12 | **Nemotron 3.5 Lightning (free)** | Nvidia | 1M | 💬 text | varies | [link](https://aihubmix.com/models) |
| 13 | **Coding Kimi K3 (free)** | Moonshot | 1M | 💬 text, 🖼️ vision, video | varies | [link](https://aihubmix.com/models) |
| 14 | **Nemotron 3 Ultra 550B A55B (free)** | Nvidia | 1M | 💬 text | varies | [link](https://aihubmix.com/models) |
| 15 | **Coding GLM 5.4 (free)** | Zhipu | 1M | 💬 text, 🖼️ vision, video, document | varies | [link](https://aihubmix.com/models) |
| 16 | **Gemini 2.0 Flash** | Pollinations AI | 1M | 💬 text, 🖼️ vision | unlimited (no auth) | [link](https://pollinations.ai) |
| 17 | **ScaleDown: Toolcall (free)** | Scaledown | 1M | 💬 text | varies | [link](https://openrouter.ai/scaledown/toolcall:free) |
| 18 | **NVIDIA: Nemotron 3.5 Super VL (free)** | Nvidia | 1M | 💬 text, 🖼️ vision, video | 40 req/min | [link](https://openrouter.ai/nvidia/nemotron-3.5-super-vl:free) |
| 19 | **NVIDIA: Nemotron 3.5 Lightning (free)** | Nvidia | 1M | 💬 text | 40 req/min | [link](https://openrouter.ai/nvidia/nemotron-3.5-lightning:free) |
| 20 | **NVIDIA: Nemotron 3 Ultra (free)** | Nvidia | 1M | 💬 text | 40 req/min | [link](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b:free) |
| 21 | **ScaleDown: Toolcall** | Scaledown | 1M | 💬 text | 200 req/hour (anonymous, no auth) · higher for signed-in accounts | [link](https://kilo.ai/docs/gateway/models-and-providers) |
| 22 | **Coding GLM 5.3 Flash (free)** | Zhipu | 1M | 💬 text, 🖼️ vision, video | varies | [link](https://aihubmix.com/models) |
| 23 | **Coding GLM 5.2 (free)** | Zhipu | 1M | 💬 text | varies | [link](https://aihubmix.com/models) |
| 24 | **Coding MiniMax M3 (free)** | Minimax | 1M | 💬 text, 🖼️ vision, video | varies | [link](https://aihubmix.com/models) |
| 25 | **Qwen3.6 Plus Preview (free)** | Alibaba | 1M | 💬 text | 20 req/min | [link](https://aihubmix.com/models) |
| 26 | **Upstage: Solar Mini 4.5 (free)** | Upstage | 524K | 💬 text | 200 req/hour (anonymous, no auth) · higher for signed-in accounts | [link](https://kilo.ai/docs/gateway/models-and-providers) |
| 27 | **Dots 3 Note Preview (free)** | Dots studio | 524K | 💬 text, 🖼️ vision, video, audio | varies | [link](https://aihubmix.com/models) |
| 28 | **Recursive: Flint Latest (free)** | ~recursive | 262K | 💬 text | varies | [link](https://openrouter.ai/~recursive/flint-latest:free) |
| 29 | **Recursive: Flint 1.1 (free)** | Recursive | 262K | 💬 text | varies | [link](https://openrouter.ai/recursive/flint-v1.1:free) |
| 30 | **LiquidAI: LFM3-1.7B (free)** | Liquid | 262K | 💬 text | 10 req/min | [link](https://openrouter.ai/liquid/lfm-3-1.7b:free) |
| 31 | **Google: Gemma 4 26B A4B  (free)** | Google | 262K | 🖼️ vision, 💬 text, video | varies | [link](https://openrouter.ai/google/gemma-4-26b-a4b-it:free) |
| 32 | **Google: Gemma 4 31B (free)** | Google | 262K | 🖼️ vision, 💬 text, video | varies | [link](https://openrouter.ai/google/gemma-4-31b-it:free) |
| 33 | **Recursive: Flint v1.1** | Recursive | 262K | 💬 text | 200 req/hour (anonymous, no auth) · higher for signed-in accounts | [link](https://kilo.ai/docs/gateway/models-and-providers) |
| 34 | **Agents A1 (free)** | AIHubMix | 262K | 💬 text, 🖼️ vision | varies | [link](https://aihubmix.com/models) |
| 35 | **Intern S2 (free)** | AIHubMix | 262K | 💬 text, 🖼️ vision | varies | [link](https://aihubmix.com/models) |
| 36 | **Nemotron 3 Nano Omni 30B A3B (reasoning) (free)** | Nvidia | 262K | 💬 text, 🖼️ vision, video, audio | varies | [link](https://aihubmix.com/models) |
| 37 | **Gemma 4 31B It (free)** | Google | 262K | 💬 text, 🖼️ vision, video | varies | [link](https://aihubmix.com/models) |
| 38 | **Gemma 4 26B A4B It (free)** | Google | 262K | 💬 text, 🖼️ vision, video | varies | [link](https://aihubmix.com/models) |
| 39 | **K2.6 Code Preview (free)** | Moonshot | 262K | 💬 text, 🖼️ vision, video | varies | [link](https://aihubmix.com/models) |
| 40 | **NVIDIA: Nemotron 3 Nano Omni (free)** | Nvidia | 256K | 💬 text, audio, 🖼️ vision, video | 40 req/min | [link](https://openrouter.ai/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free) |
| 41 | **Auto Free** | Kilo auto | 256K | 💬 text | 200 req/hour (anonymous, no auth) · higher for signed-in accounts | [link](https://kilo.ai/docs/gateway/models-and-providers) |
| 42 | **Glyph Cluster** | Stealth | 256K | 💬 text | 200 req/hour (anonymous, no auth) · higher for signed-in accounts | [link](https://kilo.ai/docs/gateway/models-and-providers) |
| 43 | **North Mini Code (free)** | Cohere | 256K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 44 | **Kimi For Coding (free)** | Moonshot | 256K | 💬 text, 🖼️ vision, video | varies | [link](https://aihubmix.com/models) |
| 45 | **MiMo V2 Flash (free)** | AIHubMix | 256K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 46 | **Coding MiniMax M2.7 (free)** | Minimax | 205K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 47 | **Coding GLM 5 Turbo (free)** | Zhipu | 205K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 48 | **Coding MiniMax M2.5 (free)** | Minimax | 205K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 49 | **Coding MiniMax M2.1 (free)** | Minimax | 205K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 50 | **Coding MiniMax M2 (free)** | Minimax | 205K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 51 | **Free Models Router** | Openrouter | 200K | 💬 text, 🖼️ vision | varies | [link](https://openrouter.ai/openrouter/free) |
| 52 | **Coding GLM 5.1 (free)** | Zhipu | 200K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 53 | **Coding GLM 5 (free)** | Zhipu | 200K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 54 | **GLM 4.7 Flash (free)** | Zhipu | 200K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 55 | **Coding GLM 4.7 (free)** | Zhipu | 200K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 56 | **Coding GLM 4.6 (free)** | Zhipu | 200K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 57 | **Arrow 2.5** | Quiverai | 131K | 💬 text, 🖼️ vision | 200 req/hour (anonymous, no auth) · higher for signed-in accounts | [link](https://kilo.ai/docs/gateway/models-and-providers) |
| 58 | **Lfm 2.5 2.6b (free)** | Liquid | 131K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 59 | **GPT Realtime 2.1** | Openai | 128K | 💬 text, audio, 🖼️ vision | varies | [link](https://aihubmix.com/models) |
| 60 | **Mistral Nemo** | Pollinations AI | 128K | 💬 text | unlimited (no auth) | [link](https://pollinations.ai) |
| 61 | **Mistral Small 3.2** | Pollinations AI | 128K | 💬 text | unlimited (no auth) | [link](https://pollinations.ai) |
| 62 | **GPT-4o** | Pollinations AI | 128K | 💬 text, 🖼️ vision | unlimited (no auth) | [link](https://pollinations.ai) |
| 63 | **ScaleDown: Toolcall Fast (free)** | Scaledown | 100K | 💬 text | varies | [link](https://openrouter.ai/scaledown/toolcall-fast:free) |
| 64 | **Decision Model Preview** | AIHubMix | 64K | 💬 text | varies | [link](https://aihubmix.com/models) |
| 65 | **Jina Ocr V1** | AIHubMix | 32K | 🖼️ vision, 💬 text | varies | [link](https://aihubmix.com/models) |
| 66 | **Happywan** | Alibaba | — | 💬 text, 🖼️ vision, video, audio | varies | [link](https://aihubmix.com/models) |
| 67 | **Happywan Prime** | Alibaba | — | 💬 text, 🖼️ vision, video, audio | varies | [link](https://aihubmix.com/models) |
| 68 | **GLM 5.3 (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 69 | **GLM (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 70 | **Doubao Seedream 5.5** | Bytedance | — | 💬 text, 🖼️ vision | varies | [link](https://aihubmix.com/models) |
| 71 | **Flint (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 72 | **Flint V1.1 (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 73 | **Particle 1 (free)** | AIHubMix | — | 💬 text, 🖼️ vision | varies | [link](https://aihubmix.com/models) |
| 74 | **Lfm 3 1.7b (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 75 | **Nemotron 3.5 Super VL (free)** | AIHubMix | — | 💬 text, 🖼️ vision | varies | [link](https://aihubmix.com/models) |
| 76 | **Span 01 Lite (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 77 | **Elephant 1 (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 78 | **Mammoth 1 (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 79 | **ERNIE 5.5 Flash Preview (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
| 80 | **Flint V1.0 (free)** | AIHubMix | — | 💬 text | varies | [link](https://aihubmix.com/models) |
<!-- TABLE_END -->

---

## How the tracking works

```
GitHub Actions (daily 04:00 UTC)
         │
         ▼
  fetch-models.js
         │
         ├── Reads config/sources.json (all gateways, run in parallel)
         │
         ├── GET openrouter.ai/api/v1/models        (no auth required)
         ├── GET api.kilo.ai/api/gateway/models     (no auth required)
         ├── GET aihubmix.com/api/v1/models         (no auth required)
         ├── GET api.tokenrouter.com/v1/models      (optional TOKENROUTER_API_KEY)
         │   └── filter: pricing at $0 (or ":free"/"-free" name suffix)
         │
         ├── Static list: Pollinations AI, etc. (config/custom-providers.json)
         │
         └── Writes:
             ├── data/models.json       ← current snapshot
             ├── data/history/YYYY-MM-DD.json
             └── README.md              ← table regenerated
```

No scraping, no reverse engineering — only public official APIs.

**Adding a gateway:** edit `config/sources.json` — add an entry with the
gateway's models URL and response `format` (`openrouter`, `aihubmix`, or
`openai`). No code changes needed unless the catalog uses a new response
shape; then add a normalizer to `NORMALIZERS` in
[`scripts/fetch-models.js`](scripts/fetch-models.js).

---

## One API for whichever model is #1 today

Tracking the list is the easy part — keeping your app pointed at the current
best free model (as rate limits shift and providers come and go) is the pain.

**[ZeroLimitAI](https://www.zerolimitai.com/developers)** does it for you with an
**OpenAI-compatible** endpoint. Send `model: "auto"` and ZeroOptimize™ routes
every request to the top-ranked free model available — with automatic
failover when one rate-limits. Change two lines, pay $0:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://www.zerolimitai.com/api/v1",
    api_key="YOUR_FREE_KEY",
)

# ZeroOptimize™ picks the best free model from this tracker, per request
resp = client.chat.completions.create(
    model="auto",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(resp.choices[0].message.content)
```

[![Free API key](https://img.shields.io/badge/Get%20a%20free%20API%20key-OpenAI--compatible-7c3aed?style=for-the-badge)](https://www.zerolimitai.com/developers)
&nbsp;
[![Try the chat](https://img.shields.io/badge/Or%20just%20chat-no%20setup-4ade80?style=for-the-badge)](https://www.zerolimitai.com/register)

---

## Why the router often answers with a model that isn't on this page

If you use that endpoint and check which model replied, it will regularly be one
you can't find in the table above. That's expected, and it's the whole point.

**This repo answers "what free models exist?"** It reads the public catalogues —
the OpenRouter API and Pollinations — once a day and lists everything priced at
$0. That's a catalogue.

**The router answers "which of them will actually reply, right now?"** It reaches
providers this list doesn't track at all (Cloudflare Workers AI, Cerebras,
Together, Groq), scores each candidate across ten dimensions — arena ELO,
context, latency, recency, availability — and drops any that start failing,
retrying the next one automatically.

So the two lists diverge for two reasons: **different sources, and different
questions.** A model can sit on this page and still be unusable today — rate
limited down to nothing, quietly renamed, or an endpoint that has stopped
serving. Finding that out is the part that costs you an afternoon, and it's the
part worth automating.

Use this list to see the landscape. Use the router when you'd rather not
maintain the plumbing yourself.

---

## Contributing

Found a free model we're missing? Open a PR:

- **Single model from a gateway with no catalog API** — add it to the
  `providers` array in [`config/custom-providers.json`](config/custom-providers.json).
- **A whole gateway whose catalog we should auto-fetch** — add an entry to
  [`config/sources.json`](config/sources.json) (see the `_schema` block there).

**Guidelines:**
- Model must be genuinely free (no hidden fees, no trial-only)
- Must have a public API endpoint
- Include rate limit info if known

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## Who maintains this

This tracker is built and kept current by the team behind
[**ZeroLimitAI**](https://www.zerolimitai.com), a multi-model AI platform whose
router — ZeroOptimize™ — runs on exactly this data. Keeping the list accurate
isn't a side project for us: it's what our own product depends on every day.

The data stays free, MIT-licensed and provider-neutral. If a model belongs here,
it goes in whether or not we route to it.

---

## Related projects

- [openrouter.ai](https://openrouter.ai) — API gateway for 200+ models
- [lmarena.ai](https://lmarena.ai) — LLM battle arena & ELO rankings
- [ZeroLimitAI](https://www.zerolimitai.com) — free AI chat + an OpenAI-compatible API that routes across this list

---

## License

MIT — use freely, attribution appreciated.

---

<div align="center">
<sub>Maintained by <a href="https://www.zerolimitai.com"><b>ZeroLimitAI</b></a> ·
<a href="https://www.zerolimitai.com/developers">Free API</a> ·
<a href="https://www.zerolimitai.com/register">Try the chat</a></sub>
</div>
