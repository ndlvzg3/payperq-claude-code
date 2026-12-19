# PayPerQ Claude Code：按 token 付费而非包月订阅，运行非 Claude 模型和私有模型，并修复 401 key 错误

Claude Code 通常通过信用卡订阅来付费。如果将其指向 PayPerQ (PPQ) 的 API，你就可以完全跳过订阅，通过加密货币或卡进行充值，并仅为实际使用的 token 付费。你还可以将 Claude Code 指向 PPQ 数百个模型中的任何一个，而不仅限于 Anthropic 的模型。在使用前需要注意的一点：在选定模型之前，页眉会显示 `Opus 5.5 · API Usage Billing`，因此请先切换到更经济的模型，然后再发送第一条消息。

> PayPerQ 是一个按需付费的 AI API。无需账户，无需订阅：只需充值低至 10 美分，即可使用 Bitcoin、Lightning、Monero、stablecoins 或银行卡支付，平均每次查询约 1 美分。根据 PPQ 自己的数据，大多数用户每月花费约 $4，而单一的 ChatGPT 订阅费用则为 $20 以上。👉 [充值你的 PayPerQ 余额（低至 10 美分）并获取 API key](https://ppq.ai/invite/febae3ed)

## PayPerQ 在 Claude Code 中的实际费用

这里没有套餐层级可以比较。PayPerQ 没有计划、没有周期，也没有自动续费。你充值一个余额，每次请求都会从中扣除，余额会一直保留直到用完。唯一需要对比的是每个模型的 token 价格。

PayPerQ 目录中的两个已验证示例（PPQ 的 Claude Code 指南上次更新于 2026 年 10 月 28 日，因此将这些视为撰写时的价格；当前数据在目录的 `pricing.input_per_1M_tokens` 和 `pricing.output_per_1M_tokens` 字段中）：

| 模型 (目录 ID) | 输入价格，每 1M token | 输出价格，每 1M token | 备注 |
| --- | --- | --- | --- |
| `qwen/qwen3.7-flash` | $0.03165 | $0.13715 | 支持 `tools`，接受文本、图像和视频输入 |
| `anthropic/claude-haiku-5.5` | $0.1055 | $0.5275 | Anthropic 的 Haiku，按 PPQ 费率计费 |

从这些数字来看：如果你的编码会话运行到一个紧凑的上下文（比如说 100k 输入 token 和 30k 输出 token），在 `qwen3.7-flash` 上大约是 $0.01，即使按 Haiku 费率计算也大约是 $0.03。订阅读者在同一周的账单仍然是固定的。这就是此设置的全部核心主张，且经得起推敲：轻度到中度使用会比固定订阅便宜，而重度全天候的智能体使用则可能使按量计费变得昂贵，因此请在 PPQ 的账户活动页面关注每次请求的支出，该页面显示了具体的扣费情况。

## 分五步将 Claude Code 连接到 PayPerQ

### 1. 安装 CLI

Claude Code 作为命令行工具发布。安装后，运行 `claude --version`；正常的安装会打印出一个版本号，例如 `2.1.312 (Claude Code)`。如果你的 shell 提示找不到 `claude`，说明安装目录还没有加入 PATH，Claude Code 文档中有针对该问题的修复方法。安装本身可以通过 Homebrew、WinGet、npm 或 Linux 包管理器完成，具体取决于你的平台。

### 2. 复制 PayPerQ API key

从 ppq.ai/api-docs 复制你的 key，或者专门在 ppq.ai/api-keys 上为 Claude Code 创建一个独立的 key，以保持使用记录分离。👉 [获取你的 PayPerQ API key](https://ppq.ai/invite/febae3ed)

### 3. 编辑 settings.json

Claude Code 在每次启动时都会读取你主目录下的 `settings.json`，其 `env` 块可以指向不同的端点。创建 `~/.claude/settings.json`（在 Windows 上则是 `%USERPROFILE%\.claude\settings.json`），或在其中添加 `env` 块：

json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.ppq.ai",
    "ANTHROPIC_AUTH_TOKEN": "<your PayPerQ API key>",
    "ANTHROPIC_API_KEY": ""
  }
}


将 key 放在 `ANTHROPIC_AUTH_TOKEN` 中，并将 `ANTHROPIC_API_KEY` 留空。这个组合很重要，原因见下一节。

### 4. 使用 /status 进行验证

启动 Claude Code 并运行 `/status`。Status 选项卡应该显示 `Auth token: ANTHROPIC_AUTH_TOKEN`、`Anthropic base URL: https://api.ppq.ai` 以及一行默认模型。如果 base URL 行完全丢失，说明 env 块没有被读取。请检查文件路径（尤其是 Windows 上的路径）以及 JSON 是否有效。

### 5. 选择一个经济的模型

