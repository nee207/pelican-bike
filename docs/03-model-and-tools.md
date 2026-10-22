# 模型、工具与运行环境

本项目完全由 **DeepSeek Harness（DSH）** 驱动完成。
本文件记录会话期间模型、推理深度、权限与工具的状态变化，数据同样来自 DSH 会话日志。

---

## 1. 运行环境

| 项目 | 值 |
| --- | --- |
| Harness | DeepSeek Harness（`@deepseek-ai/dsh`）**0.2.1-rc.2** |
| Agent 预设 | `standard` |
| 会话 ID | `session-913806a4-749e-424c-8ae3-dda36834ae27` |
| 会话创建 | 2026-10-22 17:17:01（UTC+8） |
| 会话格式 | v4（`session.v4.jsonl.zstd`，多帧 zstd） |
| 工作目录 | `/root/dsh` |
| 操作系统 | Ubuntu 24.04.5 LTS |
| 运行时 | Node.js v22.23.1 |
| 上下文窗口 | 262,144（第 1–2 轮）→ 1,048,576（第 3–4 轮） |
| 单次最大输出 | 256,000 tokens（第 3–4 轮） |
| 工具定义 | 36 个（31,570 字符 ≈ 7.9K tokens） |
| 系统提示词 | ≈ 6.1K 字符 ≈ 1.5K tokens |

浏览器侧验证使用 Playwright + Chromium（无头），截图与录屏在容器内完成。

---

## 2. 模型路由时间线

DSH 的模型由用户在客户端选择，Agent 本身不切换模型。会话日志中的 `model/selection` 事件完整记录了切换过程：

| 时间 | Provider / 模型 | 推理深度 | 说明 |
| --- | --- | --- | --- |
| 17:17:20 | `deepseek-account / deepseek-flash` | `high` | 会话初始化 |
| 17:17:28 | `deepseek-account / deepseek-flash` | `max` | 同一分钟内再次选择 |
| **17:17:37** | **`nifer-kvmem / qwen38gsq96`** | —（该模型无此参数） | 第 1 轮实际使用的模型 |
| 17:33:34 | `deepseek-account / deepseek-flash` | `high` | 第 2 轮结束后切换 |
| 17:33:37 | `deepseek-account / deepseek-flash` | `max` | 第 3 轮实际档位 |
| **17:58:35** | **`deepseek-account / deepseek-flash`** | **`high`** | 第 4 轮实际档位 |

对应到每一轮的 `request/header`：

| 轮次 | 请求头时间 | 模型 | reasoningEffort | maxTokens |
|:---:|---|---|---|---:|
| 1 | 17:17:45 | `nifer-kvmem / qwen38gsq96` | — | — |
| 2 | （沿用第 1 轮请求头，无新 header） | `nifer-kvmem / qwen38gsq96` | — | — |
| 3 | 17:34:36 | `deepseek-account / deepseek-flash` | `max` | 256,000 |
| 4 | 17:59:24 | `deepseek-account / deepseek-flash` | `high` | 256,000 |

> `reasoningEffort` 只出现在 `deepseek-account` 的请求头中；`qwen38gsq96` 的请求头没有该字段，因此第 1–2 轮标记为「—」。

### 模型切换带来的实际差异

| 指标 | qwen38gsq96（第 1–2 轮） | deepseek-flash（第 3–4 轮） |
| --- | ---: | ---: |
| 首 token 平均 | 5.5 – 6.5 s | 0.9 – 1.1 s |
| 输出速度 | 40 – 45 tok/s | 166 – 196 tok/s |
| 上下文窗口 | 262,144 | 1,048,576 |
| 第 3 轮 127 步耗时 | — | 模型时间 13 分 54 秒 |

---

## 3. 权限与沙箱变更

| 时间 | 事件 | 值 |
| --- | --- | --- |
| 17:17:01 | `permission/preset` | `workspace-write` |
| 17:17:01 | `sandbox/mode` | `workspace-write` |
| 17:17:01 | `approval/policy` | `ask` |
| **17:41:25** | **`permission/preset`** | **`auto`** |
| **17:41:25** | **`sandbox/mode`** | **`danger-full-access`** |

变更发生在第 3 轮：当时需要安装 Playwright / Chromium 及其系统依赖，`workspace-write` 下 `apt` 无法写入 `/var/lib/dpkg`。切换到 `auto / danger-full-access` 后，才完成了浏览器环境、CJK 字体、`zstd` 与 `ffmpeg` 的安装。

会话期间共触发 **3 次审批**（`approval/asked` → `approval/decided`），均用于跨沙箱边界的操作。

---

## 4. 工具

### 4.1 工具清单（36 个）

`ask_user_question`、`bash`、`create_goal`、`edit`、`exit_plan_mode`、`get_goal`、`glob`、`grep`、`interrupt_agent`、`job_kill`、`job_list`、`job_output`、`list_agents`、`present`、`read`、`read_image`、`schedule_create`、`schedule_delete`、`schedule_list`、`schedule_update`、`send_message`、`session_event_read`、`session_event_search`、`session_event_trace`、`session_search`、`session_trace`、`skill`、`subagent`、`subagent_fork`、`todo_write`、`update_goal`、`web_fetch`、`web_search`、`workflow`、`working_directory`、`write`

### 4.2 实际使用

| 工具 | 次数 | 典型用途 |
| --- | ---: | --- |
| `bash` | 96 | 语法检查、DOM shim 测试、Playwright 截图、安装依赖、转码 GIF、统计会话日志 |
| `read_image` | 30 | 查看渲染结果，逐轮校正视觉问题 |
| `read` | 15 | 读取附件 HTML 与会话日志 |
| `edit` | 15 | 定点修改动画 |
| `write` | 5 | 创建动画与文档 |
| `present` | 3 | 向用户交付文件 |
| `job_output` | 1 | 收取后台安装任务 |
| **合计** | **165** | |

各轮工具调用：第 1 轮 2 次、第 2 轮 3 次、第 3 轮 126 次、第 4 轮 34 次（快照）。

### 4.3 没有用到的工具

`subagent` / `workflow` / `web_search` / `schedule_*` / `goal` 系列等在本项目中未使用——任务规模不需要多 Agent 编排，也没有外部资料检索需求。

---

## 5. 会话事件统计（快照）

| 事件 | 数量 |
| --- | ---: |
| `turn/start` / `turn/end` | 4 / 3 |
| `step/start` / `step/end` | 168 / 167 |
| `assistant/message` | 168 |
| `tool/call` / `tool/result` | 165 / 164 |
| `model/selection` | 6 |
| `sandbox/mode` | 2 |
| `approval/asked` / `approval/decided` | 3 / 3 |
| `session-log-deepseek/delivery-accepted` | 163 |
| 日志总事件数 | 1,258 |

> `tool/call` 比 `tool/result` 多 1，是快照瞬间仍在执行的一次调用。

---

## 6. 说明

- **模型与推理深度由 DSH 客户端决定**，Agent 只能读取当前生效的配置，不能自行切换。
- 会话内的 Token 计数不会实时暴露给 Agent；本仓库的统计是在会话结束后解析日志、按事件重算得到的（方法见 [02-session-stats.md](02-session-stats.md)）。
- 会话日志包含完整对话与工具输出，属于本地数据，**不包含在本仓库中**；仓库只保留聚合后的统计。
- 日志为多帧 zstd 追加结构，普通单帧解码器只能读到第一帧（头部 189 字节），需使用 `zstd -d` 或支持多帧的流式解码。
