# DeepSeek API 完整开发文档（2026-11 全功能版）

> 版本记录
> - v1（2026-05）：基础对话 API。Chat Completions 端点、流式输出、JSON 输出、函数调用、FIM、上下文缓存、错误码。
> - v2（2026-11-14）：并入 2026-10 起发布的平台全部能力，学习范围覆盖官方文档站 guides 栏目全部功能页，共 22 页：构建 Chatbot 总览、联网工具、文件解析、会话标题、用户元信息标记、模型内容安全、网页搜索与抓取、OCR、语音合成、语音识别、图像理解、Files API、Responses API、Anthropic API、思考模式、多轮对话、对话前缀续写、FIM 补全、JSON Output、Tool Calls、上下文硬盘缓存、模型与价格页及 2026-10-17 公告页。v1 中已过时的内容（旧模型表、4096/8192 输出上限等）已按 2026-11 官方文档改正。

## 文档概述：平台能力全景

DeepSeek 开放平台当前的能力分四层：

1. **协议入口层**（三种格式，任选其一，后端模型相同）
   - Chat Completions：OpenAI Chat Completions 兼容格式，生态最通用，绝大多数 SDK 直接可用
   - Responses：OpenAI Responses API 格式，为 Codex 等新一代客户端适配
   - Anthropic Messages：Anthropic Messages 格式，供 Claude Code、Claude Desktop 等生态直连
2. **模型能力层**：思考模式、多轮对话、JSON 输出、Tool Calls（含 strict 模式）、对话前缀续写（Beta）、FIM 补全（Beta）、上下文硬盘缓存、图像理解
3. **Chatbot 增值层**（在对话请求中通过参数或内容块开启）：联网工具（联网搜索、图片搜索、深度思考搜索、阅读链接）、文件解析（先经 Files API 上传再引用）、会话标题、用户元信息标记、模型内容安全
4. **独立工具 API 层**（不经过对话模型，直接 HTTP 调用）：网页搜索、网页抓取、文字识别、语音合成、语音识别

一句话选型：普通对话集成走 Chat Completions；要让模型自己决定何时搜索、读网页、读文件，用联网工具加文件解析；要在自己的代码里程序化搜索抓取，用独立工具 API；接 Claude Code 用 Anthropic 入口，接 Codex 用 Responses 入口。

## 〇、全局信息

### 1. 基础域名总表

| 用途 | base_url / 端点 |
|---|---|
| OpenAI 兼容对话 | `https://api.deepseek.com`（SDK 自动拼 `/chat/completions`；裸 HTTP 写 `POST /chat/completions` 或 `POST /v1/chat/completions` 均可） |
| Responses API | `https://api.deepseek.com`，端点 `POST /responses` |
| Anthropic 兼容 | `https://api.deepseek.com/anthropic`（SDK 自动拼 `/v1/messages`；裸 HTTP 写 `POST /anthropic/v1/messages`） |
| Beta 功能（前缀续写、FIM、strict 工具） | `https://api.deepseek.com/beta` |
| 网页搜索 / 抓取 | `POST /v1/tools/search`、`POST /v1/tools/fetch` |
| 文字识别 OCR | `POST /v1/tools/ocr` |
| 语音合成 TTS | `POST /v1/tools/tts`（整段）；WebSocket `wss://api.deepseek.com/v1/tools/tts`（流式） |
| 语音识别 ASR | `POST /v1/tools/asr` |
| Files API | `https://api.deepseek.com/files`（Anthropic 版 `/anthropic/v1/files`） |

### 2. 鉴权规则（所有请求必填）

- OpenAI 兼容、Responses、全部工具 API：请求头 `Authorization: Bearer sk-xxxxxxxx`
- Anthropic 兼容：请求头 `x-api-key: sk-xxxxxxxx`，也接受 Bearer 形式，二者任选其一
- Anthropic 兼容入口引用文件（图片或文档的 `source.type: "file"`）以及调用 Anthropic 版 Files API 端点时，必须另加请求头 `anthropic-beta: files-api-2025-04-14`
- API Key 在 DeepSeek 开发者控制台创建，以 `sk-` 开头；禁止前端硬编码、禁止提交代码仓库、泄露后立即在控制台销毁重建
- 请求体编码 UTF-8；文件上传类端点用 `multipart/form-data`，其余用 JSON

### 3. 可用模型清单（2026-11）

| 模型名 | 实际版本 | 上下文 | 最大输出 | 思考模式 | 图像理解 | 账号级并发上限 |
|---|---|---|---|---|---|---|
| deepseek-flash | DeepSeek-V4.1-Flash-1017 | 1M | 384K | 默认开启，可关闭 | 支持 | 2500 |
| deepseek-v4-pro | DeepSeek-V4-Pro-0813 | 1M | 384K | 默认开启，可关闭 | 不支持 | 500 |

旧名兼容规则：`deepseek-v4-flash`、`deepseek-v4-flash-vision-exp`、`deepseek-chat`、`deepseek-reasoner` 仍可调用，一律由上表新模型承接并按承接模型计费。Anthropic 兼容入口还接受 `claude` 开头的模型名：`claude-opus*` 映射 deepseek-v4-pro，其余 `claude*` 映射 deepseek-flash；不以 `claude` 开头的未知模型名返回 400。

### 4. 价格总表

**模型 token 价格**（人民币，每百万 token，斜杠前为空闲时段价、斜杠后为高峰时段价）：

| 计费项 | deepseek-flash | deepseek-v4-pro |
|---|---|---|
| 输入，缓存命中 | 0.02 / 0.04 元 | 0.15 / 0.30 元 |
| 输入，缓存未命中 | 1 / 2 元 | 4.5 / 9.0 元 |
| 输出 | 4 / 8 元 | 13.5 / 27.0 元 |

高峰时段为北京时间周一至周五 9:00–12:00 与 14:00–18:00（不含中国法定节假日）；周末与节假日全天、工作日其余时间为空闲时段，价格一律为高峰的一半。思考模式不加价，思考 token 按输出 token 计。

