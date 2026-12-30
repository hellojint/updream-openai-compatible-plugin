# Updream 通用 OpenAI 兼容图片插件

**Updream OpenAI-Compatible Image Plugin** · v1.0.0

一个通用的 Updream 图像生成供应商插件，可接入**任何提供 OpenAI 兼容 Images 接口的第三方平台**。

A universal image-generation provider plugin for [Updream](https://www.updream.cn) that talks to any third-party platform exposing an OpenAI-compatible Images API.

**[下载安装包 / Download v1.0.0](https://github.com/hellojint/updream-openai-compatible-plugin/releases/download/v1.0.0/updream-openai-compatible-v1.updplugin)** · [全部版本 / Releases](https://github.com/hellojint/updream-openai-compatible-plugin/releases) · [English](#english) · [MIT](LICENSE)

APIYI：[中文接入教程](https://docs.apiyi.com/scenarios/ecosystem/updream-desktop-plugin) · [English setup guide](https://docs.apiyi.com/en/scenarios/ecosystem/updream-desktop-plugin)

已安装 v1.0.0 的用户无需重装。本次只更新使用说明，安装包内的 README 为首发版本，请以本页为准。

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

1. [下载 updream-openai-compatible-v1.updplugin](https://github.com/hellojint/updream-openai-compatible-plugin/releases/download/v1.0.0/updream-openai-compatible-v1.updplugin)，或在 [Releases](https://github.com/hellojint/updream-openai-compatible-plugin/releases) 的 **Assets** 中选择该文件。无需解压，不要下载 **Source code** 源码压缩包。
2. 在最新版 Updream 桌面端打开「插件」→「安装插件」，选择下载的 `.updplugin` 文件，审核 `plugin.py` 后确认安装。
3. 打开「API 配置」→「新增配置」，Provider 选择「通用 OpenAI 兼容图片」，生成类型选择「生成图片」。
4. 填写 API 地址、API Key 和模型信息。使用 APIYI 时，API 地址填 `https://api.apiyi.com/v1`，Endpoint ID 填目标模型的 API 模型 ID。插件默认追加 `/images/generations`，无需重复填写。

## 需要填写

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| API-Key | 是 | 第三方平台的 Key。运行时读取，本仓库不含任何密钥。 |
| API 地址 | 是 | 如 `https://api.example.com/v1`。默认 `https://api.openai.com/v1`。 |
| 模型 | 是 | 填对方支持的图像模型名，如 `gpt-image-1`、`flux-1-kontext-pro`、`nano-banana`。 |
| Endpoint ID | 视客户端而定 | 插件优先使用 Endpoint ID，其次使用「模型」字段。按 APIYI 教程配置时请填写 Endpoint ID。 |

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
| `output_format` | `b64_json`（默认）或 `url`；设为 `raw` 时插件不自动发送 `response_format`。 |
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
| 报 400 `image size must be at least 3686400 pixels` | `seedream-5-0-260128` | 2K 的 16:9 默认尺寸 `2048x1152` 低于 3,686,400 像素下限 | `{"size":"2560x1440"}`（保留 16:9；Flash 和 Pro 请按各自规格配置） |

**MAI-Image 完整示例**（同时解决上面两处，`width`/`height` 为固定值，不随画布比例自动变化；换画幅需手动改这两个数）：

```json
{"output_format": "raw", "passthrough": {"width": 1536, "height": 864}}
```

MAI-Image 宽高均不得低于 768 像素。建议使用 16 的倍数，否则会向下取整（如 1023 → 1008）。总像素上限：2.6 系列为 2,359,296，2.7 系列为 4,194,304。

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

**[Download v1.0.0](https://github.com/hellojint/updream-openai-compatible-plugin/releases/download/v1.0.0/updream-openai-compatible-v1.updplugin)** · [All releases](https://github.com/hellojint/updream-openai-compatible-plugin/releases) · [APIYI setup guide](https://docs.apiyi.com/en/scenarios/ecosystem/updream-desktop-plugin)

Already using v1.0.0? No reinstall is needed. This update only changes the documentation. The bundled README is the original version; use this page for current instructions.

1. Download `updream-openai-compatible-v1.updplugin` from **Assets**. Do not extract it or select a **Source code** archive.
2. In the latest Updream Desktop, open **Plugins → Install plugin**. Select the `.updplugin` file, review `plugin.py`, and confirm.
3. Open **API Configuration → Add configuration**. Choose **通用 OpenAI 兼容图片** as the Provider and select **Image generation**.
4. Enter your API address, API key, and model details. For APIYI, enter `https://api.apiyi.com/v1` and set **Endpoint ID** to the model's API ID. The plugin appends `/images/generations` by default.

### Configuration

| Field | Required | Notes |
| --- | --- | --- |
| API-Key | yes | Your third-party key. Read at runtime, never stored in this repo. |
| Base URL | yes | e.g. `https://api.example.com/v1`. Defaults to `https://api.openai.com/v1`. |
| Model | yes | The image model name your upstream accepts, e.g. `gpt-image-1`, `flux-1-kontext-pro`. |
| Endpoint ID | Depends on the client | Takes priority over Model. Enter the API model ID when following the APIYI setup guide. |

### Size mapping

| Tier | 1:1 | 16:9 | 9:16 | 4:3 | 3:4 |
| --- | --- | --- | --- | --- | --- |
| 1K | 1024x1024 | 1280x720 | 720x1280 | 1024x768 | 768x1024 |
| 2K | 2048x2048 | 2048x1152 | 1152x2048 | 2048x1536 | 1536x2048 |

An upstream-specific `extra.size` value, if provided, takes precedence.

### Advanced options (`config.extra`)

`n` (1–4) · `quality` · `style` · `background` · `moderation` · `output_format` (`b64_json` or `url`) · `endpoint_path` · `size` · `default_model` / `default_size` / `default_aspect_ratio` · `passthrough` (arbitrary dict merged into the request body; never overwrites an already-set field).

### Model-specific settings for APIYI

Merge these examples into the model's `config.extra` object. No code changes are needed.

**MAI-Image 2.6 and 2.7:** These models return `b64_json` and reject `response_format` with HTTP 400. Set `output_format` to `raw` so the plugin omits that field. The text-to-image endpoint ignores `size`. To avoid a square image on a 16:9 canvas, supply both dimensions:

```json
{"output_format": "raw", "passthrough": {"width": 1536, "height": 864}}
```

These dimensions are fixed. Update them manually when changing aspect ratios. Each must be at least 768 pixels. Values are rounded down to multiples of 16 (e.g. 1023 → 1008). The total pixel limit is 2,359,296 for 2.6 and 4,194,304 for 2.7.

**Seedream 5.0 (`seedream-5-0-260128`):** The 2K 16:9 default (`2048x1152`) falls below the 3,686,400-pixel minimum. To keep the same aspect ratio, override `size` directly, not via `passthrough`. Check Flash and Pro limits separately.

```json
{"size": "2560x1440"}
```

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
