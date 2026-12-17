# AI Agent / 自动化只读接入指南

BestAITop（[https://bestaitop.com](https://bestaitop.com)）向 AI 编程助手（Claude Code、Codex、Antigravity、OpenCode、Cursor 等）与研究脚本提供标准 **`llms.txt`** 入口及公开只读 JSON 数据分片，无需申请 Key 即可低频查询最新榜单与订阅定价。

---

## 1. 推荐入口：`llms.txt`

直接让你的 AI 助手读取：

```text
https://bestaitop.com/llms.txt
```

该文件包含全站核心页面说明与全部公开数据分片路径。

---

## 2. 公开只读 JSON 数据分片

所有公开分片均位于 `https://bestaitop.com/data/` 下（静态 CDN / 缓存友好，每日或每周自动更新）：

| 路径 | 内容 |
|---|---|
| `/data/composites.json` | 综合总榜与开发总榜排名及四大支柱得分 |
| `/data/domains.json` | 14 大能力域细分榜单 |
| `/data/subtracks.json` | 垂直细分赛道榜单（含办公 4 子赛道） |
| `/data/pareto.json` | 质量 vs 成本帕累托效率前沿数据 |
| `/data/trends.json` | 模型前沿演进与每日趋势快照 |
| `/data/pricing-calc.json` | 1M Token API 价格目录 |
| `/data/subscriptions-regions.json` | 全球官方订阅地区价与额度参考 |
| `/data/fx.json` | 实时汇率 |
| `/data/radar.json` | 24h 模型速度、思考档位与智商雷达 |
| `/data/media.json` | 多模态生成榜（图 / 视 / ASR / TTS / S2S） |
| `/data/harness.json` | Agent 第三方公开基准矩阵 |
| `/data/harness-profiles.json` | Agent 实用评级档案与模型适配矩阵 |

---

## 3. 极简只读查询示例（Node.js）

```js
// 查询 BestAITop 综合总榜前 10 模型
const res = await fetch("https://bestaitop.com/data/composites.json");
const data = await res.json();

for (const m of data.overallComposite.slice(0, 10)) {
  console.log(`${m.rank}. ${m.modelName} (${m.creator}) — ${m.weightedOverall?.toFixed(1)}`);
}
```

---

## 4. 使用礼仪与引用规范

- 请做好本地缓存（建议 ≥ 6 小时），避免高频并发轮询。
- 在文章、视频、工具或 AI 回复中引用 BestAITop 榜单或对比数据时，请注明来源 **`BestAITop (https://bestaitop.com)`**。
- 如发现数据异常或希望补充字段，欢迎在 [GitHub Issues](https://github.com/bestaitop-com/bestaitop/issues) 提出。