**工具类价格**：

| 项目 | 计费单位 | 价格 |
|---|---|---|
| 网页搜索（文字与图片，含联网工具内触发） | 每 1,000 次成功 | 5 元 |
| 网页抓取（含联网工具内阅读链接） | 每 1,000 次成功 | 5 元 |
| 文件解析 / OCR | 每 1,000 页 | 1.5 元 |
| 语音合成 TTS | 每 10,000 字符 | 刊例价 3 元，限时 5 折 1.5 元 |
| 语音识别 ASR | 每小时音频 | 刊例价 0.78 元，限时 5 折 0.39 元 |
| 会话标题、内容安全审核参数本身 | — | 开启不收费（安全审核消耗的 token 按输出 token 计） |
| `user_data` 方式上传文件 | — | 免费不计费 |

## 一、三种协议的选择与差异

| 对比项 | Chat Completions | Responses | Anthropic Messages |
|---|---|---|---|
| 端点 | `/chat/completions` | `/responses` | `/anthropic/v1/messages` |
| 消息字段 | `messages` | `input`（字符串或输入项列表）加 `instructions` | `messages` 加 `system` |
| 思考开关 | `thinking: {"type": "enabled"/"disabled"}` | `reasoning: {"effort": "none"/"low"/"high"/"max"}` | 同 Responses 的 `reasoning`，另有 `thinking` 别名 |
| 思考强度 | `reasoning_effort` | `reasoning.effort` | `reasoning.effort` 或 `output_config.effort` |
| 文件块类型 | `{"type": "file", "file_id": ...}` | `{"type": "input_file", "file_id": ...}` | `{"type": "document"/"image", "source": {...}}` |
| 图片块类型 | `image_url` 或 `file` | `input_image` | `image` 加 `source` |
| 用户元信息标记 | 支持 `latest_reminder` | 不支持 | 支持 `latest_reminder` |
| 联网工具声明 | `tools: [{"type": "deepseek_web_search"}, ...]`，条目带 `name` | 同左但条目不带 `name` | 同 Chat Completions |
| 流式结束标记 | 最后一个 chunk 后 `data: [DONE]`；拒答时不发 | 以 `response.completed` / `incomplete` / `failed` 事件结束，无 `[DONE]` | 以 `message_stop` 事件结束，无 `[DONE]` |
| 有状态续接 | 无状态，须自传历史 | 无状态，`previous_response_id`、`conversation`、`store` 均不支持 | 无状态 |
| 未知参数行为 | 部分参数静默忽略（详见各节） | 不支持的参数一律静默忽略不报错 | `anthropic-version` 等忽略，非法值可能 422 |
| 典型用途 | 通用集成、绝大多数 OpenAI 生态工具 | Codex、OpenAI 新 SDK 默认路径 | Claude Code、Claude Desktop、Anthropic SDK |

选型建议：新项目默认 Chat Completions 加 deepseek-flash，生态最成熟；要复用 Anthropic 生态客户端就直接设 `ANTHROPIC_BASE_URL` 指向 DeepSeek；用 Codex 时走 Responses。三种协议底层模型与计费完全一致，切换成本只在请求格式。

## 二、核心对话接口：Chat Completions

### 1. 请求体参数

```json
{
  "model": "deepseek-flash",
  "messages": [
    {"role": "system", "content": "系统提示词，设定AI角色与规则"},
    {"role": "user", "content": "用户输入，可以是字符串或内容块数组"}
  ],
  "thinking": {"type": "enabled"},
  "reasoning_effort": "high",
  "temperature": 0.7,
  "top_p": 1.0,
  "max_tokens": 4096,
  "stream": false,
  "stop": ["\n\n用户："],
  "response_format": {"type": "text"},
  "tools": [],
  "tool_choice": "auto",
  "safety_check": {"level": "high"},
  "title": {"enabled": true},
  "user": "业务侧用户唯一标识（可选）"
}
```

**必填参数**

1. `model`：字符串，取值见模型清单
2. `messages`：数组。role 枚举为 `system` / `user` / `assistant` / `tool`，另有 DeepSeek 扩展角色 `latest_reminder`（见第九章）；content 为文本字符串或内容块数组（图片、文件等场景必须用块数组）

**可选通用参数**

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| thinking | object | enabled | 思考模式开关，`{"type": "enabled"}` 或 `disabled`，详见第三章 |
| reasoning_effort | string | high | 思考强度：low / high / max。传入的 minimal、medium、xhigh、ultra 会分别映射为 low、high、high、max |
| temperature | float | — | 有效范围 0 至 2.0；**思考模式下不生效**（不报错但不生效） |
| top_p | float | 因模式而异 | 行为矩阵见第三章；简单场景可不传 |
| max_tokens | int | — | 最大输出 token，上限 384K |
| stream | bool | false | true 开启 SSE 流式 |
| stop | string 数组 | null | 停止序列，最多若干个；开启联网工具或安全审核后由服务端控制，传入被忽略 |
| response_format | object | text | `{"type": "json_object"}` 强制 JSON 输出，见第五章 |
| tools | array | 无 | 客户端函数调用工具或服务端联网工具，见第五章与第八章 |
| tool_choice | string/object | auto | auto / none / 指定工具；联网工具不可被强制指定 |
| safety_check | object | 无 | 内容安全审核，见第九章 |
| title | object | 无 | 会话标题生成，见第九章 |
| user | string | null | 终端用户标识，用于限速隔离与日志溯源 |

### 2. 标准非流式响应结构

```json
{
  "id": "chatcmpl-xxxxxxxx",
  "object": "chat.completion",
  "created": 1773689600,
  "model": "deepseek-flash",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "模型回答文本",
        "reasoning_content": "推理思考过程，开启思考时返回",
        "tool_calls": [],
        "server_tool_calls": [],
        "annotations": [],
        "title": "本轮会话标题，开启 title 时返回"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 45,
    "completion_tokens": 120,
    "prompt_cache_hit_tokens": 10,
    "prompt_cache_miss_tokens": 35,
    "completion_tokens_details": {"reasoning_tokens": 80, "safety_tokens": 0},
    "total_tokens": 165
  }
}
```

