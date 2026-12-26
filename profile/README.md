<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/goodput-dev/.github/main/profile/assets/wordmark-dark.png">
    <img src="https://raw.githubusercontent.com/goodput-dev/.github/main/profile/assets/wordmark-light.png" alt="Goodput" width="330">
  </picture>
</p>

<p align="center"><b>Stop choosing models.</b><br>
Goodput picks the model for every step of your agent, judged on cost per successful outcome, and gives you a receipt for every decision.</p>

<p align="center">
  <a href="https://goodput.dev">goodput.dev</a> ·
  <a href="https://docs.goodput.dev">Docs</a> ·
  <a href="https://console.goodput.dev">Console</a>
</p>

---

**Goodput** is an outcome router that sits upstream of OpenRouter. Point any OpenAI SDK at `https://api.goodput.dev/v1`, set `model="goodput/auto"`, and every request is routed by what actually got the job done, not by a leaderboard. Each response carries a receipt: what was chosen, why, what it cost, and what your usual model would have cost.

Underneath it is an open-source toolkit for running, testing, observing and shrinking LLM workloads on your own infrastructure. Each tool stands on its own, and they work best together.

### What we build

| tool | what it does | site |
|---|---|---|
| **[ultrallm](https://github.com/goodput-dev/ultrallm)** | Run every LLM provider behind one gateway your security team will approve: OpenAI-compatible, virtual keys, budgets, caching, guardrails, tamper-evident audit and signed builds. An open-source LiteLLM alternative in a single Rust binary. | [ultrallm.goodput.dev](https://ultrallm.goodput.dev) |
| **[LMStore](https://github.com/goodput-dev/lmstore)** | See what your models actually did: store every trace over OTLP and query it with **LMQL**, a query language built for LLM traces. Evals, datasets and experiments are on the way. | [lmstore.goodput.dev](https://lmstore.goodput.dev) |
| **[simllm](https://github.com/goodput-dev/simllm)** | Test your LLM stack without paying for tokens: a synthetic provider with realistic streaming, latency, refusals and errors, fully offline. | [simllm.goodput.dev](https://simllm.goodput.dev) |
| **[lmdistill](https://github.com/goodput-dev/lmdistill)** | Research automated distillation end to end: find the workloads worth distilling, generate data from a teacher, train a student and check it before it ships. | [lmdistill.goodput.dev](https://lmdistill.goodput.dev) |
| **[route-switch](https://github.com/goodput-dev/route-switch)** | Route across providers and let prompts improve themselves: an OpenAI-compatible router with MIPROv2 prompt optimisation and per-route analytics. | [route-switch.goodput.dev](https://route-switch.goodput.dev) |
| **[goodput](https://github.com/goodput-dev/goodput)** | Drive Goodput from your terminal: sign in once, inspect workloads, runs and receipts, and share that login with ultrallm and lmdistill. | [docs.goodput.dev](https://docs.goodput.dev) |

### How they fit

```text
  your app ──► ultrallm ──────────────► providers  (or Goodput's outcome router)
                  │  OTLP traces            ▲
                  ▼                         │  tests and CI
               LMStore ◄──── simllm ────────┘
                  │  datasets, scores
                  ▼
              lmdistill ──► smaller student model ──► served back through ultrallm
```

- **ultrallm** sends every call to whichever provider you choose, or to Goodput for outcome-based routing.
- **LMStore** keeps the traces and the scores.
- **simllm** stands in for real providers in tests.
- **lmdistill** turns traces from proven workloads into cheaper models.

### Libraries and earlier projects

- **[llmprogram](https://github.com/goodput-dev/llmprogram)**: define LLM programs in YAML with schema-validated inputs and outputs. Also for [TypeScript](https://github.com/goodput-dev/llmprogram-ts) and [Rust](https://github.com/goodput-dev/llmprogram-rs).
- Earlier Goodput projects, now archived and being folded into the tools above:
  - [checkstream](https://github.com/goodput-dev/checkstream): streaming guardrails, going into ultrallm.
  - [llmtrace](https://github.com/goodput-dev/llmtrace): trace UI and SDK ingest, going into LMStore.
  - [lmadapt](https://github.com/goodput-dev/lmadapt): adaptive curricula, going into lmdistill.
  - [coderoute](https://github.com/goodput-dev/coderoute): cache-aware routing for coding agents, going into Goodput's router.
  - [goodput-tune-api](https://github.com/goodput-dev/goodput-tune-api): fine-tuning and hosting, going into Goodput.

### Pick a track

New here? Pick the kind of work you enjoy. Each link is a search of open `good first issue` issues:

- **No code: docs, examples and listings.** [Docs and listing issues](https://github.com/search?q=org%3Agoodput-dev+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+label%3Adocumentation%2Cdocs%2Clisting&type=issues) across every project, including the awesome lists.
- **Rust.** [ultrallm, LMStore, simllm, lmdistill, the goodput CLI and llmprogram-rs](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Agoodput-dev%2Fultrallm+repo%3Agoodput-dev%2Flmstore+repo%3Agoodput-dev%2Fsimllm+repo%3Agoodput-dev%2Flmdistill+repo%3Agoodput-dev%2Fgoodput+repo%3Agoodput-dev%2Fllmprogram-rs&type=issues).
- **Go.** [route-switch](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Agoodput-dev%2Froute-switch&type=issues).
- **Python and TypeScript.** [llmprogram and llmprogram-ts](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Agoodput-dev%2Fllmprogram+repo%3Agoodput-dev%2Fllmprogram-ts&type=issues).

Comment on an issue to claim it. The [contributing guide](https://github.com/goodput-dev/.github/blob/main/CONTRIBUTING.md) covers the rest.

### Finished one? Try a second project

A second project is the quickest way to learn how the pieces fit:

- **simllm with ultrallm, lmdistill or route-switch:** all three use simllm as an offline stand-in for real providers in their quick starts and tests. Know one side? The other will make sense quickly.
- **ultrallm and LMStore:** ultrallm exports traces over OTLP, and LMStore, which stores and queries OTLP traces, is their planned destination.
- **llmprogram in Python, TypeScript and Rust:** the same YAML program format in three languages, so a feature in one is often an issue in the others.
- **[`integration` issues](https://github.com/search?q=org%3Agoodput-dev+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues)** connect a project to the tools people already use.

Merged work is credited on the wall below, and you can list yourself in **[Goodput talent](https://github.com/goodput-dev/talent)** with your merged pull requests as proof of work. Tips: [Standing out as a Goodput contributor](https://github.com/goodput-dev/.github/blob/main/STANDING-OUT.md).

## Contributors

Shipped a merged PR here? Add yourself to the [talent hub](https://github.com/goodput-dev/talent) so clients and employers can find your work.

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/iannini25"><img src="https://github.com/iannini25.png?size=96" width="48" height="48" alt="iannini25" title="iannini25"></a>
<a href="https://github.com/Paradoxicaly"><img src="https://github.com/Paradoxicaly.png?size=96" width="48" height="48" alt="Paradoxicaly" title="Paradoxicaly"></a>
<a href="https://github.com/Dani-Google"><img src="https://github.com/Dani-Google.png?size=96" width="48" height="48" alt="Dani-Google" title="Dani-Google"></a>
<a href="https://github.com/Mahdere2"><img src="https://github.com/Mahdere2.png?size=96" width="48" height="48" alt="Mahdere2" title="Mahdere2"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
<a href="https://github.com/nightlab-agent"><img src="https://github.com/nightlab-agent.png?size=96" width="48" height="48" alt="nightlab-agent" title="nightlab-agent"></a>
<a href="https://github.com/Thauma109"><img src="https://github.com/Thauma109.png?size=96" width="48" height="48" alt="Thauma109" title="Thauma109"></a>
<a href="https://github.com/atirupati7"><img src="https://github.com/atirupati7.png?size=96" width="48" height="48" alt="atirupati7" title="atirupati7"></a>
<a href="https://github.com/GodBoii"><img src="https://github.com/GodBoii.png?size=96" width="48" height="48" alt="GodBoii" title="GodBoii"></a>
<a href="https://github.com/exitliqllm"><img src="https://github.com/exitliqllm.png?size=96" width="48" height="48" alt="exitliqllm" title="exitliqllm"></a>
<a href="https://github.com/Kadafimuamar"><img src="https://github.com/Kadafimuamar.png?size=96" width="48" height="48" alt="Kadafimuamar" title="Kadafimuamar"></a>
<a href="https://github.com/easedai"><img src="https://github.com/easedai.png?size=96" width="48" height="48" alt="easedai" title="easedai"></a>
<a href="https://github.com/rajvveer"><img src="https://github.com/rajvveer.png?size=96" width="48" height="48" alt="rajvveer" title="rajvveer"></a>
<a href="https://github.com/aaqilmohamedkt"><img src="https://github.com/aaqilmohamedkt.png?size=96" width="48" height="48" alt="aaqilmohamedkt" title="aaqilmohamedkt"></a>
<a href="https://github.com/seanhudson"><img src="https://github.com/seanhudson.png?size=96" width="48" height="48" alt="seanhudson" title="seanhudson"></a>
<a href="https://github.com/EwertonLealBR"><img src="https://github.com/EwertonLealBR.png?size=96" width="48" height="48" alt="EwertonLealBR" title="EwertonLealBR"></a>
<a href="https://github.com/astitvabajpai"><img src="https://github.com/astitvabajpai.png?size=96" width="48" height="48" alt="astitvabajpai" title="astitvabajpai"></a>
<a href="https://github.com/cooldk"><img src="https://github.com/cooldk.png?size=96" width="48" height="48" alt="cooldk" title="cooldk"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/orgs/goodput-dev/projects/1) or say hello in [Discussions](https://github.com/orgs/goodput-dev/discussions).

<!-- contributors:end -->

<sub>Building on these tools or running them in production? Open an issue on the relevant repo, or reach us at <a href="https://goodput.dev">goodput.dev</a>.</sub>
