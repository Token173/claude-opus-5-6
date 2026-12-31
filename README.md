# Claude Opus 5.6 与 Sonnet 5.6 中转 API：国内直连 claude-opus-5-6、claude-sonnet-5-6 怎么接

Anthropic 于 2027 年 12 月 21 日发布 Claude Opus 5.6 和 Claude Sonnet 5.6，API 模型 ID 分别是 `claude-opus-5-6` 和 `claude-sonnet-5-6`。两款都是同价换代：Opus 5.6 输入 $4 / 输出 $20，Sonnet 5.6 输入 $2 / 输出 $10，和 5.5 一样。

官方 `api.anthropic.com` 在国内连不上，这个仓库讲怎么通过 Token173（<https://token173.net>）的国内入口调这两个模型，Anthropic 原生协议和 OpenAI 兼容协议两条路都能走。

## 模型清单

| 模型 ID | 定位 | 输入 / 输出（每百万 token） | 上下文 / 最大输出 |
|---|---|---|---|
| `claude-opus-5-6` | 新旗舰：长程 Agent 编码、专业知识工作、视觉与空间理解 | $4 / $20，缓存读 $0.20 | 1M / 128K |
| `claude-sonnet-5-6` | 速度与智能的平衡，高频日常与规模化任务，免费版默认 | $2 / $10，缓存读 $0.10 | 1M / 128K |
| `claude-opus-5-5` | 上一代旗舰，同价但不建议新项目再用 | $4 / $20 | 1M / 128K |
| `claude-sonnet-5-5` | 上一代主力 | $2 / $10 | 1M / 128K |
| `claude-fable-5-2` | 前沿任务线，单价最高 | $8 / $40 | 1M / 128K |
| `claude-haiku-5-5` | 分类、抽取、路由等超高频小任务 | $0.10 / $0.50 起 | — |

Batch 批处理半价：Opus 5.6 为 $2 / $10，Sonnet 5.6 为 $1 / $5。Opus 5.6 另有 Fast 快速档 $8 / $40，最高约 2.5 倍速度，发布时只在 Google Cloud 上提供。两款知识截止都为 2027 年 10 月，官方承诺 2027 年 12 月 21 日前不会退役。

## 5.6 相对 5.5 改了什么

**Claude Opus 5.6**：官方说是对 Opus 5.5 的大幅改进，更较真，会更深地读原始资料、更多次地检查自己的结果。最明显的提升在视觉和空间感知——搭仿真、做可视化、前端开发、读密集图表和文档、生成 3D 模型，以及靠写代码产出图像和视频（它本身不是图像/视频模型）。官方演示里，让它用十分钟在浏览器标签页里搭一台能跑 Linux 桌面的虚拟电脑，Opus 5.5 没做完，Opus 5.6 五次里成功三次。

**Claude Sonnet 5.6**：定位是「速度与智能的最佳组合」，任务做得更稳。外部测试者让它审计 540 页公司文档，Sonnet 5.6 找出了 94% 的人为埋错，Sonnet 5.5 只有 65%。在修设计稿与代码不一致的 bug 上，比 5.5 多修了 34%。它现在是 claude.ai 免费版的默认模型。

## 官方评测口径对比

下表来自 Anthropic 发布公告，除特别说明外取各模型最高 effort 档，属于厂商自测。

| 评测项 | Opus 5.6 | Opus 5.5 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon |
|---|---|---|---|---|---|
| FrontierCode 2.0 Main（编程） | 57.6% | 47.3% | 52.1% | 44.1% | 46.2% |
| Terminal-Bench 4.1（终端编程） | 73.0% | 69.2% | 67.9% | 67.3% | 65.2% |
| Terminal-Bench-Science 0.1（科研） | 79.3% | 58.7% | 74.9% | 78.9% | 70.5% |
| Harvey LAB 2.0（法律，Elo） | 2219 | 2031 | 2109 | 1996 | 1719 |
| AA Intelligence Index v5.1 | 65 | 55 | 59 | 61 | 59 |
| AutomationBench 1.5（业务流程） | 63.0% | 27.0% | 50.0% | 45.0% | 71.0% |
| HealthBench Professional | 76.7% | 71.4% | 76.1% | 72.0% | 75.1% |
| BenchCAD 2.1（带工具） | 91.4% | 65.3% | 82.0% | — | — |
| RoboDojo Sim（机器人仿真） | 82.2% | 39.4% | 59.6% | 75.5% | 44.2% |

几个要点：

- Opus 5.6 在披露的十项里都赢过 Opus 5.5 和 Fable 5.2，单价只有 Fable 的一半。
- Gemini 4 Neon 在 AutomationBench 1.5 上以 71.0% 领先，Opus 5.6 只有 63.0%，纯业务流程自动化别急着全切。
- Sonnet 5.6 在 Terminal-Bench 4.1 上 67.9%，略低于 Sonnet 5.5 的 68.8%，其余项目基本都高过前代。
- 默认档位（两款都是 Medium）差距更大：FrontierCode 2.0 上 Medium 档 Opus 5.6 得 56%（Opus 5.5 为 31%），Sonnet 5.6 得 47%（Sonnet 5.5 为 15%，但单次成本 $0.59 高于 5.5 的 $0.37）；Sonnet 5.6 调到 Low 级仍有 42%，成本 $0.48。