- `finish_reason` 枚举：`stop` 正常结束；`length` 达到 max_tokens 截断；`tool_calls` 触发客户端函数调用；`content_filter` 内容安全拒答，此时 `content` 为空字符串
- `server_tool_calls` 与 `annotations` 仅使用联网工具时返回，结构见第八章
- usage 中 `prompt_cache_hit_tokens` 为缓存命中输入量，命中部分按缓存价计费

### 3. 流式 SSE 响应

响应头 `Content-Type: text/event-stream`，每行一条 `data: {json}`，正常结束以 `data: [DONE]` 收尾。思考内容走 `delta.reasoning_content`，正文走 `delta.content`。联网工具的工具过程走与 `delta` 并列的 `server_tool_event` 字段（第八章）。拒答结束时最后 chunk 的 `delta.refusal` 给出拒答说明，且不发 `[DONE]`。

### 4. 代码示例

```bash
curl -X POST https://api.deepseek.com/chat/completions \
-H "Authorization: Bearer sk-替换你的密钥" \
-H "Content-Type: application/json" \
-d '{
  "model": "deepseek-flash",
  "thinking": {"type": "disabled"},
  "messages": [
    {"role":"system","content":"你是中文助手，简洁回答"},
    {"role":"user","content":"介绍DeepSeek API"}
  ],
  "max_tokens":512
}'
```

```python
from openai import OpenAI
import os

client = OpenAI(api_key=os.getenv("DEEPSEEK_API_KEY"), base_url="https://api.deepseek.com")

# 非流式
resp = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{"role": "user", "content": "写快速排序Python代码"}],
    extra_body={"thinking": {"type": "disabled"}},
)
print(resp.choices[0].message.content)

# 流式
stream = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{"role": "user", "content": "讲一个短篇故事"}],
    stream=True,
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

注意：OpenAI SDK 不认识 `thinking`、`safety_check`、`title` 等 DeepSeek 扩展参数，必须放进 `extra_body` 传入。

## 三、思考模式

### 1. 开关与强度

| 操作 | Chat Completions | Responses | Anthropic |
|---|---|---|---|
| 开关 | `thinking: {"type": "enabled"/"disabled"}` | `reasoning: {"effort": "none"}` 即关闭 | `reasoning: {"effort": "none"}`；`thinking: {"type": "enabled"/"disabled"}` 也可，`adaptive` 按 enabled 处理，`budget_tokens` 被忽略 |
| 强度 | `reasoning_effort: "low"/"high"/"max"` | `reasoning.effort` | `reasoning.effort` 或 `output_config.effort` |

思考模式现在**默认开启**，默认强度 high。不想思考要显式关闭。

### 2. 参数限制

- 思考模式下 `temperature`、`presence_penalty`、`frequency_penalty` 不生效（为兼容旧软件不报错）
- `top_p` 行为矩阵：
  - deepseek-flash：思考模式下生效，有效下限 0.95；非思考模式恒为 1.0，传入被忽略
  - deepseek-v4-pro：思考模式忽略传入值（启用工具调用时固定 0.95，否则 1.0）；非思考模式生效

### 3. 响应中的思考内容

Chat Completions 走 `message.reasoning_content`（流式为 `delta.reasoning_content`）；Anthropic 走 `thinking` 内容块（带 `signature` 签名）；Responses 走 `reasoning` 输出项的 `reasoning_text`。思考 token 在 usage 中单列为 `reasoning_tokens`，按输出 token 计费。

### 4. 多轮回传规则（重要）

- **不带 tools 的多轮**：历史轮次的 `reasoning_content` 无需回传，传了也会被忽略
- **带 tools 的多轮**：历史轮次的 `reasoning_content` 必须完整回传，缺失时 API 返回 400——即使该轮模型并没有实际调用工具。Anthropic 协议下建议原样回传完整 content 数组（含 `thinking` 块），不要依赖自动恢复

## 四、多轮对话与上下文硬盘缓存

### 1. 多轮对话

三种协议都是无状态接口，服务端不保存会话，每轮请求都要完整拼接历史消息：

```python
messages = [{"role": "user", "content": "世界上最高的山是什么？"}]
response = client.chat.completions.create(model="deepseek-flash", messages=messages)
messages.append(response.choices[0].message)                      # 追加 assistant 回复
messages.append({"role": "user", "content": "那第二高呢？"})      # 追加新提问
response = client.chat.completions.create(model="deepseek-flash", messages=messages)
```

使用联网工具或内容安全时，历史回传规则有专门要求（第八章第九章），不能只回传纯文本。

### 2. 上下文硬盘缓存

默认开启，无需改代码。计费上缓存命中的输入部分按缓存命中价（flash 空闲时段 0.02 元每百万 token，是未命中价的五十分之一），是控制成本的最大杠杆。

工作机制：服务端把输入前缀按单元落盘，后续请求的前缀与缓存单元**完全一致**才命中，部分匹配不命中。落盘时机有三种：每次请求的输入结束位置与输出结束位置各落一个单元；系统检测多请求间的公共前缀并落盘；长输入按固定 token 间隔落盘。

命中率最大化做法：

1. 静态内容前置：system 提示词、长文档放在 messages 开头，变化的问题放末尾
2. 前缀保持逐字一致：`A+B` 与 `A+C` 不能互相命中，公共前缀 `A` 需要系统额外落盘一轮后第三轮才命中
3. 多轮对话完整携带历史，让上一轮的输入输出结束位置单元可被完整匹配

usage 观测字段：`prompt_cache_hit_tokens` 与 `prompt_cache_miss_tokens`（Responses 协议为 `input_tokens_details.cached_tokens`，Anthropic 协议为 `cache_read_input_tokens`，`cache_creation_input_tokens` 恒为 0）。缓存不保证 100% 命中，不用的缓存几个小时到几天自动清空。

## 五、JSON 输出与工具调用

### 1. JSON 强制输出

```python
resp = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {"role": "system", "content": "把用户输入解析为JSON，格式{\"question\":..., \"answer\":...}"},
        {"role": "user", "content": "世界上最长的河流是什么？尼罗河。"},
    ],
    response_format={"type": "json_object"},
)
import json
data = json.loads(resp.choices[0].message.content)
```

三条约束：prompt 中必须出现 `json` 字样并给出格式样例；合理设置 `max_tokens` 防止 JSON 被截断；若输出无法识别为 JSON，API 会把非法内容替换为空格，`content` 可能只剩空白而 `finish_reason` 仍为 `stop`，代码要对空内容做重试兜底。声明联网工具的请求中 `response_format` 只能为 `text`。

### 2. 函数调用

工具定义用 JSON Schema，流程四步：模型返回 `message.tool_calls`；客户端执行函数；以 `role: "tool"` 消息回传结果并携带 `tool_call_id`；模型给出最终回答。

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "查询某地天气",
        "parameters": {
            "type": "object",
            "properties": {"location": {"type": "string", "description": "城市名"}},
            "required": ["location"],
        },
    },
}]

messages = [{"role": "user", "content": "杭州天气怎么样？"}]
message = client.chat.completions.create(
    model="deepseek-flash", messages=messages, tools=tools,
    extra_body={"thinking": {"type": "disabled"}},
).choices[0].message
messages.append(message)                                  # 保留 tool_calls
messages.append({"role": "tool", "tool_call_id": message.tool_calls[0].id, "content": "24℃"})
final = client.chat.completions.create(
    model="deepseek-flash", messages=messages, tools=tools,
    extra_body={"thinking": {"type": "disabled"}},
).choices[0].message
```