输入 `/model qwen/qwen3.7-flash`（或你选择的任何 ID）。Claude Code 确认输入 `Set model to qwen/qwen3.7-flash and saved as your default for new sessions` 并将其写入 settings.json。在启动时也请注意两个默认设置：工作区信任提示会高亮显示 `No, exit`，因此除非你想退出，否则请手动选择 `Yes, I trust this folder`。

## 导致大多数设置失败的凭据优先级陷阱

Claude Code 可以从多个地方获取其凭据，它们并不平等。Anthropic 的身份验证文档对它们的排名如下：`ANTHROPIC_AUTH_TOKEN` 高于 `ANTHROPIC_API_KEY`，`ANTHROPIC_API_KEY` 高于 `apiKeyHelper` 脚本，`apiKeyHelper` 脚本高于 `/login` 的订阅登录。网关文档还增加了一条令人不快的规则：“当 shell export 和 settings-file 的 `env` 块同时设置同一个变量时，settings-file 的值优先。”

这意味着你 `settings.json` 中的一个陈旧的 `ANTHROPIC_AUTH_TOKEN` 会覆盖你刚刚在 shell 中 export 的新 key，而你会对着 401 错误百思不得其解。每当你遇到身份验证问题时，运行 `/status` 来查看当前实际处于激活状态的来源。此外，请清除机器上残留的 Anthropic 订阅登录：在 Claude Code 内部运行 `/logout`，以便 PPQ 的凭据成为唯一可用的凭据。

## 在 Claude Code 中运行非 Claude 模型

`/model <id>` 命令接受任何模型 ID 作为文本。两个限制条件：该 ID 必须来自 PPQ 的模型目录（`id` 字段，而非显示名称），并且该模型的 `supported_parameters` 必须包含 `tools`，这是智能体功能（文件编辑、命令执行）所必需的。没有 `tools` 的模型会在 Claude Code 的核心工作流中崩溃。

要更进一步，请重新映射 Claude Code 的内置名称。三个环境变量可以控制 `opus`、`sonnet` 和 `haiku` 解析为什么，根据 Anthropic 的文档，`ANTHROPIC_DEFAULT_HAIKU_MODEL` 变量也控制后台功能：

json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.ppq.ai",
    "ANTHROPIC_AUTH_TOKEN": "<your PayPerQ API key>",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "moonshotai/kimi-k2.6",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "moonshotai/kimi-k2.6",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "google/gemini-3-flash-preview"
  }
}


这些 ID 是经过验证支持工具调用的示例。该指南还列出了 `mistralai/devstral-2512`、`z-ai/glm-4.7` 和 `minimax/minimax-m2.1`。完整且最新的列表位于 PPQ 目录中，该目录会随着模型价格的变动而变动。👉 [获取一个 API key 并在 Claude Code 中试用这些模型](https://ppq.ai/invite/febae3ed)

当你启动时，会看到两个外观上的小问题。像 `Model "google/gemini-3-flash-preview" isn't recognized · context assumed to be 200k tokens` 这样的警告是无害的；模型依然会响应。另外，Claude Code 内置的 `/model` 选择器显示的是 Anthropic 自家的价格，这与 PPQ 向你收取的费用不符，因此请将目录视为你的真实价格表。

## VS Code 扩展需要单独的设置

VS Code 扩展自带用于聊天面板的 CLI 副本，并且它会在读取 `~/.claude/settings.json` 之前检查自己的凭据设置。根据 Anthropic 的网关文档：“该扩展在启动前会从此设置中检查凭据，因此这是网关凭据的可靠存放位置；`~/.claude/settings.json` 中的值会到达生成的进程，但无法到达扩展自身的登录检查。”

在你的 VS Code `settings.json` 中，将相同的三个值（base URL、你的 PPQ key，然后是一个空字符串）作为三元数组添加到 `claudeCode.environmentVariables` 下。如果在此之后扩展仍然弹出登录提示，请启用 `claudeCode.disableLoginPrompt`，VS Code 文档将其描述为“跳过身份验证提示（针对第三方提供商设置）”。要确认其有效，请在面板中发送一个简短的提示，然后检查 ppq.ai/account-activity 以查看该请求是否已显示并计费。

请注意，此设置仅涵盖聊天面板。要在集成终端中运行 `claude`，仍然需要单独安装 CLI。

## 私有 TEE 模型：端到端加密编码

这是 Claude Code 可以获得且很难找到其他地方的功能。PayPerQ 的私有模型在安全的硬件 enclaves 中运行，并带有客户端加密，因此不仅 PPQ 的服务器无法读取你的提示词，连模型主机也无法读取。由于加密发生在客户端，Claude Code 会连接到本地代理而不是 `api.ppq.ai`：

1. 安装 `ppq-private-mode` npm 包（需要 Node.js 20+）并设置你的 PPQ_API_KEY，然后运行 `ppq-private-mode proxy`。在 Windows PowerShell 上，可以使用 `$env:PPQ_API_KEY` 设置临时变量，或者使用 `setx` 进行持久化并打开一个新终端。
2. 启动时会打印出一行证明信息（`Attestation verified — enclave: inference.tinfoil.sh, code fingerprint: ...`）以及它正在监听的地址：`http://127.0.0.1:8787`。其端点包括 `POST /v1/messages`，这是 Anthropic 原生格式，因此 Claude Code 可以直接连接。
3. 指向它：

json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8787",
    "ANTHROPIC_AUTH_TOKEN": "<your PayPerQ API key>",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_MODEL": "private/glm-5-3",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "private/deepseek-v4-1-flash"
  }
}


