# ChatGPT Plus / Pro 中文教程：订阅、微信付款、订单查询与 Codex

> 导航更新：2026 年 12 月 23 日。独立中文教程，不代表 OpenAI。地区、套餐与付款方式以各渠道的当前说明为准。

第一次开通，先核对地区、账号和付款渠道；已经扣款，先查原订单，不要重复购买。下面按你现在遇到的问题找教程。

## 订阅与充值教程

| 你想做什么 | 从这里开始 |
| --- | --- |
| 第一次开通，没有海外信用卡 | [购买前核对地区、付款渠道与账号](articles/chatgpt-subscription-without-overseas-card.md) |
| 想在手机上查看下单与查询流程 | [手机端操作与订单查询](https://github.com/ChatGpt-axf/chatgpt-mobile-recharge-guide) |
| 想了解微信付款 | [第三方微信付款流程与常见问题](https://github.com/ChatGpt-axf/ChatGPT-WeChat-Recharge-Guide) |
| 已付款，要查订单、收据或发票 | [按网页、苹果、安卓和第三方渠道查询](articles/chatgpt-payment-receipt-guide.md) |
| Plus / Pro 自动扣款失败 | [续费失败排查](troubleshooting/chatgpt-renewal-payment-failed.md) |
| 已付款，但账号还是 Free | [订阅状态排查](troubleshooting/subscription-status-check.md) |
| 拿不准选 Plus 还是 Pro | [Plus 与 Pro 怎么选](articles/chatgpt-plus-vs-pro.md) |
| 免费试用结账显示原价 | [Plus 优惠资格、结账和续费核对](articles/chatgpt-plus-trial-checkout-price.md) |
| 发现两笔会员扣款 | [重复扣款怎么查](articles/chatgpt-duplicate-charge-check.md) |

## 项目简介

这里也整理 Codex 入门、项目配置及开发实战。直接从下方对应主题开始。

## 📚 主要内容

* ChatGPT 订阅前准备、付款与订单排查
* Codex CLI、AGENTS.md、额度与开发工作流

---

## 🔥 推荐阅读

- [Codex 入门与使用场景](articles/what-is-codex.md)
- [Codex CLI 上手](articles/codex-cli-guide.md)
- [AGENTS.md 项目配置](articles/agents-md-guide.md)
- [Codex 额度说明](articles/codex-usage-limit-guide.md)
- [Codex 周额度与重置规则](articles/codex-weekly-limit-reset.md)
- [Pro 降档后周额度显示 0%](articles/chatgpt-pro-downgrade-weekly-usage-zero.md)
- [关闭自动补购后点数仍减少](articles/codex-auto-reload-credits-history.md)
- [Codex 修复 Bug](articles/codex-bug-fixing-guide.md)
- [Codex 代码审查](articles/codex-code-review-guide.md)

## Plus、Pro 和 Codex 有什么区别

ChatGPT Plus、Pro 和 Codex 并不是完全相同的产品概念。

| 类型 | 适合人群 | 常见用途 |
|---|---|---|
| Plus | 日常用户 | 写作、翻译、图片、文件分析、轻度编程 |
| Pro | 高频用户 | 长时间使用、复杂任务、深度研究、高频 Codex |
| Codex | 开发者 | 阅读项目、修改代码、运行测试、排查错误 |

轻度使用一般先从 Plus 开始，高频开发、长期处理复杂任务时，再考虑 Pro。

<a id="订阅前准备"></a>

## 订阅前需要准备什么

开始前建议确认：

1. ChatGPT 账号可以正常登录；
2. 当前邮箱是自己长期使用的邮箱；
3. 已经了解 Plus 和 Pro 的区别；
4. 确认订阅的是 ChatGPT 会员，而不是 API 余额；
5. 提交前核对账号和套餐。

<a id="订阅方式"></a>

## 国内用户有哪些订阅方式

先查看 [OpenAI 支持地区](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries)。符合官方适用条件时，可在 ChatGPT 网页查看账号实际提供的付款方式；通过 iOS 或 Android 应用内购买的订阅，在对应商店管理。

### 方式一：官方支付页面

登录自己的 ChatGPT 账号，查看升级页面列出的支付选项。遇到卡片被拒，先参考 [官方付款排查](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined)，不要连续重试。

### 方式二：苹果应用内订阅

如官方 App 显示可购买，先核对 ChatGPT 登录账号和付款用的 Apple 账号。续费、取消和收据在苹果渠道管理。

### 方式三：国内自助订阅服务

[查看第三方服务说明](https://cwxaichong.com/)。这是第三方商家，不是 OpenAI 的结算页面；第三方付款不会改变官方地区限制。购买前核对收款方和售后规则，不提供账号密码、验证码、Cookie 或会话令牌。已购买的订单仍应从[原付款渠道查询](articles/chatgpt-payment-receipt-guide.md)。

<a id="套餐选择"></a>

## 如何选择适合自己的套餐

### 适合 Plus 的情况

- 日常问答和资料整理；
- 写文章、做图片、分析文件；
- 偶尔使用 Codex；
- 使用频率不算特别高。

### 适合 Pro 的情况

- 每天高频使用 ChatGPT；
- 经常进行深度研究；
- 长时间使用 Codex；
- 处理完整项目或多文件任务；
- Plus 使用额度经常不足。

<a id="状态确认"></a>

## 订阅后如何确认状态

完成订阅后，可以：

1. 退出账号后重新登录；
2. 打开 ChatGPT 设置；
3. 查看当前套餐状态；
4. 确认订阅账号是否正确；
5. 保存订单或付款记录。

<a id="常见问题"></a>

## 常见问题

### ChatGPT 会员和 API 是一回事吗？

不是。ChatGPT Plus 或 Pro 主要用于 ChatGPT 产品，API 通常需要单独计费。

### Plus 是否包含 Codex？

具体可用功能和额度需要以当前账号页面显示为准。不同套餐的使用额度和权限可能不同。

### 订阅后为什么没有马上显示？

可以尝试退出重新登录、更换浏览器或使用无痕模式，并确认登录邮箱是否与订阅账号一致。

<a id="问题排查"></a>

## 问题排查

遇到状态异常时，建议依次检查：

- 登录账号是否正确；
- 套餐是否选择正确；
- 页面是否需要刷新；
- 是否存在多个 ChatGPT 账号；
- 订单状态是否已经完成；
- 是否保存了订单号和相关凭证。

<a id="相关教程"></a>

## 相关教程

- [ChatGPT Plus 和 Pro 怎么选](./articles/chatgpt-plus-vs-pro.md)
- [没有海外信用卡如何订阅 ChatGPT](./articles/chatgpt-subscription-without-overseas-card.md)
- [Codex 额度不足怎么办](./articles/codex-usage-limit-guide.md)
- [ChatGPT 订阅状态异常排查](./troubleshooting/subscription-status-check.md)
- [常见问题汇总](./faq/common-questions.md)

## 更新记录

- 2026-12：按使用场景重整教程入口，加入手机、微信与订单查询指南。
- 2026-07：建立项目并发布第一版指南。

## 说明

本项目主要用于整理 ChatGPT 使用与订阅相关资料，不代表 OpenAI 官方。产品功能、套餐和页面可能发生变化，请以实际显示为准。