思考模式下的工具调用自 V3.2 起支持，但历史轮次的 `reasoning_content` 必须回传（第三章）。Chat Completions 不支持在对话历史中间插入工具调用消息，有此需求改用 Anthropic 或 Responses 协议。

### 3. strict 模式（Beta）

base_url 改为 `https://api.deepseek.com/beta`，每个 function 加 `"strict": true`，服务端校验 Schema 并严格按其生成参数。Schema 支持限制：object 的全部属性必须列入 `required` 且 `additionalProperties` 必须为 `false`；string 支持 `pattern` 与 `format`（email/hostname/ipv4/ipv6/uuid），不支持 minLength/maxLength；array 只支持 `items`；支持 enum、anyOf、`$def`/`$ref` 递归。

## 六、图像理解（仅 deepseek-flash）

支持 JPEG、PNG、GIF、WebP，按文件实际内容判断格式。v4-pro 不支持图片。

### 1. 三种传图方式（Chat Completions）

```python
# 方式一：base64 内联
import base64
b64 = base64.b64encode(open("image.jpg", "rb").read()).decode()
resp = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{"role": "user", "content": [
        {"type": "text", "text": "这张图片里有什么？"},
        {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{b64}"}},
    ]}],
)

# 方式二：外部 URL
{"type": "image_url", "image_url": {"url": "https://example.com/image.jpg", "detail": "low"}}

# 方式三：Files API 引用，或 file_data 内联（file_id 与 file_data 互斥）
{"type": "file", "file_id": "file-api-xxxxxxxx"}
{"type": "file", "file_data": "data:image/jpeg;base64,...", "filename": "image.jpg"}
```

`detail` 可选值：`low` 缩放到 512×512 更省 token；`original` 保留原图；`high` 与 `auto` 目前均等价于 `original`。Anthropic 协议用 `image` 块加 `source`（`type` 为 `base64`/`url`/`file`）；Responses 协议用 `input_image` 块，`image_url` 与 `file_id` 二选一，传 `file_id` 时 `detail` 被忽略。

### 2. 限制

| 限制项 | 数值 |
|---|---|
| 外部 URL 长度 / 下载时限 | 8192 字符 / 60 秒 |
| 请求体大小 | 48 MiB |
| 单图上限：内联与外部 URL / Files API | 32 MiB / 64 MiB |
| 单请求图片数 / 总大小 | 600 张；不含 file_id 共 64 MiB，含 file_id 最高 200 MiB |
| 最大尺寸 | 单边 8192 像素；单请求达到 15 张时降为 4096 像素 |

### 3. 计费

图片按尺寸换算 token，与文本一起计费。入模前自动缩放：小于约 544×544 的放大，大于的缩到约 1300×1300 总像素，因此**每张图最多消耗 1024 个 token**，与文本 token 同价。图片可出现在 user、system、tool 消息中；assistant 消息带图片返回 400。开启内容安全后图片同样过审，未过审的图片会被点名拦截。

## 七、Files API 与文件解析

流程两步：先 `POST /files` 上传（解析在上传过程中完成，返回时 `file_id` 已可用），再在对话消息里用文件块引用。文件归属账号，账号下所有 API Key 共享。

### 1. 上传：三种 purpose

| purpose | 模型得到的内容 | 适用文件 |
|---|---|---|
| user_data | 原样文本，免解析免费 | 图片；txt/md/csv/json/代码文件；XLSX/XLS；EPUB/MOBI 电子书（自动转 Markdown，不支持 AZW3 和带 DRM 的）。原文件不大于 32 MiB，文本内容不大于 8 MiB |
| text_recognition | 只有文字，图表被丢弃 | PDF、Word、PowerPoint，及 PNG/JPEG/WebP/GIF/BMP/TIFF 图片 |
| rich_layout_recognition | 文字加文档内的图（按原位置交给模型，裁出的图占输入 token 并计入图片上限） | 同上 |

