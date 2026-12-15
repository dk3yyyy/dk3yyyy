<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 520px)" srcset="./assets/hero-dark-mobile.svg">
    <source media="(prefers-color-scheme: light) and (max-width: 520px)" srcset="./assets/hero-light-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <img src="./assets/hero-light.svg" width="100%" alt="Python systems that show their work. A real question from my Local Review Intelligence evaluation is typed on a laptop, split into tokens, matched against 123 reviews, and answered with four citations that are all verified.">
  </picture>
</p>

<p align="center">
  <a href="https://joshuanwachinemere.dev">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/joshua-nwachinemere/">LinkedIn</a> ·
  <a href="https://orcid.org/0009-0000-7388-3586">ORCID</a> ·
  <a href="mailto:joshua0nwachinemere@gmail.com">Email</a>
</p>

I build Python LLM systems whose answers can be checked: retrieval with citations that must match their sources, evaluations against honest baselines, and reliability fixes in the agent frameworks other people build on.

## Selected work

| Project | What it is | Evidence |
| --- | --- | --- |
| [**Local Review Intelligence**](https://github.com/dk3yyyy/local_AI_agent) | Local-first RAG over review data. Every citation must map to a retrieved review, and unsupported questions get an honest "no answer". | Hybrid Recall@5 **0.923** vs **0.770** for BM25; structured answers lifted answer success from **0.84** to **0.96** on 30 labelled cases. [Reports](https://github.com/dk3yyyy/local_AI_agent/tree/main/evaluation/results) |
| [**Volyx Lens**](https://github.com/dk3yyyy/volyx-lens) | A private desktop assistant: you choose what it can see and hear, keys stay in the main process. | **v0.9.0** for macOS, Windows and Linux, with checksums and SBOMs on every release. [Product](https://volyxlens.pages.dev/) |
| [**Football Forecasting Lab**](https://github.com/dk3yyyy/football_predictor) | Temporal ML evaluation with frozen holdouts and calibrated models. | **53.77%** accuracy against a **56.70%** bookmaker benchmark on 1,140 matches, and the report says plainly that it does not beat it. [Evaluation](https://github.com/dk3yyyy/football_predictor#verified-evaluation-snapshot) |

<details>
<summary>More work</summary>

- [**Career Ops**](https://github.com/dk3yyyy/career-ops-hermes): local job-search operations, from role discovery to evidence-backed applications and interview preparation.
- [**Evidence-First Article Pipeline**](https://github.com/dk3yyyy/evidence-first-article-pipeline): a workflow and CLI for researched technical articles, with citations checked before publication.

</details>

## Open source

**13 merged pull requests across 9 projects**, mostly on agent reliability, evaluation and tracing:

- [**OpenAI Agents SDK #3991**](https://github.com/openai/openai-agents-python/pull/3991): bounded retries for retryable WebSocket failures before a response starts
- [**Microsoft Agent Framework #7391**](https://github.com/microsoft/agent-framework/pull/7391): excluded tool results no longer leak into Python compaction summaries
- [**Pydantic AI Harness #503**](https://github.com/pydantic/pydantic-ai-harness/pull/503): model retry context survives a host-side Code Mode session reset
- [**Mellea #1471**](https://github.com/generative-computing/mellea/pull/1471): deterministic tracing tests for async spans, context propagation and token usage
- [**FastStream #2961**](https://github.com/ag2ai/faststream/pull/2961): FastAPI 0.140 compatibility with AsyncAPI metadata preserved

<details>
<summary>Eight more</summary>

- [FastStream #2984](https://github.com/ag2ai/faststream/pull/2984): handler exceptions no longer leak under AnyIO
- [FastStream #2976](https://github.com/ag2ai/faststream/pull/2976): new Redis consumer groups read existing entries
- [Pydantic AI Harness #520](https://github.com/pydantic/pydantic-ai-harness/pull/520): URL-safe binary media payloads decode correctly
- [Mellea #1469](https://github.com/generative-computing/mellea/pull/1469): generation workers stop on stream timeout
- [Apache Arrow Rust #10486](https://github.com/apache/arrow-rs/pull/10486)
- [Altair #4089](https://github.com/vega/altair/pull/4089)
- [FastStream FastAPI #2](https://github.com/faststream-community/faststream_fastapi/pull/2)
- [Calkit #1028](https://github.com/calkit/calkit/pull/1028)

</details>

## Tools

**Daily:** Python, FastAPI, asyncio, Ollama, Chroma, pytest, scikit-learn, XGBoost<br>
**Also:** Electron, Swift, React, Docker, GitHub Actions, Playwright, n8n, Azure AI Foundry

## Now

Studying for an MSc in Artificial Intelligence at Northumbria University (to September 2027) and open to AI Engineer roles.