支持工具调用的私有模型是 `glm-5-3`、`deepseek-v4-1-flash`、`gpt-oss-120b`、`llama3-3-70b` 和 `kimi-k3-1-pro`。启动一个新的会话并运行 `/status`，base URL 行必须显示为 `http://127.0.0.1:8787`。要切换回常规路由，请恢复 `ANTHROPIC_BASE_URL` 为 `https://api.ppq.ai` 并删除这两行模型配置。私有模型的价格位于 ID 以 `private/` 开头的目录中。

## 401 错误：按顺序检查的四件事

一个被拒绝的 key 表现为 `401 API key not found or has been revoked · Retrying in 3s · attempt N/10`。Claude Code 会持续重试大约四分钟，然后以 `Please run /login · API Error: 401 API key not found or has been revoked` 放弃。在尝试其他操作之前，请依次排查以下四个步骤：

1. 从 ppq.ai/api-docs 重新复制 key。被吊销的 key 也会导致同样的错误，因此旧复制的 key 即使看起来没问题，也可能已经失效。
2. 检查 settings.json 的 `env` 块中是否留有一个覆盖你 shell export 的陈旧 token（参见上面的优先级规则）。`/status` 会告诉你哪个来源是激活状态。
3. 确认 `ANTHROPIC_BASE_URL` 为 `https://api.ppq.ai`，且 key 位于 `ANTHROPIC_AUTH_TOKEN` 中，而不是 `ANTHROPIC_API_KEY` 中。
4. 使用 `/logout` 清除任何残留的 Anthropic 登录。来自先前订阅的已保存登录信息会残留在机器上，并可能与 PPQ 凭据冲突。

## 关于第三方网关的诚实提示

在提交之前值得了解这一点，因为它直接来自 Anthropic 的文档：“Anthropic 不会背书、维护或审计第三方网关产品，也不支持通过任何网关将 Claude Code 路由到非 Claude 模型。”通过 PPQ 运行 Claude 模型通常工作正常，而非 Claude 模型也会响应，但两者都超出了 Anthropic 支持的范围。你是在自行承担风险进行此配置。PPQ 那边的抵消措施是指南本身是开源的，如果你发现步骤失效，可以通过 GitHub 问题或拉取请求进行报告。

## 快速问题解答

**我需要 PayPerQ 账户或电子邮件吗？** 不需要。充值最低 10 美分，使用 Bitcoin、Lightning、Monero、stablecoins 或银行卡，一个 credit id 就足以开始使用。对话默认存储在你的设备上，每个聊天模型都带有隐私等级标签：Anon、ZDR 或 TEE。

**同一个 key 可以用于 Claude Desktop 吗？** 可以。Claude Desktop 支持内置的第三方推理网关（通过 Developer 菜单，凭据类型为 Static API key，base URL 为 `https://api.ppq.ai`，认证方式为 bearer），指南建议将两者配对使用同一个 PPQ key。

**相同的凭据适用于 OpenAI SDK 工具吗？** 可以，但路径不同。OpenAI 格式的请求使用带有 `/v1` 后缀的 base URL。Claude Code 使用 Anthropic 原生端点，即直接使用 `https://api.ppq.ai`，不要在后面加上后缀。

## 到底该选哪种设置

在常规的 PPQ 端点上选择一个模型并将其作为主力：`qwen/qwen3.7-flash` 是记录中较便宜的选项，如果你特别想要 Claude 的质量，可以使用像 `anthropic/claude-haiku-5.5` 这样的 Claude ID，但需检查目录中的当前价格。如果你在仓库中同时使用了智能体操作和快速后台任务，请将 opus 和 sonnet 映射到一个强大的模型，将 haiku 映射到一个便宜且快速的模型。如果你的代码是敏感的，请切换到 TEE 代理路由。最后确认三件事：CLI 已安装，key 位于 `ANTHROPIC_AUTH_TOKEN` 中，并且你选择的任何模型在其支持的参数中列出了 `tools`。👉 [充值 PayPerQ（低至 10 美分）并配置 Claude Code](https://ppq.ai/invite/febae3ed)
