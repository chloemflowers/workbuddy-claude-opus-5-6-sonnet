---
layout: default
title: "WorkBuddy 接入 Claude Opus 5.6 和 Sonnet 5.6 保姆级教程！下载安装+分组选型+模型切换全流程，新手也能轻松上手，建议先收藏！"
description: "Anthropic 在 2026 年 12 月 21 日发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，TryAllAPI 也已经同步上架，模型 ID 分别是 和 。"
---

# WorkBuddy 接入 Claude Opus 5.6 和 Sonnet 5.6 保姆级教程！下载安装+分组选型+模型切换全流程，新手也能轻松上手，建议先收藏！

Anthropic 在 2026 年 12 月 21 日发布了 **Claude Opus 5.6** 和 **Claude Sonnet 5.6**，TryAllAPI 也已经同步上架，模型 ID 分别是 `claude-opus-5-6` 和 `claude-sonnet-5-6`。

为什么建议在 WorkBuddy 里把这两个模型一起配好？因为它们分工很清楚：

- **Claude Opus 5.6**：官方称它是「迄今最智能的 Opus 模型」，适合长时间运行的智能体编码、大规模重构、复杂系统工程，以及需要读懂图表、架构图的视觉类任务。遇到难题、需要模型长时间独立干活时，交给它。
- **Claude Sonnet 5.6**：适合范围明确的编码、修 Bug、针对性生成代码、数据分析、内容创作和高频任务，日常开发与办公兼顾速度和效果。官方已把它设为 claude.ai 免费版的默认模型。

两个模型的上下文窗口都是 **1M tokens**，最大输出 **128K tokens**，都支持图片输入，而且**自适应思考始终开启**。把它们分别添加成 WorkBuddy 里的两个自定义模型，日常用 Sonnet 5.6，遇到复杂任务一键切到 Opus 5.6，就不用每次重新配置。

这篇教程按顺序讲完整个流程：下载安装 WorkBuddy → 注册 TryAllAPI 并选对令牌分组 → 在 WorkBuddy 里添加两个模型 → 在对话里按场景切换。全程不需要写代码，也不需要改配置文件。

> 👉 **TryAllAPI 注册入口（邀请链接）**：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

---

## 开始前：先确认 TryAllAPI 上的两个 Claude 5.6 模型

2026 年 12 月 22 日，我查询了 TryAllAPI 的模型广场公开数据，两个模型的情况如下：

| 项目 | `claude-opus-5-6` | `claude-sonnet-5-6` |
| --- | --- | --- |
| 能力标签 | 对话、工具、识图、联网 | 对话、识图、工具、联网 |
| 支持的接口格式 | Anthropic Messages（`/v1/messages`）、OpenAI Chat Completions（`/v1/chat/completions`） | 同左 |
| 开放分组 | Claude-Code-1、Claude-Code-2 | Claude-Code-1、Claude-Code-2 |
| `-thinking` 变体 | 没有 | 没有 |
| 状态 | 可用 | 可用 |

说明两点：

1. 两个模型都支持 OpenAI 兼容的 Chat Completions 接口，而 WorkBuddy 自定义模型默认走的就是这个接口，所以可以直接接入。
2. TryAllAPI 上没有单独的 `claude-opus-5-6-thinking` 或 `claude-sonnet-5-6-thinking`，因为两个模型的自适应思考本来就始终开启，模型名不要自己加 `-thinking` 后缀。

---

## 第一步：下载并安装 WorkBuddy

![WorkBuddy 官网下载入口：鼠标移到「下载」，选择 Mac 或 Windows x64 安装包](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/ce8c93b0-017f-486a-9f84-5693fda7f038.png)

> 图注：WorkBuddy 官网 www.workbuddy.cn 实拍，右上角「下载」菜单已展开。

