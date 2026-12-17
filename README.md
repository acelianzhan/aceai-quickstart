# AceAI Quickstart · Codex CLI / Claude Code / Cursor / Cline 接入指南

面向重度 AI 编程开发者的配置模板、选组省钱思路与常见报错排查手册。

- **控制台**：[https://www.aceai.space](https://www.aceai.space)
- **公开模型广场（免登录实时查价）**：[https://www.aceai.space/model-plaza](https://www.aceai.space/model-plaza)
- **API Base URL**：`https://www.aceai.space`

> 💡 **最快上手方式**：登录控制台后，可直接打开左侧 **「接入中心（Connect Hub）」**，选定客户端与 API Key 即可一键生成配置或通过 **CC-Switch** 一键导入，无需手敲文件。

---

## 一、选组速查（按任务选对池子，省钱 60%+）

创建 API Key 时，请在控制台绑定对应分组：

| 使用场景 | 推荐分组 | 当前倍率 | 代表模型 |
| :--- | :--- | :---: | :--- |
| **日常写码 / 改 Bug / 单测（主力推荐）** | `GPT · 6.3a特价` | `0.08×` | `gpt-6.3-astra`（高 Prompt Cache 命中） |
| **长会话 / 重度架构重构** | `GPT · Pro` | `0.15×` | `gpt-6-astra` / `gpt-6.1-sol` / `gpt-6.2-astra` / `gpt-6.3-astra` |
| **高并发 / 极速响应** | `GPT · Pro500高速` | `0.20×` | GPT-5.6 / GPT-6 全系高速池 |
| **批量读日志 / 翻译 / 脚本生成** | `自建 · 国模` | `0.085×` | `deepseek-v4-pro-0813` / `deepseek-v4.1-flash-1214` / `glm-5.1` |
| **满血原生 Claude（严格客户端校验）** | `Claude · 无限制` | `0.90×` | `claude-opus-5-5` / `claude-sonnet-5-5` |
| **多模态 / 超长上下文** | `Gemini` / `Grok · Heavy` | `0.35×` / `0.18×` | `gemini-4-neon` / `grok-4.7` |

---

## 二、60 秒客户端配置模板

### 1. Codex CLI（Responses API 原生透传）

编辑 `~/.codex/config.toml`：

```toml
model_provider = "aceai"
model = "gpt-6.3-astra"

[model_providers.aceai]
name = "AceAI"
base_url = "https://www.aceai.space/v1"
wire_api = "responses"
env_key = "ACEAI_API_KEY"
```

在终端配置 Key 并启动：

```bash
export ACEAI_API_KEY="sk-你的密钥"
codex
```

---

### 2. Claude Code（Anthropic `/v1/messages` 原生透传）

在控制台新建绑定 **`Claude · 无限制`**（或轻量体验选 `Claude · Kiro低配`）的 API Key，终端执行：

```bash
export ANTHROPIC_BASE_URL="https://www.aceai.space"
export ANTHROPIC_AUTH_TOKEN="sk-你的密钥"
claude
```

> ⚠️ 注意：`ANTHROPIC_BASE_URL` 末尾 **不要** 加 `/v1`。

---

### 3. Cursor / Cline / Roo Code / Cherry Studio

- **API Provider**：选择 `OpenAI Compatible`
- **Base URL**：`https://www.aceai.space/v1`
- **API Key**：填入控制台创建的 `sk-...`
- **推荐模型**：
  - 高性价比写码：`gpt-6.3-astra`（绑 `GPT · 6.3a特价`）
  - 复杂重构：`gpt-6.2-astra` / `gpt-6.3-astra`（绑 `GPT · Pro` 或 `GPT · Pro500高速`）
  - 极低成本辅助：`deepseek-v4.1-flash-1214` / `deepseek-v4-pro-0813`（绑 `自建 · 国模`）

---

## 三、重度写码省钱实战技巧（Prompt Cache + 多人小队）

1. **吃满 Prompt Cache 缓存命中**：
   - 在控制台「用量明细」中可直接查看每笔请求的 **缓存命中率**；
   - 使用 Codex CLI / Claude Code 时，尽量保持同仓库长会话并在 5 分钟内连续追问，不要频繁改写系统提示词，缓存命中率通常可达 **80%–95%**，单日重度写码成本可大幅压低。
2. **3–10 人开发小队用「团队工作台」（0 席位费）**：
   - 无需多人共用一把 Key 导致月底对不清账：在控制台左侧打开 **「团队协作」** 即可免费创建团队，负责人按分组审批成员 Key 与预算上限，月底按成员 / 密钥 / 分组 / 模型一键导出 CSV 对账。
3. **好友首充双人抽奖**：
   - 在控制台左侧「抽奖」生成专属邀请链接，新好友累计实充满 ¥50，**邀请人与好友各得 1 次抽奖**（100% 中奖，保底 ¥1，最高赢 **¥50 免单算力**；本期限量 200 抽，先抽先得）。

---

## 四、常见问题 30 秒排查

| 报错现象 | 常见原因 | 解决方法 |
| :--- | :--- | :--- |
| `403` / 模型不可用 | API Key 绑定的分组不包含当前模型 | 到控制台「API 密钥」确认分组（如 `claude-*` 需绑 Claude 组，`gpt-6.3-astra` 需绑 `6.3a特价` 或 `GPT · Pro`） |
| Claude Code 报 `404` | `ANTHROPIC_BASE_URL` 末尾多写了 `/v1` | 改为 `https://www.aceai.space`（不带 `/v1`） |
| 长上下文偶发中断 | 跨号切换时携带旧加密推理字段 | 已在网关侧开启 400/409 加密历史自动容错，直接重试即可 |
| 如何核对扣费明细 | 想确认单次 Token 与缓存折扣 | 打开控制台「用量明细」查看逐笔输入、输出、缓存命中率与实扣金额 |
