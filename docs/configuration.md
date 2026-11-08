# Configuration

On first run the app creates `~/.config/qwen-desktop/config.json`.

!!! tip "Security First"
    This file is automatically chmod 600 (owner-only) to protect your API keys.

| Key | Default | Description |
|---|---|---|
| backend | ollama | ollama, dashscope, or kimi |
| system_prompt | You are Qwen... | system instructions |
| num_ctx | 2048 | context window (tokens) |
| max_history_messages | 24 | past messages sent as context |
| ollama_url | http://127.0.0.1:11434 | local Ollama server |
| ollama_model | qwen2.5:1.5b | text model |
| ollama_vision_model | qwen2.5vl:3b | vision model for screenshots |
| ollama_threads | 2 | CPU threads (lower = cooler) |
| kimi_base_url | https://api.moonshot.ai/v1 | Moonshot endpoint |

## Backends

The app supports three AI backends. Select one from the header dropdown or edit `config.json`.

### 1. Ollama (Local, Offline)

Runs models on your own machine. Best for privacy and older hardware with thread limiting.

| Key | Default | Description |
|---|---|---|
| `ollama_url` | `http://127.0.0.1:11434` | Local Ollama server URL |
| `ollama_model` | `qwen2.5:1.5b` | Text generation model |
| `ollama_vision_model` | `qwen2.5vl:3b` | Vision model for screenshots |
| `ollama_threads` | `2` | CPU threads (lower = cooler) |

Install Ollama from [ollama.com](https://ollama.com/) and pull a model:

    ollama pull qwen2.5:1.5b
    ollama pull qwen2.5vl:3b

### 2. DashScope (Qwen Cloud)

Alibaba's official Qwen API. Fast inference, no local GPU needed.

| Key | Description |
|---|---|
| `dashscope_api_key` | Your DashScope API key ([get one here](https://dashscope.aliyun.com/)) |
| `dashscope_model` | Model ID (e.g., `qwen-max`, `qwen-plus`) |

### 3. Kimi (Moonshot AI)

Moonshot AI's Kimi models via their OpenAI-compatible API.

| Key | Default | Description |
|---|---|---|
| `kimi_api_key` | *(required)* | Your Moonshot API key ([get one here](https://platform.moonshot.cn/)) |
| `kimi_model` | `kimi-k3` | Text generation model |
| `kimi_vision_model` | `kimi-k2.5` | Vision model for screenshots |
| `kimi_base_url` | `https://api.moonshot.ai/v1` | API endpoint |

!!! tip "Switching Backends"
    Use the dropdown in the header bar (next to the project title) to switch between Ollama, DashScope, and Kimi without editing config files. The change takes effect immediately.
