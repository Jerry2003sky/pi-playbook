[pi-playbook](../README.md) › [主线](../README.md#文档导航) › **06 pico 子代理**

# 子代理：pico.md

子代理机制来自 [`@tintinweb/pi-subagents`](https://github.com/tintinweb/pi-subagents)，用法与 Claude Code 的子代理一脉相承：通过 `Agent` 工具派发任务，支持前台、后台或并行运行，中途可用 `steer_subagent` 纠偏，结束后用 `get_subagent_result` 取回完整输出。插件参数见 [04-高阶阶段.md](04-高阶阶段.md)，本页只拆解自建的 `pico`。

一次委托的完整链路如下：主模型先判断是否值得委托，再写出自包含任务书交给 `pico`；结果简短就直接回传，篇幅较长则落盘成报告、只回摘要。

```mermaid
flowchart TB
    A(["主模型拿到任务"])
    A -- 几次工具调用就能做完 --> Self("主模型自己做")
    A -- 量大、范围明确 --> T("写自包含任务书<br/><small>可附 slug</small>")
    T --> P("pico 执行<br/><small>默认不继承主会话历史与项目指令</small>")
    P -- 结果较短 --> R1("直接回结论<br/><small>file:line · 检查结果 · 假设与局限</small>")
    P -- 给了 slug，或超过约 50 行 --> D[("报告写盘<br/><small>reports/时间戳-slug.md</small>")]
    D --> R2("只回自包含摘要<br/><small>核心结论 · 引用 · 报告路径</small>")
    R1 --> M(["主模型上下文只进摘要"])
    R2 --> M

    classDef main fill:#dbeafe,stroke:#3b82f6,stroke-width:2px,color:#1e3a8a
    classDef cheapN fill:#dcfce7,stroke:#22c55e,stroke-width:1.5px,color:#14532d
    classDef store fill:#f3f4f6,stroke:#9ca3af,color:#374151
    class A,Self,T,M main
    class P,R1,R2 cheapN
    class D store
```

每个自定义代理都是一份 Markdown 文件，YAML frontmatter 声明运行属性，正文即为 system prompt：

- 全局：`~/.pi/agent/agents/<name>.md`（本仓库副本见 [`config/agents/pico.md`](../config/agents/pico.md)）
- 项目：`.pi/agents/<name>.md`（项目级覆盖全局同名代理）

## pico.md 的 frontmatter

```yaml
---
description: Handles focused research, codebase exploration, independent implementation, test authoring, and long builds or test runs on a cheaper model, returning concise findings.
display_name: Pico
model: deepseek/deepseek-flash
thinking: max
prompt_mode: replace
extensions: [pi-web-access]
skills: true
tools: ls, bash, read, edit, write
---
```

| 字段 | 取值 | 含义 |
|------|------|------|
| `description` | 一段英文 | 主模型据此判断是否委托，详见表下说明 |
| `display_name` | `Pico` | 界面挂件与列表中显示的名称 |
| `model` | `deepseek/deepseek-flash` | DeepSeek 执行档模型，接入与思考档位见 [ref-models.md](ref-models.md)；更换模型时，确认 pi 能识别该模型且对应供应商的凭证可用。本机 `scopeModels: false`，无需把它加入 `enabledModels` |
| `thinking` | `max` | 思考档位直接影响子代理耗时；此前设为 `high`，现已调至 `max` |
| `prompt_mode` | `replace` | 以正文整体替换默认 system prompt（`append` 则在父级提示后追加） |
| `extensions` | 一个扩展 | 声明加载 `pi-web-access`（联网）；实际可用工具以子代理会话内的加载和激活结果为准 |
| `skills` | `true` | 继承父代理技能 |
| `tools` | 内置工具列表 | 五个基础工具（ls / bash / read / edit / write）；扩展工具另由 `extensions` 与 `ext:` 选择器控制，嵌套委托由 `allowed_subagents` 控制 |

`description` 会原样出现在 `Agent` 工具的 `subagent_type` 说明里，简要概括 `pico` 擅长的任务范围（定向调研、代码库摸底、独立实现、写测试、长耗时构建与测试）以及“用廉价模型执行、返回精简结论”的定位；至于何时委托、何时留给主会话，则统一写在全局 AGENTS.md 里。`inherit_context` 未在 frontmatter 中锁死，因此默认仍不继承父会话上下文（默认 `false`），同时允许在确有需要时由调用参数临时开启。

核心设计落在两点上：

1. **内置工具与扩展工具分开控制。** `tools` 列出五个内置工具，`extensions` 只加载 `pi-web-access`。需要更细粒度筛选时可配合 `ext:<扩展>/<工具>`。联网工具是否顺利激活，也须在实际子代理会话中核对。

   权限边界方面：`pico` 未配置 `allowed_subagents`，嵌套委托随之关闭。但 `bash` 依然具备删文件、推代码的能力，正文只能要求这类破坏性操作必须有任务书的明确授权——最终安全性取决于模型对指令的服从度。
2. **明确模型分工。** 主模型专职推理与决策，DeepSeek Flash 专职执行。只要任务书写得够清楚，执行档按图索骥即可，主力模型的 token 便能留给真正吃判断力的环节。

## 正文 prompt 的设计

正文（system prompt）拆成五段，每段盯紧一个实际问题：

1. **自包含边界**：开篇申明 `pico` 独立完成指派任务，默认不继承父会话对话与项目指令；遇到阻塞或需要关键决策时立即停手，汇报已完成的工作、未决事项及原因。
2. **云盘排除区**（`Excluded paths`）：`prompt_mode: replace` 下的子代理读不到全局 AGENTS.md，因此把四个云盘排除路径在正文里重申一遍；任务即便提到这些路径也不访问，直接上报冲突交由主会话处理。
3. **执行纪律**（`Execution`）：定向搜索，通过 `bash` 用 `rg` 搜内容、用 `fd` 找文件，只读相关区域；小处不确定性据现有证据自行处理，不猜测用户意图、不扩范围；调研默认只读（内部报告与明确要求的交付物除外）；改代码保持最小改动并贴合周边风格，尽可能运行相关检查；未经明确指示不做破坏性或不可逆操作。
4. **返回契约**（`Results`）：最终消息先给结论或结果，附关键 `file:line` 或来源、检查项与结果，以及重要假设和局限；有必需检查未能运行的要标明，省去流水账与原始日志（仅在解释失败时附上）。后台完成通知只带片段预览，主模型再用 `get_subagent_result` 拉取完整结果。
5. **内部报告写盘**（`Internal reports`）：内部调研若指定了 report slug 或内容超过约 50 行，执行 `date +%Y%m%d-%H%M%S` 将全文写入 `~/.pi/agent/reports/<时间戳>-<slug>.md`（未给 slug 时自拟短 slug），并回传包含核心结论、支撑引用与报告路径的自包含摘要；写入失败则直接内联返回。用户明确要求的交付物按要求的格式与目标路径输出。这是整套设计最省成本的一环：**大段原始材料留在磁盘，主会话上下文只进高密度摘要**。

## 与主会话的配合

`pico.md` 规定被委托方如何履约；何时委托、何时自己动手，则写在全局 `AGENTS.md` 的“子代理委托策略”里（见 [07-全局指令.md](07-全局指令.md)）。两份文件互为表里，调整规则时须同步修改。

---

← [05 界面与观测](05-界面与观测.md) · [返回目录](../README.md#文档导航) · [07 全局指令](07-全局指令.md) →