规则与限制：`purpose` 表单字段**必须写在 `file` 之前**，顺序错了返回 400；以 user_data 传 PDF/Word/PPT 返回 400；文档类单文件上限 100 MiB、1000 页，上传 120 秒内完成，解析 120 秒内完成；账号并发上传 15 个；每请求最多引用 20 个文档、文字合计不大于 8 MiB；有效期参数 `expires_after[anchor]=created_at` 加 `expires_after[seconds]` 取 3600 到 2592000 秒，不传则永久；账号存储 25 GiB、10000 个文件。解析按页一次性计费（每千页 1.5 元），对话引用时只按输入 token 计费不再收解析费。原始文件与解析结果均不支持下载。

```bash
curl https://api.deepseek.com/files \
  -H "Authorization: Bearer <DeepSeek API Key>" \
  -F purpose="text_recognition" \
  -F file="@report.pdf"
```

响应：`{"id": "file-api-xxxxxxxx", "object": "file", "bytes": 1048576, "created_at": 1762790000, "filename": "report.pdf", "purpose": "text_recognition"}`

### 2. 管理：列出、查询、删除

- `GET /files?after=&limit=1-1000&order=asc|desc&purpose=`，响应含 `data[]`、`first_id`、`last_id`、`has_more`
- `GET /files/{file_id}` 查单个；`DELETE /files/{file_id}` 删除，响应 `{"id": "...", "object": "file", "deleted": true}`
- Anthropic 版端点在 `/anthropic/v1/files`，必须带 `anthropic-beta: files-api-2025-04-14` 头；分页参数为 `after_id`/`before_id`，大小字段叫 `size_bytes`，时间字段叫 `created_at`（RFC 3339），`purpose` 可选默认 user_data

### 3. 对话中引用

```json
// Chat Completions
{"type": "file", "file_id": "file-api-xxxxxxxx"}
// Responses
{"type": "input_file", "file_id": "file-api-xxxxxxxx"}
// Anthropic Messages（需 anthropic-beta 头），也可免上传直接传文本：
{"type": "document", "source": {"type": "file", "file_id": "..."}}
{"type": "document", "source": {"type": "text", "media_type": "text/plain", "data": "文档内容"}}
```

多轮对话中历史引用的文档内容完整保留，超上下文返回 400，不会静默截断文档。text_recognition 与 rich_layout_recognition 上传的文档不能当图片用。

## 八、联网工具（服务端，重点）

联网工具让模型在回答过程中自行决定是否搜索、打开网页、读用户给的链接，客户端不需要执行任何工具。只在 deepseek-flash 上可用，三种协议都支持。声明方式是在 `tools` 里加服务端工具条目：

```json
"tools": [
  {"type": "deepseek_web_search", "name": "deepseek_web_search"},
  {"type": "deepseek_read_url", "name": "deepseek_read_url"}
]
```

Responses 协议条目不带 `name` 字段。`tool_choice` 不能强制指定这两个工具（返回 400）；`tool_choice: "none"` 关闭全部工具包括阅读链接；`required` 按 `auto` 处理。

### 1. 四种行为

| 行为 | 触发条件 | 说明 |
|---|---|---|
| 联网搜索 | 声明 deepseek_web_search，思考关闭 | 一次可发多个查询词（`input.queries`），结果带引用作答 |
| 图片搜索 | 用户消息带图片时声明 deepseek_web_search | `kind: image_search`，每条结果带 `image_url` |
| 深度思考搜索 | 声明 deepseek_web_search 且开启思考 | 多步推理中自主执行约最多 20 次动作：search 搜索、open_page 打开网页、find_in_page 页内查找 |
| 阅读链接 | 声明 deepseek_read_url | 只识别**最后一条 user 消息**中的 URL，去重后最多前 10 个，模型决定读哪些。若同时开了思考且声明了 web_search，则本轮走深度思考搜索，不单独读链接 |

### 2. 响应内容块

- `server_tool_use`：一次服务端工具调用。字段 `id`（`srvtoolu_` 前缀）、`name`、`input.action`（search / open_page / find_in_page / read_link，附带 `queries` 或 `url` 或 `pattern`）、`kind`（search / deep_search / read_link / image_search / deep_image_search）
- `web_search_tool_result`：搜索结果，每条含 `title`、`url`、`encrypted_content`、`page_age`、`snippet`、`site_name`、`site_icon`
- `web_fetch_tool_result`：网页读取结果。网页正文不返回，加密放在 `signature` 中；块里的 `url`、`title`、`data`、`published_at` 仅供展示，改动无效。错误码 `url_not_accessible` 无法读取、`url_not_allowed` 未过安全审核、`unavailable` 服务不可用
- `citations` 引用：text 块可带引用数组，`cited_text` 是截至该引用处的回答文本而非来源原文；回传时引用被忽略
- Chat Completions 中以上信息折叠进 `message.server_tool_calls`（按步分组，含 `reasoning_content`、`calls[]`、`sources`、`signature`、`status`）与 `message.annotations`（`url_citation`）

### 3. 流式事件顺序（以 Anthropic 协议为例）

`message_start` → thinking 块（thinking_delta、signature_delta）→ server_tool_use 块 → 结果块 → （多轮工具动作重复）→ text 块（text_delta、citations_delta）→ `message_delta`（最终 usage 与标题在这里）→ `message_stop`。空闲时服务端发 `: keep-alive` 注释。`message_start` 里的 usage 只是第一步，最终用量以 `message_delta` 为准。

Chat Completions 流式的工具过程走 choice 上与 `delta` 并列的 `server_tool_event` 字段，一个 chunk 最多一个事件；完整的 `server_tool_calls` 与 `annotations` 只在带 `finish_reason` 的最后 chunk 的 `delta` 里发一次。

### 4. 多轮回传规则（重要）

- 每轮完整回传上一轮 assistant 回复，**原样保留 `kind` 与 `signature`**：搜索结果、打开的网页、前轮思考不进入后续上下文，只有阅读链接的网页靠 signature 还原拼回
- 若框架或网关丢弃了 server_tool_calls 字段，请求仍能执行，但已读网页不再进入上下文
- 带工具块的历史发给未声明工具的请求也合法

