<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 520px)" srcset="./assets/hero-dark-mobile.svg">
    <source media="(prefers-color-scheme: light) and (max-width: 520px)" srcset="./assets/hero-light-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <img src="./assets/hero-light.svg" width="100%" alt="I build intelligent AI systems. A real question from my Local Review Intelligence evaluation is typed on a laptop, split into 13 tokens, matched against 123 reviews, and answered with four citations that are all verified.">
  </picture>
</p>

<p align="center">
  <a href="https://joshuanwachinemere.dev">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/joshua-nwachinemere/">LinkedIn</a> ·
  <a href="https://orcid.org/0009-0000-7388-3586">ORCID</a> ·
  <a href="mailto:joshua0nwachinemere@gmail.com">Email</a>
</p>

I build intelligent AI systems: retrieval, context and evaluation, with answers you can inspect and the checks that prove them. Most of it is Python, with reliability fixes upstream in the open-source agent frameworks I use.

## Selected work

### [Local Review Intelligence](https://github.com/dk3yyyy/local_AI_agent)

Local-first RAG over review data. Every citation must map to a retrieved review, and questions the evidence can't answer get an explicit "no answer".

On 25 answerable cases, Recall@5 is **0.923** hybrid, **0.913** semantic and **0.770** BM25. The hybrid row comes from a 13 December 2026 run with uncommitted changes; semantic and BM25 are from the clean 1 August 2026 report. Published 0.2.0 records **0.88** answer success, and a later structured-answer run reached **0.96**, also with uncommitted changes. [Reports](https://github.com/dk3yyyy/local_AI_agent/tree/main/evaluation/results)

### [Bug Hunter](https://github.com/dk3yyyy/bug-hunter)

An AI pull-request reviewer that runs on the model you choose. A second, sceptical pass drops weak findings, and instructions hidden in a PR are flagged, not obeyed.

Live instance, 300+ automated tests in CI, and a 30-fixture seeded-bug eval. One live run scored precision and recall 0.885; caveats in the [eval docs](https://github.com/dk3yyyy/bug-hunter/blob/main/docs/EVAL.md). [Live](https://bug-hunter-ty2y.onrender.com)

### [Volyx Lens](https://github.com/dk3yyyy/volyx-lens)

A desktop assistant for macOS, Windows and Linux. It sends only the screen and audio you select to the model provider you configure.

**v0.9.0** beta with checksums and SBOMs on current releases. API keys are kept in the operating system's credential store. [Product](https://volyxlens.pages.dev/)

### [Football Forecasting Lab](https://github.com/dk3yyyy/football_predictor)

Leakage-safe evaluation of a match-outcome model over six Premier League seasons.

**53.03%** accuracy on 1,520 held-out Premier League matches with the 4.0.1 model: above a **44.47%** majority baseline and below the bookmaker's **55.03%**, with log loss worse than bookmaker closing odds in all four test seasons. [Evaluation](https://github.com/dk3yyyy/football_predictor/blob/main/docs/evaluation/e0-rolling-1920-2223-2324-2425-2526.md)

<details>
<summary>More work</summary>

- [**Evidence-First Article Pipeline**](https://github.com/dk3yyyy/evidence-first-article-pipeline): a workflow and CLI for researched technical articles, with citations checked before publication.
- [**Career Ops**](https://github.com/dk3yyyy/career-ops-hermes): local job-search tooling, from role discovery to evidence-backed applications.

</details>

## Open source

**13 merged pull requests across 9 projects**, mostly on agent reliability, evaluation and tracing:

- [**OpenAI Agents SDK #3991**](https://github.com/openai/openai-agents-python/pull/3991): retry WebSocket server errors that happen before a response starts
- [**Microsoft Agent Framework #7391**](https://github.com/microsoft/agent-framework/pull/7391): ignore excluded tool results when Python compacts a conversation
- [**Pydantic AI Harness #503**](https://github.com/pydantic/pydantic-ai-harness/pull/503): report unexpected Code Mode session resets
- [**Mellea #1471**](https://github.com/generative-computing/mellea/pull/1471): tracing coverage with a mocked backend
- [**FastStream #2961**](https://github.com/ag2ai/faststream/pull/2961): support FastAPI 0.140

<details>
<summary>Eight more</summary>

- [FastStream #2984](https://github.com/ag2ai/faststream/pull/2984): stop handler exceptions leaking under AnyIO
- [FastStream #2976](https://github.com/ag2ai/faststream/pull/2976): new Redis consumer groups read existing entries
- [Pydantic AI Harness #520](https://github.com/pydantic/pydantic-ai-harness/pull/520): decode URL-safe binary media payloads
- [Mellea #1469](https://github.com/generative-computing/mellea/pull/1469): stop generation workers on stream timeout
- [FastStream FastAPI #2](https://github.com/faststream-community/faststream_fastapi/pull/2): keep FastStream schema metadata in FastAPI dependencies
- [Apache Arrow Rust #10486](https://github.com/apache/arrow-rs/pull/10486): validate ListView child nullability in arrow-json
- [Altair #4089](https://github.com/vega/altair/pull/4089): report a missing anywidget for JupyterChart
- [Calkit #1028](https://github.com/calkit/calkit/pull/1028): skip unrelated subproject checks for single-item runs

</details>

## Tools

**Daily:** Python, FastAPI, asyncio, Ollama, Chroma, pytest, scikit-learn, XGBoost<br>
**Also:** TypeScript, Electron, Swift, React, Docker, GitHub Actions, Playwright, n8n

## Now

Studying for an MSc in Artificial Intelligence at Northumbria University (to September 2027) and looking for AI Engineer roles in the UK.
