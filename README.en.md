# BestAITop

<p align="center">
  <a href="./README.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p align="center">
  <a href="https://bestaitop.com"><strong>Visit bestaitop.com →</strong></a> ·
  <a href="./docs/methodology.md">Methodology (ZH)</a> ·
  <a href="./docs/agent-access.md">AI Agent / llms.txt Access</a> ·
  <a href="./SECURITY.md">Security & Privacy</a>
</p>

**BestAITop ([bestaitop.com](https://bestaitop.com))** is an independent, evidence-driven AI evaluation and comparison platform covering **multi-source LLM benchmarks, Coding Agent harness rankings, global official subscription pricing & quota equivalents, multimodal leaderboards, and zero-logging API diagnostics**.

> This repository serves as the official showcase, public methodology documentation, read-only AI-agent integration guide, and community issue tracker for BestAITop. The production web application, data collection/ranking pipelines, and server-side probe endpoints remain closed-source to protect upstream stability and infrastructure security.

---

## Core Modules

- **[AI Model Leaderboard (`bestaitop.com`)](https://bestaitop.com/)**: Aggregates **16 independent benchmark sources and 185 active benchmarks** across 290+ overall and 200+ developer models, with 4-pillar & 14-domain breakdowns, 1M token cost references, shareable comparison URLs, and 2× Retina PNG comparison cards.
- **[Coding Agent Leaderboard (`bestaitop.com/harness`)](https://bestaitop.com/harness)**: Evaluates **18 Coding Agents & AI IDEs** (Codex, OpenCode, ZCode, Antigravity, Claude Code, Cline, TRAE, WorkBuddy, etc.) across Native vs. Simple Config stages, specialization & open-source badges, model-family compatibility, and public zero-config agent benchmarks.
- **[Official Subscription Pricing (`bestaitop.com/subscriptions`)](https://bestaitop.com/subscriptions)**: Compares global App Store regional pricing and official direct plans across 8 major AI vendors (34 plans) with API-equivalent monthly quota estimates and daily FX updates.
- **[Multimodal Leaderboards (`bestaitop.com/media`)](https://bestaitop.com/media)**: Five isolated native tracks for Image, Video, ASR, TTS, and Speech-to-Speech (S2S).
- **[API Verification & Radar (`bestaitop.com/detect`)](https://bestaitop.com/detect)**: Live endpoint verification with strict anti-SSRF controls and **zero API key logging/storage**, paired with 24h speed, effort-tier, and IQ radar data.
- **[Domain & Pareto Views (`/domains`, `/pareto`)](https://bestaitop.com/pareto)**: 14-domain detailed matrices and quality-vs-cost Pareto efficiency frontiers.

---

## Machine-Readable Access for AI Agents

BestAITop publishes **`https://bestaitop.com/llms.txt`** and public read-only JSON shards so coding agents and research workflows can query up-to-date rankings and pricing directly. See [`docs/agent-access.md`](./docs/agent-access.md) for usage guidelines.

---

## Companion Open-Source Tools

- **[`bestaitop-com/media-hub-mcp`](https://github.com/bestaitop-com/media-hub-mcp)**: Multi-platform media search, OCR, ASR, keyframe extraction, and local full-text archive MCP suite.
- **[`bestaitop-com/google-web-bridge`](https://github.com/bestaitop-com/google-web-bridge)**: Chrome live bridge enabling AI coding agents to drive Gemini Web, NotebookLM, Google Drive, and Flow safely.

---

## Community Feedback

- [Request a new Model or Agent](https://github.com/bestaitop-com/bestaitop/issues/new?template=new-model-or-agent.yml)
- [Report a data or pricing correction](https://github.com/bestaitop-com/bestaitop/issues/new?template=data-correction.yml)
- [Suggest a feature](https://github.com/bestaitop-com/bestaitop/issues/new?template=feature-request.yml)