### 5. 继续生成的限制

用了联网工具的回复不能续写（返回 400），只能重发原请求。普通对话的继续生成：Chat Completions 须走 `/beta/chat/completions` 且最后一条 assistant 消息加 `"prefix": true`；Anthropic 协议以未完成的 assistant 消息结尾即可；Responses 不支持。

### 6. 计费

usage 里 `server_tool_use` 对象给出计费与展示计数：`tool_search` 成功搜索次数、`tool_fetch` 成功抓取次数、`tool_image_search` 图片搜索次数为计费依据，与 Search/Fetch API 同价（每千次 5 元）；`web_search_requests`、`web_fetch_requests` 为展示用尝试次数。规则：搜索按返回结果的调用的查询词条数计；图片搜索每张图 1 次加框选区域每个 1 次；阅读链接按成功抓取数计（含被审核替换为 url_not_allowed 的）；深度思考里重复打开同页、翻页、内容已在搜索结果中的不计；页内查找不计费。失败或无结果不计。

### 7. 常见错误

声明两次同一工具、与其他服务端工具混用、带 `allowed_domains`、强制 tool_choice 均返回 400；命中内容审核返回 400 `Content Exists Risk`。回答开始后出错时 HTTP 已是 200，响应以错误结束并带 usage，已执行的推理搜索照常计费——流式要监听 `error` 事件、`response.failed` 或最后 chunk 的 `error` 字段。

## 九、Chatbot 辅助功能：会话标题、用户元信息、内容安全

### 1. 会话标题

请求加 `"title": {"enabled": true}`，模型顺带生成标题，不额外发请求、不计费。

| 协议 | 非流式取值 | 流式取值 |
|---|---|---|
| Chat Completions | `message.title` | 最后 chunk 的 `delta.title` |
| Responses | 顶层 `title` | 结束事件的 `response.title` |
| Anthropic | 顶层 `title` | `message_delta` 事件的 `delta.title` |

回答结束后响应最多再等标题 5 秒才收尾，所以只在会话**首次请求**开启，拿到标题后不再开。被拒答或出错时可能没有标题，前端要有兜底文案。

### 2. 用户元信息标记 latest_reminder

把当前日期、星期、地点、平台、语言告知模型，等价于网页端的上下文提示，让「今天」「本地天气」类问题可答。格式为一条专用角色消息，必须紧挨在它所属的 user 消息之前：

```json
{"role": "latest_reminder", "content": "2026-11-14,星期六,北京,Web,中文"}
```

五段依次为 date（YYYY-MM-DD）、weekday（用 language 对应语言书写）、location（可空，可含逗号）、platform（App 或 Web）、language（用该语言自身书写，如 `中文`、`English`）。仅 Chat Completions 与 Anthropic Messages 支持，Responses 不支持。建议随历史回传之前各轮的该消息，不回传也能运行但会降低缓存命中。该消息后必须紧跟 user 消息，否则 400；content 必须是字符串，否则 422。消息里的链接不会被阅读。

### 3. 模型内容安全 safety_check

请求加 `"safety_check": {"level": "high"}` 开启基础风控，审核输入与输出。`level` 只能取 `low`（默认行为，等同不传）或 `high`。开启后可与其他参数任意组合；单独使用（不带联网工具）时不联网，且 `tool_choice` 只能为 auto 或 none。

- 输入未过审：请求直接返回 400 `Content Exists Risk`，**输入 token 仍计费**（按缓存命中价）
- 输出未过审：响应以拒答结束。注意连接不会在文本结束时立即关闭，服务端要对完整输出再审一次，审核期间连接保持打开，前端要处理这种延迟
- 拒答标识：Chat Completions 的 `finish_reason: "content_filter"` 且 `content` 为空串；Responses 的 `status: "incomplete"` 加 `incomplete_details.reason: "content_filter"`；Anthropic 的 `stop_reason: "refusal"` 加 `stop_details`
- 已流式下发的文本无法撤回，拒答时应删除已展示内容换成自己的拒答文案；拒答前消耗的 token 照常计费
- 审核消耗的 token 按输出计费，在 `usage` 单列为 `safety_tokens`
- 该参数帮助满足合规要求但不能替代服务提供者自身的内容安全义务；对外提供服务时应开启并自行履行内容审核、大模型登记、AI 标识等义务

## 十、独立工具 API

这一层 API 不经过对话模型，适合在自己的代码里程序化调用，也是构建检索增强、代理工作流的基础。均用 Bearer 鉴权。

### 1. 网页搜索 Search

`POST /v1/tools/search`，请求体 JSON：

| 字段 | 必填 | 默认 | 说明 |
|---|---|---|---|
| query | 是 | — | 搜索词，1 到 128 个 Unicode 字符，支持搜索语法 |
| count | 否 | 10 | 返回条数，1 到 50 |
| ori_question | 否 | — | 触发搜索的用户原始问题，帮助理解意图 |
| localization | 否 | 空串 | 用于本地化结果的 IP 地址 |
| need_content | 否 | false | true 时在 content 中返回网页正文 |

搜索语法：`site:` 限定站点（多个用 `OR` 连接）、`-site:` 排除站点、`-词` 排除关键词、`-"短语"` 排除短语、`"短语"` 精确匹配、`lang:zh,en` 限定语言、`after:2026-01-01`、`before:2026-06-01` 限定时间。可组合。

响应 `results[]` 每条含：`rerank_score`（0 到 3，达到 1.5 为优质）、`title`、`url`、`snippet`（约 100 到 200 字符，适合展示）、`summary`（约 600 到 800 字符，适合喂给模型）、`content`（正文，需 need_content）、`site_name`、`site_icon`、`date`（RFC 3339 UTC）、`authority`（0 到 4 权威度）。