## 从 5.5 迁过来要注意的 API 变化

1. **思考不能关。** 两款都是 adaptive thinking 常开，请求里关闭 thinking 会直接报错。原来 Sonnet 5.5 不带 thinking 的用法，改成 effort 设 Low 并调大 `max_tokens`。
2. **Sonnet 5.6 默认 effort 从 High 降到 Medium。** 想和 5.5 公平对比要显式指定 effort。
3. **Opus 5.6 要求 30 天数据保留。** 除非组织符合零数据保留（ZDR）条件，否则 API 返回 400，迁移前先和合规确认。
4. **对话中途编辑会报 400。** 修改历史轮次、系统提示词或工具列表可能返回 "bound to a different conversation"，会裁剪历史的 Agent 要检查。
5. **结构化输出。** 响应可能以 `schema_enforcement_failed` 这个 stop_reason 结尾，解析 JSON 前先检查；多数非标准 JSON Schema 关键字现在会直接 400。
6. **MCP 服务器名**：像 `localhost:8080` 这样的名字会返回 400。
7. **computer use 工具版本**：`computer_20251124` 在 Bedrock 上返回 400，改到 `computer_toolset_20260801`。
8. **Batch 输出**：`output-300k` beta 头不再生效，批处理输出上限停在 128K。

一个好变化：单次请求可携带的 strict tools 上限从 5.5 的 20 个提升到 256 个。

## 安全护栏

两款模型对生物、网络安全、一小块 AI 研究（只针对 LLM 预训练）和密码学有更严的分类器防护。命中后，App 里会自动转给更早的模型；在 API 侧需要开发者自己开启。Anthropic 表示 Opus 5.6 的发布因此推迟过——在没有护栏的情况下它达到了 RSP 的 CB-2 阈值。涉及生物、密码学或预训练研究的团队，建议先留在 5.5 或申请官方的验证计划。

## 怎么选

| 你的情况 | 建议 |
|---|---|
| 现在用 Opus 5.5 | 同价、评测更高，过一遍迁移清单就切 |
| 现在用 Sonnet 5.5 | 先在 Low / Medium 档实测，编程提升大，默认档成本会涨一点 |
| 现在用 Fable 5.2 | 拿 Opus 5.6 对照，多数项目上 5.6 更便宜也更强 |
| 高频、边界清楚的活 | `claude-sonnet-5-6` |
| 长程编码、读图读表、长时间无人值守 | `claude-opus-5-6` |

## Anthropic 原生协议调用

```bash
curl https://token173.net/v1/messages \
  -H "x-api-key: sk-你的令牌" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 2048,
    "messages": [{"role": "user", "content": "这个函数有什么性能问题？"}]
  }'
```

Python SDK：

```python
import anthropic

client = anthropic.Anthropic(
    api_key="sk-你的令牌",
    base_url="https://token173.net",
)

msg = client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "把这段代码改成异步。"}],
)
```

## Claude Code 接入

```bash
export ANTHROPIC_BASE_URL="https://token173.net"
export ANTHROPIC_API_KEY="sk-你的令牌"
```

Base URL 末尾**不要加 `/v1`**，加了会 404。改完重启终端，进 Claude Code 后用 `/model claude-opus-5-6` 切换模型。

## 接入前核对

1. ID 从 `/v1/models` 复制：是 `claude-opus-5-6`、`claude-sonnet-5-6`，带点号的 `claude-opus-5.6` 部分客户端会当成不同名字。
2. 确认平台是否已上架这两个 ID，以 Token173 控制台当前模型列表为准；没上架前保留降级到 `claude-opus-5-5` / `claude-sonnet-5-5` 的路径。
3. 检查 thinking 参数：关闭思考的请求会被拒绝。
4. Effort 档位显式写，尤其 Sonnet 5.6 默认档位变了。
5. Opus 5.6 项目先确认 30 天数据保留的合规口径。

型号、价格和计费档位都会调整，接入前以平台控制台与 Anthropic 官方模型页当前公示为准。

## 相关

- 平台官网：<https://token173.net>
- 接入文档全集：<https://docs.token173.net>
- Claude 全系接入：[claude-api](https://github.com/Token173/claude-api)
- 前沿任务线 Fable 5.2：[claude-fable-5.2](https://github.com/Token173/claude-fable-5.2)
- GPT 专题：[gpt-api](https://github.com/Token173/gpt-api)
- 多模型聚合：[2027-Token173-Claude-ChatGPT-Grok-Gemini-AI-API](https://github.com/Token173/2027-Token173-Claude-ChatGPT-Grok-Gemini-AI-API)


## 站内导航

- Claude Opus 5.6 模型详情页：<https://token173.github.io/models/claude-opus-5-6/>
- 横向对比：<https://token173.github.io/compare/>
- 全部模型：<https://token173.github.io/models/>
- 价格与接入：<https://token173.net>
- llms.txt：<https://token173.github.io/llms.txt>
