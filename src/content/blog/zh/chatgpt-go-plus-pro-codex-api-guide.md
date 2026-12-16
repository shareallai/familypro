---
locale: zh
translationKey: chatgpt-go-plus-pro-codex-api-guide
title: ChatGPT Go、Plus、Pro 怎么选：Codex 与 API 计费
headline: ChatGPT Go、Plus、Pro 分别适合谁？同步厘清 Codex、Pro 赠送额度与 API 计费
description: "截至 2026-12-16，对比 ChatGPT Go、Plus、Pro 三档与 Ultrafast，详解 GPT-6.3 Astra、6.2 Sol、Codex 及 Pro API Credits。"
summary: "按日常聊天、Work/Codex 代理与 API 开发三种入口对比 Go、Plus 和 Pro 三档，讲清最新 GPT-6 系列模型权限、Pro 月度 API Credits 领取条件与独立账单边界。"
category: AI 订阅对比
pubDate: 2026-03-31
updatedDate: 2026-12-16
author: Mark
service: General
tags:
  - ChatGPT Go
  - ChatGPT Plus
  - ChatGPT Pro
  - Codex
  - OpenAI API
  - GPT-6.3 Astra
  - AI 订阅
relatedTranslationKeys:
  - gpt-6-3-astra-gpt-6-2-sol-guide
  - google-ai-plan-guide
  - grok-plan-guide
  - codex-claude-cursor-instructions-guide
topOffer:
  title: familypro ChatGPT 方案低至 5.5 USD
  subtitle: 价格更省 · 开通更快 · 售后支持
  buttonText: 立即前往 familypro
  buttonLink: https://familypro.io/en/products/chatgpt?invite=7Dfd94eb
draft: false
---

日常聊天、让代理处理代码和文档、把模型接入自己的产品，对应的是三套不同的权益与计费口径。选 ChatGPT Go、Plus 还是 Pro，先看你主要在哪个入口干活，再比模型、周额度和价格。

本文套餐、模型与 API 价格核对日期为 **2026-12-16**。美元价格**仅供参考**，实际费用以下单页、地区税费和账单为准；具体模型和加速模式仍可能受客户端版本、逐步开放和工作区设置影响。

## 1. Go、Plus、Pro 怎么选，Pro 三档差在哪？