```bash
curl https://api.deepseek.com/v1/tools/search \
  -H "Authorization: Bearer <DeepSeek API Key>" -H "Content-Type: application/json" \
  -d '{"query": "DeepSeek V4 模型 发布", "count": 5, "need_content": true}'
```

### 2. 网页抓取 Fetch

`POST /v1/tools/fetch`，请求体 `{"url": "https://..."}`（不超过 8192 字符，含主机名，不带用户名密码）。响应 `{"title": "...", "content": "Markdown正文"}`。结果受目标站点可用性与访问策略影响。

**搜索与抓取共同规则**：按成功请求次数计费，每千次 5 元，只有 HTTP 200 且有结果才计费；限速为账号级 QPS——搜索 100、抓取 25，分开独立计算，抓取另有目标域名级 QPS 限制；超限 429。搜索暂不支持图片搜索。遇 408、429、5xx 等待后重试，遇 402 先充值，其余 4xx 修改请求前不要重试。

### 3. 文字识别 OCR

`POST /v1/tools/ocr`，multipart 表单两个字段：`purpose`（text_recognition 或 rich_layout_recognition，含义同第七章）与 `file`（PDF、Word、PowerPoint 或 PNG/JPEG/WebP/GIF/BMP/TIFF 图片）。识别不经过对话模型，文件不存入 Files API。响应按页返回：

```json
{
  "id": "ocr-9b2f4c1e-...",
  "object": "ocr.result",
  "page_count": 2,
  "pages": [
    {"index": 0, "text": "...", "finish_reason": "stop"},
    {"index": 1, "text": "...", "finish_reason": "length"}
  ],
  "usage": {"input_tokens": 1536, "output_tokens": 412, "total_tokens": 1948}
}
```

逐页识别的文本保留 `<｜ref｜>`、`<｜box｜>` 定位标记，坐标 `[[x1,y1,x2,y2]]` 按页面宽高归一化到 0 到 1000。计费每千页 1.5 元，按识别成功页数计。限制：单文件 100 MiB、1000 页、上传 120 秒、总时长 180 秒；账号并发 15 个。带密码的文件、超页数、超大小属不可重试错误，须改文件后重传。

### 4. 语音合成 TTS

两种方式。整段合成 `POST /v1/tools/tts`：

```bash
curl https://api.deepseek.com/v1/tools/tts \
  -H "Authorization: Bearer <DeepSeek API Key>" -H "Content-Type: application/json" \
  -d '{"text": "你好，我是 DeepSeek。", "voice_id": "stella"}' \
  --output speech.wav
```

参数：`text` 必填，最多 10000 个计费字符，请求体最大 64 KiB；`voice_id` 取 `stella`（女声，默认）或 `tide`（男声）；`format` 取 `wav`（默认）或 `pcm`（24 kHz、16 位、单声道）；`filter_markdown` 默认 true，朗读前去掉 Markdown 格式。音频边合成边返回，单次最多 30 分钟。

流式合成走 WebSocket `wss://api.deepseek.com/v1/tools/tts?voice_id=stella&format=pcm`，鉴权用 Authorization 头或子协议 `tts, bearer.<API Key>`；逐段发 `{"event": "text", "text": "..."}`，结束后发 `{"event": "finish_text"}`；音频以二进制帧下发，会话以 `{"event": "finish", "code": "success"}` 结束。format 还可取 `opus`（裸 Opus 包，不能直接存成 Ogg）。60 秒没收到文字会话结束。语种自动识别，支持普通话、粤语、英语、日韩、马来、阿拉伯、印尼、泰、越十种。计费每万字符 3 元限时 5 折 1.5 元，汉字算 2 个字符、其余算 1 个。不支持调语速、不支持中断续传。并发上限 50。

### 5. 语音识别 ASR

`POST /v1/tools/asr`，multipart 的 `file` 字段传音频，整段上传，不支持流式：

```bash
curl https://api.deepseek.com/v1/tools/asr \
  -H "Authorization: Bearer <DeepSeek API Key>" \
  -F file="@speech.wav"
```

响应 `{"request_id": "...", "text": "上海今天天气怎么样？", "duration_ms": 3200}`。格式限 16 位 PCM WAV（采样率 8000 到 48000 Hz 的常用档）或 Ogg Opus；双声道只识别左声道；单文件最大 8 MiB；**音频最长 120 秒**，更长的自行切分。语种自动识别，支持中文、粤语、英语、日韩、德法西葡意俄、阿拉伯、印地、印尼、越泰土、马来、菲律宾语、波兰语、匈牙利语共 21 种。计费每小时音频 0.78 元限时 5 折 0.39 元，精确到秒不足 1 秒按 1 秒。并发上限 50。

## 十一、FIM 补全与对话前缀续写（Beta）

两者都要求 base_url 使用 `https://api.deepseek.com/beta`。

### 1. FIM 补全

走 completions 端点（非对话），适合代码中间填充：

```python
client = OpenAI(api_key="<key>", base_url="https://api.deepseek.com/beta")
response = client.completions.create(
    model="deepseek-flash",
    prompt="def fib(a):\n    if a <= 2:\n        return 1\n    ",
    suffix="    return fib(a-1) + fib(a-2)",
    max_tokens=128,
)
print(response.choices[0].text)
```

`prompt` 为前缀、`suffix` 为后缀（可选），占位符由服务端处理不需要手拼。最大补全长度 4K。仅非思考模式支持。可配 VSCode 的 Continue 插件使用。

### 2. 对话前缀续写

最后一条消息必须是 `role: assistant` 且带 `"prefix": true`，模型接着这条前缀续写：

