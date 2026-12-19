# 多模型 API 网关接入与选型指南

在 IDE 中换模型时，保留同一条测试提示，先只改一个变量。下面用 [QuickRouter](https://quickrouter.ai) 演示怎样区分协议、核对模型权限，再把通过验证的配置用于多个开发工具。

## 先选协议，再填地址

| 客户端调用方式 | Base URL | 最终请求路径 | 主要输入 |
| --- | --- | --- | --- |
| OpenAI Chat Completions | `https://api.quickrouter.ai/v1` | `/v1/chat/completions` | `messages` |
| OpenAI Responses | `https://api.quickrouter.ai/v1` | `/v1/responses` | `input` |
| Anthropic 原生 Messages | `https://api.quickrouter.ai`（不带 `/v1`） | `/v1/messages` | `messages`、`max_tokens` |

表中基址适用于由 SDK 自动补路径的客户端。若工具要求完整 Endpoint，填域名加最终路径即可。遇到 `/v1/v1/`，优先检查自动拼接与手填路径是否重复。

## 用一次短请求核对配置

在当前环境设置 `QUICKROUTER_API_KEY`，安装 `python -m pip install -U openai`。示例使用 Responses，关闭 SDK 自动重试，便于把一次调用与控制台用量记录对应起来。

```python
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.environ["QUICKROUTER_API_KEY"],
    base_url="https://api.quickrouter.ai/v1",
    max_retries=0,
    timeout=30,
)
result = client.responses.create(model="gpt-6.2-sol", input="只回复 OK")
print(result.output_text)
```

## 网关选型核对表

| 核对项 | 实际怎么测 |
| --- | --- |
| 模型与分组 | 在[模型目录与实时价格](https://quickrouter.ai/models)核对 ID、端点与分组。可用 `gpt-6.2-astra` 测 Responses，用 `claude-sonnet-5-5` 测 Messages。 |
| 跨模型兼容 | 用同一组 Chat Completions 消息分别试 `gemini-4-neon`、`deepseek-v4.1-flash`、`grok-4.7`。先比对文本，再逐项打开流式或工具调用。 |
| 费用 | 按相同输入和输出量比较，区分按次、按 Token 和缓存费率。实际费用以对应密钥分组的账单为准。 |
| 异常处理 | 401 先核对凭据。429 检查额度与限流，尊重 Retry-After。切换备用模型前核对工具与输出格式，已收到流式内容时不要直接重放。 |

## 多个 IDE 共用配置

1. 先用 [QuickRouter Switch 的 19 款客户端配置教程](https://doc.quickrouter.ai/docs/tutorial-quickstart-tool.html)选中客户端，备份原配置。相同模型在不同工具中可能走不同协议。
2. 在每个 IDE 的密钥设置中单独注入凭据，不把密钥写进项目文件。团队或生产环境建议分开管理凭据，便于撤销和分摊费用。
3. 重新打开客户端，逐个验证短对话、工具调用和流式结束事件。记录模型 ID、路径、时间与状态码，分享排查记录前移除敏感信息。

继续阅读 [多 IDE 共用 API 配置与验收](https://quickrouter.ai/blog/multi-ide-shared-api-key-proxy-guide)与 [Claude Code 基址迁移](https://quickrouter.ai/blog/claude-code-anthropic-base-url-migration-guide)。