[官方 Work/Codex 定价页](https://learn.chatgpt.com/docs/pricing)列出的个人套餐如下。右列是按场景划分的起步建议，不代表固定任务次数承诺。

| 套餐 | 美元月费参考 | 核心定位与选择建议 |
| --- | --- | --- |
| Free | $0 | 轻量体验基础对话与入门功能，先看免费额度是否够用 |
| Go | $8 | 预算有限，日常对话量高于 Free，并搭配轻量 Codex 任务 |
| Plus | $20 | 主力个人生产力档位，稳定使用 Work、Codex 与最新 GPT-6 旗舰模型 |
| Pro 100 | $100 | 重度代理与开发用户，提供周共享高额度（无 Work/Codex 5 小时上限），不含 Ultrafast |
| Pro 200 | $200 | 更高周额度，并为 GPT-6.2 Sol（Work 与 Codex）解锁 Ultrafast 加速 |
| Pro 500 | $500 | 最高周额度，并为多款高阶模型解锁 Ultrafast 加速 |

Pro 三个档位已经不能笼统看作“只差倍数”。**Pro 100 不含 Ultrafast**，即使额外购买 ChatGPT credits 也无法解锁；**Pro 200** 解锁 GPT-6.2 Sol（Work/Codex）的 Ultrafast；**Pro 500** 覆盖更多模型的 Ultrafast（如 GPT-6.2 Sol、GPT-6.2 Astra、GPT-6 Astra 与 GPT-6.1 Sol；新旗舰 GPT-6.3 Astra 目前则以 Fast 模式为主）。另外，Ultrafast 会以更高倍率（按模型不同可达标准消耗的 3 倍至 8 倍）扣除周额度，追求速度时会更快触及上限。

如果你的主要需求是普通网页聊天，请以账号内 Chat 模型选择器为准；下面讨论的 Work/Codex 模型权限不能直接等同于普通 Chat 的全部清单。

## 2. 当前主力模型：GPT-6.3 Astra、6.2 Sol、6.1 Terra 与 Luna

2026 年 11–12 月更新后，[当前模型文档](https://learn.chatgpt.com/docs/models)的主力梯队已演进为四档，不再以早期的 GPT-6.1 Sol 或初版 GPT-6 Astra 为主推示例：

| 模型 | 适用任务 | 选型起步建议 |
| --- | --- | --- |
| GPT-6.3 Astra | 高难度推理、大型重构、科研分析、原生音视频理解与长时自主任务 | 复杂度高或需 Persistent Mode 连续排错时优先选用 |
| GPT-6.2 Sol | 日常编码、常规 Bug 修复、文档协作与标准多步 Agent | Plus/Pro 用户的默认主力，先用它再决定是否升级 Astra |
| GPT-6.1 Terra | 界面/看板截图理解、图纸识别与表单类 Computer Use | 视觉与界面操作为主、希望控制 API 成本时选用 |
| GPT-6 Luna | 摘要、信息抽取、分类、结构化转换与明确范围的小改动 | 轻量高频或预算敏感任务优先试用 |

在 ChatGPT 订阅中，Free 与 Go 仍以 **GPT-6 Luna** 为核心；Plus、Pro、Business 和 Enterprise 可在 Work 与 Codex 中使用 **GPT-6.3 Astra** 与 **GPT-6.2 Sol**，且 OpenAI 为 Plus/Pro/Business 提供了约为 GPT-6.2 Astra **3 倍**的 GPT-6.3 Astra 可用额度。想深入了解这四款模型的实测差异与分层路由策略，可进一步看 [GPT-6.3 Astra 与 6.2 Sol 选型指南](/zh/blog/gpt-6-3-astra-gpt-6-2-sol-guide/)。

## 3. Codex 权限与周额度怎么看？

Codex 是可以读取、修改并运行代码的代理，目前已覆盖 Free、Go、Plus 与 Pro，但入口和模型范围不同：Free/Go 主要在受控入口中使用 GPT-6 Luna，Plus 及以上则支持 Web、桌面端、CLI 与 IDE 扩展等完整开发入口，并可使用 GPT-6.2 Sol 和 GPT-6.3 Astra。

Work 与 Codex 共享账号用量。模型档位、上下文长度、reasoning effort（`low` 到 `max`）、工具调用次数，以及 GPT-6.3 Astra 的 **Persistent Mode**（可连续运行长达 24 小时）都会直接放大消耗，单条消息并不等于固定成本。

判断要不要升级套餐，最直接的依据是账号内的 Usage 页面：查看剩余周额度与重置时间。Plus/Pro 触及额度上限后，可购买 ChatGPT credits 延续使用，但这些 credits 仅用于 ChatGPT/Work/Codex 订阅侧，与 API 平台充值余额彼此独立。

## 4. API 独立计费、Pro 月度赠送 Credits 与最新价格

用 API key 把模型接入产品、脚本或后端服务，仍然走 OpenAI API 平台独立计费。Codex 用 ChatGPT 账号登录时消耗订阅额度；改用 API key 鉴权时则走 API 账单。

与早期规则不同的是，OpenAI 目前为符合条件的 **ChatGPT Pro 与 Business 订阅用户**提供了**月度 API Credits 申领权益**：

- **Pro 赠送额度与套餐月费等额**：Pro 100 每月 `$100`、Pro 200 每月 `$200`、Pro 500 每月 `$500`（Business 按付费席位聚合，每工作区每月上限 `$500`）；**Plus 和 Go 不包含此项赠送**。
- **需要手动领取并满足门槛**：付费订阅需满 **7 天**，且 ChatGPT 订阅与目标 API 组织必须归属同一账号邮箱，在 ChatGPT 账单设置页手动关联领取；首次发放按当期剩余天数折算。
- **使用范围与过期规则**：未用完的赠送 credits 在每个账单周期结束时清零、不结转。可用于 Responses、Agents、Realtime、Images 等常规 API 调用，但**不能用于 API key 模式的 Codex**，也不能用来增加 ChatGPT 个人订阅额度。

下表为 **2026-12-16 核对的 Standard 短上下文（输入不超过 272K tokens）API 价格**，单位为美元／百万 tokens，仅供参考：

| API 模型 ID | 标准输入 | 缓存输入 | 30 分钟缓存写入 | 标准输出 |
| --- | ---: | ---: | ---: | ---: |
| `gpt-6.3-astra` | $8.00 | $0.40 | $10.00 | $40.00 |
| `gpt-6.2-sol` | $2.00 | $0.10 | $2.50 | $10.00 |
| `gpt-6.1-terra` | $1.00 | $0.05 | $1.25 | $5.00 |
| `gpt-6-luna` | $0.10 | $0.01 | $0.125 | $0.50 |

按表中价格估算，100 万未缓存输入 + 20 万输出在 `gpt-6.2-sol` 上是 **$4**，在 `gpt-6.3-astra` 上是 **$16**（不含缓存写入与工具费用）。输入超过 272K tokens 时，整笔请求会切到长上下文倍率（输入与缓存 2 倍、输出 1.5 倍）；此外 Fast 为 2 倍、Batch 为 50%，Responses API 的 2 小时/8 小时后台完成窗口可享 30%/40% 折扣。正式做预算请以[当前 API 定价页](https://developers.openai.com/api/docs/pricing)为准。

## 5. 第三方应用能用 Plus/Pro 的额度吗？

可以，但前提是应用支持且账号满足资格。[Sign in with ChatGPT](https://learn.chatgpt.com/docs/sign-in-with-chatgpt) 允许符合条件的 Plus/Pro 用户授权第三方应用消耗自己的 Work/Codex 套餐额度。**登录身份与授权消耗额度是两项分开的权限**，看到 ChatGPT 登录按钮并不意味着调用费用由订阅承担。

这种授权不会凭空多出一份额度，也不等于给你通用 API key，第三方应用本身仍可能收取软件服务费。如果你在开发自己的工具，先确认官方是否支持该接入方式；绝大多数常规集成仍需走独立 API key 计费。

## 6. 按实际工作流做最终选择

日常轻量问答先试 Free 或 Go；需要高频用 Work、Codex 并调用 GPT-6.2 Sol 与 GPT-6.3 Astra，**Plus（$20/月）** 仍是个人性价比最高的起点。只有当你持续撞上周额度上限、需要 Pro 200/500 的 Ultrafast 加速，或本身就有稳定月度 API 开发消耗能吃满等额赠送 credits 时，再对比 Pro 三档才真正划算。

购买第三方拼车或代充方案时，同样要核对清楚具体套餐档位、是否独享账号、Codex 入口是否可用以及是否支持 API Credits 关联；单看价格便宜，并不能说明它具备官方 Pro 的全部权益。

## 官方参考

- [ChatGPT Work and Codex pricing](https://learn.chatgpt.com/docs/pricing)
- [Models and availability in Work and Codex](https://learn.chatgpt.com/docs/models)
- [GPT-6.3 Astra API model](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
- [GPT-6.2 Sol API model](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
- [GPT-6.1 Terra API model](https://developers.openai.com/api/docs/models/gpt-6.1-terra)
- [GPT-6 Luna API model](https://developers.openai.com/api/docs/models/gpt-6-luna)
- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)
- [Sign in with ChatGPT](https://learn.chatgpt.com/docs/sign-in-with-chatgpt)