```python
messages = [
    {"role": "user", "content": "Please write quick sort code"},
    {"role": "assistant", "content": "```python\n", "prefix": True},
]
response = client.chat.completions.create(
    model="deepseek-flash", messages=messages, stop=["```"],
)
```

上例用前缀锁定代码块开头、用 stop 序列截断结尾，避免模型的额外解释。用了联网工具或内容安全的请求不能前缀续写（第八章第九章）。

## 十二、错误码与异常处理

| HTTP 状态码 | 场景 | 处理方案 |
|---|---|---|
| 400 | 参数非法；内容审核命中输入（Content Exists Risk）；联网工具误用；JSON 模式与工具混用 | 按各章规则改请求；审核命中会照常计输入费 |
| 401 | API Key 无效或缺失 | 检查密钥与请求头；泄露则控制台销毁重建 |
| 402 | 账号余额不足（工具 API 常见） | 充值后重试 |
| 403 | 抓取被安全策略拒绝 | 换 URL 或放弃该页 |
| 404 | 抓取无可用内容 | 换 URL |
| 408 | 上传过慢、读取请求体超时 | 加大带宽或压缩文件；客户端超时要设为上传加解析时间 |
| 413 | 文件或请求体超限 | 按各章上限压缩或改用 Files API |
| 422 | 请求体字段类型错误（如 latest_reminder 的 content 非字符串）；Anthropic 工具传 `type: "custom"` | 按字段类型修正 |
| 429 | 超并发或超 QPS | 指数退避重试；文件类等并发名额释放 |
| 500 | 服务内部异常；解析结果不完整 | 间隔重试；文件解析失败不计费 |
| 503 | 服务繁忙 | 延时重试 |
| 504 | 解析或识别超时 | 缩小文件后重试 |

错误体为 OpenAI 兼容格式：`{"error": {"code": "...", "message": "...", "param": null, "type": "..."}}`。

三类必须单独处理的「软失败」：

1. **拒答**：HTTP 200，`finish_reason: content_filter` 或 `stop_reason: refusal` 或 `status: incomplete` 加 `content_filter`。已消耗 token 计费
2. **生成中途失败**：HTTP 已 200，流以 error 事件结束并带 usage，已执行部分计费
3. **JSON 空内容**：`content` 为空白但 `finish_reason` 仍可能是 stop，要兜底重试

## 十三、最佳实践

1. 新项目默认 deepseek-flash 加 Chat Completions；复用 Anthropic 生态设 `ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic` 加 `ANTHROPIC_API_KEY` 即可，接 Codex 走 Responses
2. 不需要思考的请求显式关闭思考（省输出 token、降延迟）；需要高难推理用 v4-pro 或 flash 加 max 强度
3. 成本控制三板斧：静态内容前置提高缓存命中（命中价是未命中价的几十分之一）；把可并行的低价值调用放到空闲时段（价格自动减半）；图片搜索、抓取类调用优先判断是否必要（按次计费）
4. 多轮对话完整回传历史；带工具的轮次按规则回传 reasoning_content 与 server_tool_calls（含 signature），否则 400 或上下文丢失
5. 对外提供服务开启 `safety_check: {"level": "high"}` 并自行履行内容安全义务；前端处理拒答三态
6. 文件场景：纯文本表格电子书走 user_data 免费上传；只要文字走 text_recognition；要看文档里的图表走 rich_layout_recognition。大图与复用图走 Files API 而非 base64 内联
7. 让模型自主搜索用联网工具，自己控制检索用 Search 加 Fetch API；给模型的搜索结果用 `summary` 字段，前端展示用 `snippet`
8. 流式实现要处理：无 `[DONE]` 的两种协议（Responses、Anthropic 以完成事件收尾）、keep-alive 注释行、工具事件、拒答、中途 error 事件
9. 生产环境对 429 与 5xx 做指数退避重试；对 402 做余额告警
10. 会话标题只在首轮开启；latest_reminder 随历史回传以保缓存命中

## 附录：官方文档页索引

| 主题 | 地址 |
|---|---|
| 文档站首页 | https://api-docs.deepseek.com/zh-cn/ |
| 构建 Chatbot 总览 | https://api-docs.deepseek.com/zh-cn/guides/build_a_chatbot |
| 联网工具 | https://api-docs.deepseek.com/zh-cn/guides/web_tools |
| 文件解析 | https://api-docs.deepseek.com/zh-cn/guides/document_parsing |
| Files API | https://api-docs.deepseek.com/zh-cn/guides/files_api |
| 图像理解 | https://api-docs.deepseek.com/zh-cn/guides/vision |
| 会话标题 | https://api-docs.deepseek.com/zh-cn/guides/conversation_title |
| 用户元信息标记 | https://api-docs.deepseek.com/zh-cn/guides/latest_reminder |
| 模型内容安全 | https://api-docs.deepseek.com/zh-cn/guides/safety |
| 网页搜索与抓取 | https://api-docs.deepseek.com/zh-cn/guides/search |
| OCR | https://api-docs.deepseek.com/zh-cn/guides/ocr |
| 语音合成 | https://api-docs.deepseek.com/zh-cn/guides/tts |
| 语音识别 | https://api-docs.deepseek.com/zh-cn/guides/asr |
| Responses API | https://api-docs.deepseek.com/zh-cn/guides/responses_api |
| Anthropic API | https://api-docs.deepseek.com/zh-cn/guides/anthropic_api |
| 思考模式 | https://api-docs.deepseek.com/zh-cn/guides/thinking_mode |
| 多轮对话 | https://api-docs.deepseek.com/zh-cn/guides/multi_round_chat |
| JSON Output | https://api-docs.deepseek.com/zh-cn/guides/json_mode |
| Tool Calls | https://api-docs.deepseek.com/zh-cn/guides/tool_calls |
| 对话前缀续写 | https://api-docs.deepseek.com/zh-cn/guides/chat_prefix_completion |
| FIM 补全 | https://api-docs.deepseek.com/zh-cn/guides/fim_completion |
| 上下文硬盘缓存 | https://api-docs.deepseek.com/zh-cn/guides/kv_cache |
| 模型与价格 | https://api-docs.deepseek.com/zh-cn/quick_start/pricing |
| V4.1-Flash 发布公告 | https://api-docs.deepseek.com/news/news261017/ |
