# BestAITop

<p align="center">
  <strong>简体中文</strong> ·
  <a href="./README.en.md">English</a>
</p>

<p align="center">
  <a href="https://bestaitop.com"><strong>立即访问 bestaitop.com →</strong></a> ·
  <a href="./docs/methodology.md">评测方法论</a> ·
  <a href="./docs/agent-access.md">AI Agent / llms.txt 接入</a> ·
  <a href="./SECURITY.md">安全与隐私说明</a> ·
  <a href="https://github.com/bestaitop-com/bestaitop/issues">反馈与纠错</a>
</p>

**BestAITop（[bestaitop.com](https://bestaitop.com)）** 是一个面向开发者与重度 AI 用户的**多源实证 AI 评测与比价平台**，一站式覆盖 **AI 模型综合榜、Coding Agent 实测榜、全球官方订阅低价与真实额度比价、多模态生成榜，以及零落盘 API 验真与速度雷达**。

> 本仓库为 BestAITop 官方展示、评测方法论文档、公开数据接入说明与社区反馈入口。网站前端代码、数据采集与排名管线以及服务端探测接口保持闭源维护，以保障上游数据源稳定与服务端安全边界。

---

## 核心板块一览

| 板块 | 在线入口 | 核心解决什么问题 |
|---|---|---|
| **AI 模型综合榜** | [bestaitop.com](https://bestaitop.com/) | 汇总 **16 个权威评测源、185 项活跃基准**，覆盖 290+ 综合模型与 200+ 开发模型；支持按场景筛选、横向对比（一键生成对比链接与高清分享图）与 1M Token 成本对照 |
| **Agent 排行榜** | [bestaitop.com/harness](https://bestaitop.com/harness) | 收录 **18 款主流 Coding Agent / AI IDE**（Codex、OpenCode、ZCode、Antigravity 反重力、Claude Code、Cline、TRAE、WorkBuddy 等），按原生配置 / 简单配置四维 S–D 评级，明确标注模型特化、开源状态与模型家族适配，附带第三方公开跑分矩阵 |
| **官方订阅比价** | [bestaitop.com/subscriptions](https://bestaitop.com/subscriptions) | 覆盖 OpenAI、Anthropic、Google、xAI、GLM、Kimi、MiniMax、OpenCode Go 共 8 大厂商、34 个官方套餐、全球 App Store 地区价与官网直购价，换算等值 API 月度额度 |
| **多模态生成榜** | [bestaitop.com/media](https://bestaitop.com/media) | 独立拆分图像生成/编辑、视频生成、语音识别（ASR）、语音合成（TTS）与语音对话（S2S）5 条赛道 |
| **API 检测与雷达** | [bestaitop.com/detect](https://bestaitop.com/detect) | 实时检测接口连通性、速度与思考档位，搭配 24h 实时吞吐与智商雷达；**用户 API Key 严格零落盘、零日志** |
| **细分领域 & 帕累托** | [/domains](https://bestaitop.com/domains) · [/pareto](https://bestaitop.com/pareto) | 14 大能力域细分排名 + 质量 vs 单任务成本帕累托效率前沿曲线 |

---

## 页面预览

### 1. AI 模型综合榜与横向对比

支持按能力域、开源/闭源、最新系列筛选，并支持多模型横向对比（自动同步对比 URL，一键复制/下载带网址高清 PNG 分享图）。

![BestAITop AI 模型综合榜](./docs/assets/models-leaderboard.png)

### 2. Agent 排行榜（原生配置 / 简单配置 + 模型特化与开源标识）

清晰区分多模型通用 Agent 与原厂特化工具（GPT 特化 / Gemini 特化 / Claude 特化），支持「综合均衡」与「纯终端 CLI」双视图切换，以及多 Agent 对比链接与分享图生成。

![BestAITop Agent 排行榜](./docs/assets/agent-leaderboard.png)

### 3. 全球官方订阅比价与真实额度换算

每日自动同步实时汇率与全球 App Store 地区定价，直观展示跨区最低价、苹果税差异与月度等值 API 额度。

![BestAITop 官方订阅比价](./docs/assets/subscriptions-pricing.png)

---

## 数据更新机制

- **每日自动更新**：实时汇率、全球官方订阅地区价与额度参考、1M Token API 价格目录、模型速度与智商雷达、Agent 第三方公开跑分榜、多模态榜与每日趋势快照（具备自动异常校验与原子回滚保护）。
- **每周全量重算**：重新拉取 16 源 185 项基准并执行分层校准、饱和度惩罚与覆盖度收缩计算。
- **人工实机维护**：Agent 主榜实测体验档案随新版本发布持续复测更新。

详细算法原则与四维 S–D 评级标准见 **[评测方法论文档 (`docs/methodology.md`)](./docs/methodology.md)**。

---

## 让你的 AI Agent 直接查询 BestAITop

BestAITop 原生提供机器可读索引 **`https://bestaitop.com/llms.txt`** 与公开只读 JSON 数据分片，可直接供 Claude Code、Codex、Antigravity、OpenCode 等工具引用最新榜单与订阅定价。

接入方式与只读示例代码见 **[AI Agent 接入指南 (`docs/agent-access.md`)](./docs/agent-access.md)**。

---

## 社区共建与反馈

欢迎通过 GitHub Issues 参与改进 BestAITop：

- 🆕 **[申请收录新模型或新 Agent](https://github.com/bestaitop-com/bestaitop/issues/new?template=new-model-or-agent.yml)**（例如希望新增某款 AI IDE、Coding CLI 或新发布模型）
- 🔧 **[数据纠错与价格/额度反馈](https://github.com/bestaitop-com/bestaitop/issues/new?template=data-correction.yml)**（发现订阅涨价、套餐变更、协议支持变化或榜单笔误）
- 💡 **[功能建议与体验优化](https://github.com/bestaitop-com/bestaitop/issues/new?template=feature-request.yml)**

---

## BestAITop 开源生态

除了在线评测平台，我们也开源了配套的 AI Agent 工具链：

- **[`media-hub-mcp`](https://github.com/bestaitop-com/media-hub-mcp)**：让 AI 助手直接检索、读取、OCR、语音转写并归档 B站 / YouTube / X / 知乎 / 抖音 / 小红书内容的 MCP 套件
- **[`google-web-bridge`](https://github.com/bestaitop-com/google-web-bridge)**：让 AI 编程助手安全调用网页版 Gemini（Chat / Task / Deep Research）、NotebookLM、Google Drive 与 Flow 创作工具的桥接套件

---

## 许可说明

本仓库中的公开文档、方法论说明与示例代码采用 **[CC BY 4.0](./LICENSE)** 协议（转载或引用数据请注明来源 `BestAITop · https://bestaitop.com`）。BestAITop 网站线上服务代码、数据采集与排名管线归 BestAITop 所有，未在本仓库开源。
