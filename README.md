# Updream 通用 OpenAI 兼容图片插件

**Updream OpenAI-Compatible Image Plugin** · v1.0.0

一个通用的 Updream 图像生成供应商插件，可接入**任何提供 OpenAI 兼容 Images 接口的第三方平台**。

A universal image-generation provider plugin for [Updream](https://www.updream.cn) that talks to any third-party platform exposing an OpenAI-compatible Images API.

- 源码：本仓库
- 安装包：[Releases](https://github.com/hellojint/updream-openai-compatible-plugin/releases) → `updream-openai-compatible-v1.updplugin`
- 许可证：[MIT](LICENSE)

---

## 作用

Updream 内置了若干供应商，本插件补上**通用的一类**：只要你的第三方平台说的是 OpenAI Images 协议，就能接进来。

```
POST {base_url}/images/generations
Authorization: Bearer <API_KEY>
Content-Type: application/json

{"model": "...", "prompt": "...", "size": "1024x1024", "n": 1}
```

## 适用 / 不适用

**适用**——你的上游满足以下全部条件：

- Base URL 形如 `https://api.example.com/v1`
- 接口路径是 `/images/generations`
- 鉴权方式是 `Authorization: Bearer <API_KEY>`
- 请求体接受 `model` / `prompt` / `size` / `n`

**不适用**——遇到以下情况请换别的方案：

| 上游形态 | 应该用什么 |
| --- | --- |
| 只有 `/v1/responses` 文生图 | Updream 内置的 **OpenAI Responses API** |
| 只有 `/v1/chat/completions` 文生图 | Updream 内置的 **OpenAI Chat Completions** |
| Google Gemini 原生 `generateContent` | Gemini 专用插件 |
| 异步轮询式的视频接口 | 不是图像插件该管的事 |

## 安装

1. 打开 Updream 桌面端，点「导入插件」。
2. 选择 `updream-openai-compatible-v1.updplugin`。
3. 审核 `plugin.py` 后确认安装。
4. 点「添加 Key」。
5. 供应商协议选「**通用 OpenAI 兼容图片**」。

## 需要填写

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| API-Key | 是 | 第三方平台的 Key。运行时读取，本仓库不含任何密钥。 |
| API 地址 | 是 | 如 `https://api.example.com/v1`。默认 `https://api.openai.com/v1`。 |
| 模型 | 是 | 填对方支持的图像模型名，如 `gpt-image-1`、`flux-1-kontext-pro`、`nano-banana`。 |
| Endpoint ID | 否 | 若填写，会**覆盖**「模型」字段作为最终 `model` 值。通常留空。 |

## 尺寸映射

Updream 的「清晰度 + 比例」会被自动换算成具体的 `size` 字符串：

| 清晰度 | 1:1 | 16:9 | 9:16 | 4:3 | 3:4 |
| --- | --- | --- | --- | --- | --- |
| 1K | 1024x1024 | 1280x720 | 720x1280 | 1024x768 | 768x1024 |
| 2K | 2048x2048 | 2048x1152 | 1152x2048 | 2048x1536 | 1536x2048 |

如果在 `extra.size` 里硬写了一个值，则以硬写的为准，不走上面这张表。

## 高级参数（`config.extra`）

| 键 | 作用 |
| --- | --- |
| `n` | 生成张数，自动限制在 1–4 之间。默认 `1`。 |
| `quality` | 原样透传，如 `high`。 |
| `style` | 原样透传，如 `vivid`。 |
| `background` | 如 `transparent`。 |
| `moderation` | 如 `low`。 |
| `output_format` | `b64_json`（默认）或 `url`。 |
| `endpoint_path` | 默认 `/images/generations`，非标准路径时改这里。 |
| `size` | 硬覆盖上面算出来的尺寸。 |
| `default_model` / `default_size` / `default_aspect_ratio` | Updream 没给值时的兜底。 |
| `passthrough` | 任意字典，合并进请求体，用于传供应商私有字段。不会覆盖已设过的字段。 |

## 常见模型的参数差异（以 API易 为例）

本插件面向标准 OpenAI Images 协议，但不同上游模型的参数约定并不一致。以下是在 API易 实测中遇到的三处典型差异，都可以通过 `config.extra` 绕过，**无需修改插件代码**：

| 现象 | 涉及模型 | 原因 | 配置 `extra` 写法 |
| --- | --- | --- | --- |
| 报 400 `Invalid parameters: response_format` | MAI-Image 2.6 / 2.7 系列 | 模型只返回 `b64_json`，不接受 `response_format` 参数（传了也 400） | `{"output_format": "raw"}`（非 `b64_json`/`url` 即不发送该字段） |
| 画布选了 16:9 却出 1024×1024 方图 | MAI-Image 2.6 / 2.7 系列 | 文生图接口**忽略 `size`**，只用 `width` + `height` 控制尺寸 | `{"passthrough": {"width": 1536, "height": 864}}` |
| 报 400 `image size must be at least ... pixels` | Seedream 5.0 等有最小像素门槛的模型 | 插件 1K/2K 默认映射的部分比例低于模型最小面积要求 | `{"size": "2880x1620"}`（硬覆盖到合规尺寸） |

**MAI-Image 完整示例**（同时解决上面两处，`width`/`height` 为固定值，不随画布比例自动变化；换画幅需手动改这两个数）：

```json
{"output_format": "raw", "passthrough": {"width": 1536, "height": 864}}
```

MAI 尺寸约束：每维 ≥ 768、取 16 的倍数；2.6 系列面积 ≤ 1536×1536（2,359,296），2.7 系列 ≤ 2048×2048（4,194,304）。

**提示**：尺寸由 API 参数决定，不写在提示词里；`passthrough` 只能**新增** body 里没有的字段（如 `width`/`height`），不能覆盖已存在的 `size`，要改 `size` 请用 `extra.size`。

---

## 支持的返回格式

插件对上游返回相当宽容，以下形态都能识别：

- `data[].url` —— 远程图片地址
- `data[].b64_json` —— Base64 数据
- `data[].b64` —— 非标准的 Base64 字段
- `data[].image` —— 字符串，原始 Base64 或完整的 `data:` URI
- 顶层 `url` / `b64_json` —— 单图返回的情况

图片类型从 Base64 前缀嗅探（`/9j/` → JPEG，`UklGR` → WebP，其余按 PNG）。顶层若有 `usage` 字段会一并转发。

## 安全说明

**本插件不含任何凭据。** API Key 由 Updream 自己保存，运行时才读取：

```python
api_key = (cfg.get('api_key') or '').strip()
```

请不要把真实 Key 写进代码、README 或 Issue。如果你 fork 了本项目，也请保持这一点。

## 自己重新打包

`.updplugin` 本质就是一个 ZIP。先改 `manifest.json` 里的 `version`，再执行：

```bash
zip -r updream-openai-compatible-v1.updplugin plugin.py manifest.json README.md
```

ZIP 根目录必须直接包含 `plugin.py`，与 manifest 的 `entry` 字段一致。

---

## English

### What it does

Updream ships a few built-in providers. This plugin adds a **generic one**, so you can point it at any gateway, aggregator or self-hosted service that speaks the OpenAI Images protocol (`POST {base_url}/images/generations`, `Authorization: Bearer <API_KEY>`).

### When NOT to use it

| Upstream shape | Use instead |
| --- | --- |
| Only `/v1/responses` text-to-image | Updream built-in **OpenAI Responses API** |
| Only `/v1/chat/completions` text-to-image | Updream built-in **OpenAI Chat Completions** |
| Google Gemini native `generateContent` | A Gemini-native plugin |
| Asynchronous video / task-polling API | Not an image plugin |

### Install

1. Open the Updream desktop app.
2. Click **导入插件 / Import plugin**.
3. Select `updream-openai-compatible-v1.updplugin`.
4. Review `plugin.py`, then confirm the install.
5. Click **添加 Key / Add Key**.
6. Choose the provider protocol **通用 OpenAI 兼容图片**.

### Configuration

| Field | Required | Notes |
| --- | --- | --- |
| API-Key | yes | Your third-party key. Read at runtime, never stored in this repo. |
| Base URL | yes | e.g. `https://api.example.com/v1`. Defaults to `https://api.openai.com/v1`. |
| Model | yes | The image model name your upstream accepts, e.g. `gpt-image-1`, `flux-1-kontext-pro`. |
| Endpoint ID | no | If set, it **overrides** the Model field as the final `model` value. Usually leave empty. |

### Size mapping

| Tier | 1:1 | 16:9 | 9:16 | 4:3 | 3:4 |
| --- | --- | --- | --- | --- | --- |
| 1K | 1024x1024 | 1280x720 | 720x1280 | 1024x768 | 768x1024 |
| 2K | 2048x2048 | 2048x1152 | 1152x2048 | 2048x1536 | 1536x2048 |

An upstream-specific `extra.size` value, if provided, takes precedence.

### Advanced options (`config.extra`)

`n` (1–4) · `quality` · `style` · `background` · `moderation` · `output_format` (`b64_json` or `url`) · `endpoint_path` · `size` · `default_model` / `default_size` / `default_aspect_ratio` · `passthrough` (arbitrary dict merged into the request body; never overwrites an already-set field).

### Supported response shapes

`data[].url`, `data[].b64_json`, `data[].b64`, `data[].image`, or a top-level `url` / `b64_json`. MIME is sniffed from the base64 prefix (`/9j/` → JPEG, `UklGR` → WebP, otherwise PNG). Top-level `usage` is forwarded when present.

### Security

This plugin contains **no credentials**. It reads the API key from Updream's own configuration store at run time (`cfg.get('api_key')`). Never commit a real key to this repository, to an issue, or to the README.

### Packaging a release

```bash
zip -r updream-openai-compatible-v1.updplugin plugin.py manifest.json README.md
```

Update `version` in `manifest.json` first. The ZIP must contain `plugin.py` at the root, matching `entry` in the manifest.

---

## Credits

Based on the OpenAI image-provider example in the official Updream plugin development guide.