1. 打开 WorkBuddy 官网 [https://www.workbuddy.cn/](https://www.workbuddy.cn/)，把鼠标移到右上角的 **「下载」**，或者直接点击页面中间的 **「立即下载 WorkBuddy」**。
2. 按自己的电脑选择安装包：
   - **Windows**：选择「Windows x64 (兼容 ARM64)」。官方要求 Windows 10 及以上，不支持 Windows 7/8/8.1。
   - **Mac**：选择「Mac」。官方要求 macOS 12 (Monterey) 及以上；M 系列芯片选 Mac ARM64 版本，Intel 芯片选 Mac X64 版本。
3. 安装：
   - **Windows**：双击安装包，勾选「我同意此协议」，按提示点击下一步，建议勾选「创建桌面快捷方式」，最后点击「安装」。
   - **Mac**：双击 .dmg 文件，把 WorkBuddy 图标拖入 Applications（应用程序）文件夹。官方特别提醒，不要直接从磁盘映像里运行，否则后续无法自动更新。
4. 登录：启动 WorkBuddy，点击「登录」，浏览器会打开登录页面，勾选协议后可以用微信扫码登录，也支持手机号、邮箱等方式。登录成功后返回客户端即可。

---

## 第二步：注册 TryAllAPI，创建正确分组的 API Key

WorkBuddy 通过 TryAllAPI（[https://tryallapi.com/](https://tryallapi.com/)）调用 Claude 5.6，所以要先准备一把 TryAllAPI 的 API Key。

![TryAllAPI 用户注册页：填写用户名、密码、邮箱后点击「注册」](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/6ccefa69-2b09-459b-8830-71fcb40efe16.png)

> 图注：TryAllAPI 注册页实拍，页面未填写任何信息。

根据 TryAllAPI 首页的使用指南，流程是：**注册账号 → 登录账号 → 充值额度 → 获取令牌（生成 API Key）**。

1. 打开注册链接 [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)，填写用户名、密码和邮箱，按提示完成注册。
2. 登录后充值额度，保证账户有可用余额。
3. 进入控制台的「API 令牌」页面（[https://tryallapi.com/console/token](https://tryallapi.com/console/token)），新建一个令牌，并**注意选择令牌分组**（见下方提醒）。
4. 复制 **`sk-` 开头**的 API Key，先保存好，第三步要填进 WorkBuddy。

### 分组怎么选？（重点）

我在 2026 年 12 月 22 日晚上再次查询 TryAllAPI 模型广场，`claude-opus-5-6` 和 `claude-sonnet-5-6` 当时都在 **Claude-Code-1** 和 **Claude-Code-2** 两个分组开放。不过就在同一天稍早的查询里，`claude-opus-5-6` 还只列在 **Claude-Code-2** 分组下，说明分组开放情况可能会调整。

所以建议：**创建令牌时直接选 `Claude-Code-2` 分组**，这样两个模型都能用，也避免分组调整后只选了 `Claude-Code-1` 导致调用 Opus 5.6 报错。不同分组的倍率不同，实际费用以 TryAllAPI 模型广场实时显示和控制台用量记录为准。

API Key 相当于你账户的钥匙，不要发到聊天、截图或公开文章里。

---

## 第三步：在 WorkBuddy 中添加 claude-opus-5-6 和 claude-sonnet-5-6

### 1. 打开添加模型入口

根据 WorkBuddy 官方「模型配置」文档，入口是：**头像 > 系统设置 > 模型**。

![WorkBuddy 系统设置的「模型」页：点击「添加模型」，提供商选择「自定义 / Custom」](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/9fd73ab5-4ed5-469b-b869-e7f1103038ac.png)

> 图注：截图来自 WorkBuddy 官方文档「模型配置」，红框和文字标注为本文添加。图中提供商显示的是官方示例选项，接入 TryAllAPI 时请改为「自定义 / Custom」。

1. 点击左下角头像，进入 **系统设置**，选择 **模型**；
2. 在「自定义模型」区域点击 **添加模型**；
3. 在「提供商」下拉框里选择 **自定义 / Custom**。官方文档说明，模型服务不在预设列表中时，就选这一项，手动填写接口地址、API Key 和模型名。

### 2. 逐项填写（两个模型各添加一次）

![WorkBuddy 配置 claude-opus-5-6 和 claude-sonnet-5-6 参数对照示意图：接口地址、API Key、模型名称和高级配置](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/629e6cb8-8aa8-4271-bee9-1d36ff3f9f6d.png)

> 图注：配置参数对照示意图（非软件截图），按 WorkBuddy「编辑模型」弹窗的字段结构绘制，添加时弹窗标题为「添加模型」。

**① 接口地址**

填写：

```text
https://tryallapi.com/v1/chat/completions
```

这里写到完整的 `/v1/chat/completions` 路径。如果国内网络访问主域名不稳定，可以改用 `https://api.tryallapi.com/v1/chat/completions`。两个模型填的接口地址相同。

**② API Key**

粘贴第二步复制的 `sk-` 开头的 API Key，注意前后不要带空格。两个模型可以共用同一个 Key。

**③ 模型名称**

第一条填写：

```text
claude-opus-5-6
```

保存后，再点一次 **添加模型**，按同样的参数添加第二条，模型名称填写：

```text
claude-sonnet-5-6
```

官方文档提醒，模型名称要填接口接受的参数值，所以要原样填写全小写、中间用连字符的 `5-6`，不要写成 `claude-opus-5.6`、「Claude Opus 5.6」，也不要加 `-thinking` 后缀。

**④ 高级配置**

| 选项 | 建议 | 原因 |
| --- | --- | --- |
| 工具调用 | ✅ 勾选 | TryAllAPI 标签含「工具」，WorkBuddy 执行任务需要调用工具 |
| 图片输入 | ✅ 勾选 | TryAllAPI 标签含「识图」，两个模型都支持图片输入，可以上传截图让它分析 |
| 思考模式 | ✅ 勾选 | 两个模型的自适应思考始终开启 |
| 仅思考模式 | ✅ 建议勾选 | Claude 5.6 的思考无法关闭，这一项对应「始终思考」的状态 |
| 允许关闭思考 | ⬜ 不勾选 | Anthropic 官方迁移指南说明，两个模型的思考不能关闭 |
| 自定义协议 | ⬜ 不勾选 | 使用的是标准 `/chat/completions` 地址，默认即可 |
| OpenAI Responses API | ⬜ 不勾选 | 接口地址填的是 Chat Completions 路径，保持默认协议 |

关于 **思考相关的三个选项**：Anthropic 官方迁移指南明确写了 Claude Opus 5.6 和 Sonnet 5.6 的思考始终开启（thinking is always on），不能关闭；想减少思考量，官方的做法是调低 effort（努力程度），而不是关闭思考。所以这里和之前接入其他模型时不同：**勾选「思考模式」和「仅思考模式」，不勾「允许关闭思考」**。

需要说明的是，WorkBuddy 官方文档没有对「仅思考模式」「允许关闭思考」这两个复选框的具体行为做细则说明。如果你的 WorkBuddy 版本界面表现不同，或者按上面勾选后测试连接报错，可以调整这两个选项后重新测试，**以「测试连接」通过、对话能正常回复为准**。

弹窗里如果出现这行提示：「当前仅展示思考开关，不展示强度选择；如需调节强度，请在下方选择可用档位。」说明这几个复选框只管思考的开关，具体强度在下方档位里选。

关于 **自定义协议**：官方文档说明，关闭（默认）时 WorkBuddy 会对自定义模型地址进行规范化，确保路径末尾包含 `/chat/completions`；开启后则直接按填写的地址请求。一般无需开启。

关于 **OpenAI Responses API**：本文填写的接口地址是 `/v1/chat/completions`，所以这一项不勾选，继续走 Chat Completions。

**⑤ 测试连接 → ⑥ 保存**

1. 点击 API Key 右侧的 **「测试连接」**，确认接口能正常响应；
2. 点击右下角的 **「保存」**；
3. 对第二个模型重复以上步骤。

官方文档提醒：保存配置不等于连接成功，也不会自动把所有会话切换到新模型；测试连接只是初步检查，测试请求本身也可能产生调用用量。

---

## 第四步：在对话界面按场景切换 Opus 5.6 和 Sonnet 5.6

![WorkBuddy 对话窗口切换 claude-opus-5-6 和 claude-sonnet-5-6 步骤示意图：按任务难度在两个模型之间切换](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/da9ae398-b9e2-4a95-b36a-fafb0e9e75a6.png)

> 图注：模型切换步骤示意图（非软件截图），依据 WorkBuddy 官方文档「模型配置」的说明绘制，实际界面以客户端为准。

1. 回到 WorkBuddy 的对话界面，点击输入框旁当前的模型名称，打开 **模型选择器**。官方文档说明，模型选择器会展示「自定义模型」分组。
2. **日常任务**选 **`claude-sonnet-5-6`**：修 Bug、写小功能、整理文档、数据分析、写文案等。
3. **复杂任务**切换到 **`claude-opus-5-6`**：跨模块重构、排查疑难问题、需要长时间自主执行的多步骤任务、需要读懂复杂图表或架构图的工作。
4. 发一个简单任务验证，例如先问一句普通问题，确认能正常回复；再上传一张截图，让它描述图片内容；最后交给它一个需要读写文件的任务，看看工具调用是否正常。

### 日常怎么选？

| 你的任务 | 建议模型 |
| --- | --- |
| 修 Bug、针对性生成代码、写测试、代码评审 | `claude-sonnet-5-6` |
| 写文档、整理资料、数据分析、内容创作 | `claude-sonnet-5-6` |
| 大规模重构、复杂系统问题排查、长时间自主任务 | `claude-opus-5-6` |
| 需要读懂图表、架构图等复杂视觉信息 | `claude-opus-5-6` |
| 不确定用哪个 | 先用 `claude-sonnet-5-6`，效果不满意再切到 `claude-opus-5-6` |

如果某个模型在列表里是灰色、不能选中，官方文档说明通常是没有填写接口地址或 API Key，点击提示里的「前往配置」补全并保存即可。

---

## 第五步：新手常见报错排查

**1. 调用 Opus 5.6 报错，但 Sonnet 5.6 正常**

优先检查令牌分组。分组开放情况可能调整，进入「API 令牌」页面确认这个 Key 所属的分组，并到模型广场查看 `claude-opus-5-6` 当前开放的分组；建议把令牌分组设为 `Claude-Code-2`。

**2. 测试连接失败，提示认证错误或 401**

检查 API Key 是否完整复制、前后有没有多余空格，确认用的是「API 令牌」页面里 `sk-` 开头的 Key，并检查账户是否还有可用额度。

**3. 提示模型不存在**

确认模型名称是 `claude-opus-5-6` 或 `claude-sonnet-5-6`，一个字符都不能差。常见错误包括写成 `claude-opus-5.6`、大小写混用，或者多加了 `-thinking` 后缀。

**4. 返回内容像网页，或者报 JSON 解析错误**

通常是接口地址写错，返回了 HTML 页面。检查域名是否为 `https://tryallapi.com`，路径是否完整包含 `/v1/chat/completions`，不要漏掉 `/v1` 或 `/chat/completions`。

**5. 与思考设置相关的报错**

两个模型的思考始终开启，不能关闭。如果对话或测试连接时出现和思考参数有关的报错，回到模型编辑页，按第三步的建议勾选「思考模式」「仅思考模式」，取消「允许关闭思考」，重新测试连接并保存；如果仍有差异，以测试连接通过为准。

**6. 协议选项勾错**

按本文填写 Chat Completions 地址时，「OpenAI Responses API」和「自定义协议」都保持不勾选。如果之前误勾了，取消勾选后重新测试连接并保存。

**7. 连接成功，但上传图片或调用工具不生效**

回到模型编辑页，确认「图片输入」和「工具调用」都已勾选并保存，再用对应任务单独验证。

**8. 费用怎么算？**

自定义模型的调用费用由第三方服务收取。WorkBuddy 官方文档说明，自定义模型产生的全部费用由你向第三方支付，实际扣费以 TryAllAPI 控制台的用量记录为准。

---

## 总结

在 WorkBuddy 里用上 Claude Opus 5.6 和 Sonnet 5.6，只需四步：

1. 从 [WorkBuddy 官网](https://www.workbuddy.cn/)下载安装并登录；
2. 在 [TryAllAPI](https://tryallapi.com/register?aff=5A6A) 注册，创建 `sk-` 开头的 API Key，令牌分组建议选 `Claude-Code-2`；
3. 在 **头像 > 系统设置 > 模型** 分别添加两个自定义模型：接口地址 `https://tryallapi.com/v1/chat/completions`，模型名称 `claude-opus-5-6` 和 `claude-sonnet-5-6`，高级配置勾选「工具调用」「图片输入」「思考模式」「仅思考模式」，不勾「允许关闭思考」「自定义协议」「OpenAI Responses API」，然后测试连接并保存；
4. 在对话的模型选择器里按任务难度切换：日常用 Sonnet 5.6，复杂任务用 Opus 5.6。

觉得有用的话，**建议先收藏**，配置时可以对照图片一步步操作！

---

资料来源：WorkBuddy 官网及官方文档「Windows 系统安装指南」「Mac 系统安装指南」「模型配置」（workbuddy.cn，2026 年 12 月 22 日查看）；TryAllAPI 模型广场公开数据与首页使用指南（2026 年 12 月 22 日查询）；Anthropic 官方发布文章《Introducing Claude Opus 5.6 and Claude Sonnet 5.6》（2026 年 12 月 21 日）及 Claude 开发者文档中两个模型的概览页与迁移指南。
