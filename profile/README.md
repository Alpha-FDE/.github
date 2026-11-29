<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg" />
    <img src="assets/logo.svg" width="56" height="56" alt="AlphaFDE" />
  </picture>
</p>

<p align="center">
  <a href="https://alphafde.cn">alphafde.cn</a> ·
  <a href="#product-matrix">products</a> ·
  <a href="#open-source">open source</a> ·
  <a href="#contact">contact</a>
</p>

<p align="center">
  <a href="https://alphafde.cn"><img src="https://img.shields.io/static/v1?label=website&message=alphafde.cn&labelColor=333333&color=666666" alt="alphafde.cn"></a>
  <a href="https://github.com/Alpha-FDE/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-666666?labelColor=333333" alt="Apache-2.0"></a>
  <a href="https://github.com/AlphaFDE/antigravity-agent-protocol/stargazers"><img src="https://img.shields.io/github/stars/AlphaFDE/antigravity-agent-protocol?label=antigravity&labelColor=333333&color=666666" alt="antigravity-agent-protocol stars"></a>
</p>

<p align="center">
  <a href="README.zh.md">简体中文</a> · English
</p>

---

AlphaFDE is a forward-deployed engineering team based in Hangzhou. Our engineers work inside e-commerce, consumer, cross-border and manufacturing companies, ship agents into real workflows, and hand over the full source and container images. Data and model spend stay on the customer's own servers.

Three layers of product: consumer and creator apps, reusable open agent protocols and local gateways, and enterprise suites delivered on site. Everything below maps to a real repository or a live product.

## Product matrix

### 1 · Consumer & Creator Apps

Desktop, mini-program and interactive web products for individual users. Open repositories link directly; private products list only form and status.

| Product | What it is | Form | Entry |
| :--- | :--- | :--- | :--- |
| **Alpha Studio** | AI visual generation and persona workspace: concurrent generation, template asset library, memory engine | Desktop / private | — |
| **Alpha Nexus** | Local-first AI social multi-account and publishing workspace (Go + Electron) | Desktop / private | — |
| **Watcha MiniApp** | Watcha AI one-page reading and schedule triage; 130KB main bundle, offline fallback | WeChat mini-program | [watcha-wechat-miniapp](https://github.com/AlphaFDE/watcha-wechat-miniapp) |
| **McVibe** | Personal life-log and usage dashboard built on MCP | Web | [mcvibe](https://github.com/AlphaFDE/mcvibe) |
| **Immersive Drama Agent** | Interactive narrative agent with an anti-drift state machine and emotion TTS | Python | [minimax-abab-drama](https://github.com/AlphaFDE/minimax-abab-drama) |
| **Cyber FengShui / Web Labs** | Lightweight consumer web experiences and creative experiments | Web | [code-feng-shui](https://github.com/AlphaFDE/code-feng-shui) · [midnight-duty](https://github.com/AlphaFDE/midnight-duty) |

### 2 · Open Runtime & Gateways

Reusable infrastructure: agent engineering protocols, local gateways that turn desktop clients and account pools into standard APIs, and a zero-dependency orchestration kernel.

| Project | What it is | Tech | Entry |
| :--- | :--- | :--- | :--- |
| **Antigravity Agent Protocol** | Production agentic spec: context purity, anti-drift, red-team audit, TDD verification | Spec | [antigravity-agent-protocol](https://github.com/AlphaFDE/antigravity-agent-protocol) |
| **2API Local Gateway Suite** | Local gateways turning desktop clients and account pools into OpenAI / Responses API | Python / JS | [agy2api](https://github.com/AlphaFDE/agy2api) · [raccoon2api](https://github.com/AlphaFDE/raccoon2api) · [dumate2api](https://github.com/AlphaFDE/dumate2api) · [qwenwork2api](https://github.com/AlphaFDE/qwenwork2api) |
| **GenAI Open Agent** | Zero-dependency, stdlib-only wave-DAG multi-agent orchestration kernel | Python | [genai-open-agent](https://github.com/AlphaFDE/genai-open-agent) |
| **AutoGLM Agent** | On-device self-healing agent: multi-channel grounding, watchdog, trace recording | Python | [zhipu-autoglm-agent](https://github.com/AlphaFDE/zhipu-autoglm-agent) |

### 3 · Enterprise Suites & FDE

On-site delivery for enterprise clients, plus reusable industry suites.

| Project | What it is | Form | Entry |
| :--- | :--- | :--- | :--- |
| **AlphaFDE on-site delivery** | Engineers build custom agents and business systems on site; full source, private deployment | Service | [alphafde.cn](https://alphafde.cn) |
| **alpha-gtm** | Guanying export GTM harness: content production and a lead loop; one person, 30 markets | Backend / Go | [alpha-gtm](https://github.com/AlphaFDE/alpha-gtm) |
| **coze-skills-agent** | E-commerce plugin suite: ad-law compliance, negative-review attribution, English replies | Plugin suite | [coze-skills-agent](https://github.com/AlphaFDE/coze-skills-agent) |
| **AlphaFDE-Studio** | Park policy radar: policy matching and enterprise services | Web | [AlphaFDE-Studio](https://github.com/AlphaFDE/AlphaFDE-Studio) |
| **SUKS InspectAI** | Industrial surface-defect inspection engine, CPU-only, sub-second, three channels | Inspection engine | [suks-suzhou-inspectai](https://github.com/AlphaFDE/suks-suzhou-inspectai) |

## Open source

The infrastructure is open and usable on its own, or as the base for enterprise delivery.

- Agent protocol: [antigravity-agent-protocol](https://github.com/AlphaFDE/antigravity-agent-protocol)
- Local 2API gateways: [agy2api](https://github.com/AlphaFDE/agy2api) · [raccoon2api](https://github.com/AlphaFDE/raccoon2api) · [dumate2api](https://github.com/AlphaFDE/dumate2api) · [qwenwork2api](https://github.com/AlphaFDE/qwenwork2api)
- Orchestration and on-device agents: [genai-open-agent](https://github.com/AlphaFDE/genai-open-agent) · [zhipu-autoglm-agent](https://github.com/AlphaFDE/zhipu-autoglm-agent)

## Field notes

Engineering methodology and on-site delivery records, in Chinese: [articles on AlphaFDE/alphafde](https://github.com/AlphaFDE/alphafde/tree/main/articles).

## Contact

- Website and project inquiries: [alphafde.cn](https://alphafde.cn)
- Business overview and delivery standards: [AlphaFDE/alphaFDE-CN](https://github.com/AlphaFDE/alphaFDE-CN)
- GitHub: [github.com/AlphaFDE](https://github.com/AlphaFDE)

## License

Content and code in the [Alpha-FDE/.github](https://github.com/Alpha-FDE/.github) repository are licensed under the [Apache License 2.0](https://github.com/Alpha-FDE/.github/blob/main/LICENSE).