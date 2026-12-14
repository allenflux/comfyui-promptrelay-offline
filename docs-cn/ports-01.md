# ComfyUI-PromptRelay · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Prompt Relay Advanced Options](#node-1) | `PromptRelayAdvancedOptions` | 5 / 0 | `RELAY_OPTIONS` |
| [Prompt Relay Encode](#node-2) | `PromptRelayEncode` | 7 / 1 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Encode (Smart)](#node-3) | `PromptRelaySmartEncode` | 7 / 0 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Encode (Timeline)](#node-4) | `PromptRelayEncodeTimeline` | 9 / 3 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Smart Encode Test](#node-5) | `PromptRelaySmartEncodeTest` | 2 / 1 | `STRING` |

<a name="node-1"></a>

### Prompt Relay Advanced Options

工作流标识 `PromptRelayAdvancedOptions`　·　菜单 `conditioning/prompt_relay`

```mermaid
flowchart LR
    N["Prompt Relay Advanced Options"]
    A["video_strength · FLOAT<br/>video_window_scale · FLOAT<br/>audio_epsilon · FLOAT<br/>audio_strength · FLOAT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["relay_options · RELAY_OPTIONS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `video_window_scale` | `FLOAT` | 0.0 ～ 4.0 |
| 必填 | `audio_epsilon` | `FLOAT` | 0.0 ～ 0.99 |
| 必填 | `audio_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `audio_window_scale` | `FLOAT` | 0.0 ～ 4.0 |
| 输出 1 | `relay_options` | `RELAY_OPTIONS` | — |

<a name="node-2"></a>

### Prompt Relay Encode

工作流标识 `PromptRelayEncode`　·　菜单 `conditioning/prompt_relay`

```mermaid
flowchart LR
    N["Prompt Relay Encode"]
    A["model · MODEL<br/>clip · CLIP<br/>latent · LATENT<br/>global_prompt · STRING<br/>另有 3 项"] -->|必填| N
    B["relay_options · RELAY_OPTIONS"] -->|可选| N
    N -->|输出| Z["model · MODEL<br/>positive · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `global_prompt` | `STRING` | 文本 |
| 必填 | `local_prompts` | `STRING` | 文本 |
| 必填 | `segment_lengths` | `STRING` | 文本 |
| 必填 | `epsilon` | `FLOAT` | 1e-06 ～ 0.99 |
| 可选 | `relay_options` | `RELAY_OPTIONS` | — |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |

<a name="node-3"></a>

### Prompt Relay Encode (Smart)

工作流标识 `PromptRelaySmartEncode`　·　菜单 `conditioning/prompt_relay`

```mermaid
flowchart LR
    N["Prompt Relay Encode (Smart)"]
    A["model · MODEL<br/>clip · CLIP<br/>latent · LATENT<br/>global_prompt · STRING<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["model · MODEL<br/>positive · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `global_prompt` | `STRING` | 文本 |
| 必填 | `smart_prompt` | `STRING` | 文本 |
| 必填 | `normalize_by_tokens` | `BOOLEAN` | 布尔值 |
| 必填 | `epsilon` | `FLOAT` | 1e-06 ～ 0.99 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |

<a name="node-4"></a>

### Prompt Relay Encode (Timeline)

工作流标识 `PromptRelayEncodeTimeline`　·　菜单 `conditioning/prompt_relay`

```mermaid
flowchart LR
    N["Prompt Relay Encode (Timeline)"]
    A["model · MODEL<br/>clip · CLIP<br/>latent · LATENT<br/>global_prompt · STRING<br/>另有 5 项"] -->|必填| N
    B["fps · FLOAT<br/>time_units · COMBO<br/>relay_options · RELAY_OPTIONS"] -->|可选| N
    N -->|输出| Z["model · MODEL<br/>positive · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `global_prompt` | `STRING` | 文本 |
| 必填 | `max_frames` | `INT` | 1 ～ 10000 |
| 必填 | `timeline_data` | `STRING` | 文本 |
| 必填 | `local_prompts` | `STRING` | 文本 |
| 必填 | `segment_lengths` | `STRING` | 文本 |
| 必填 | `epsilon` | `FLOAT` | 1e-06 ～ 0.99 |
| 可选 | `fps` | `FLOAT` | 0.1 ～ 240.0 |
| 可选 | `time_units` | `COMBO` | 下拉选项 |
| 可选 | `relay_options` | `RELAY_OPTIONS` | — |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |

<a name="node-5"></a>

### Prompt Relay Smart Encode Test

工作流标识 `PromptRelaySmartEncodeTest`　·　菜单 `conditioning/prompt_relay`

```mermaid
flowchart LR
    N["Prompt Relay Smart Encode Test"]
    A["smart_prompt · STRING<br/>normalize_by_tokens · BOOLEAN"] -->|必填| N
    B["clip · CLIP"] -->|可选| N
    N -->|输出| Z["parsed_output · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `smart_prompt` | `STRING` | 文本 |
| 必填 | `normalize_by_tokens` | `BOOLEAN` | 布尔值 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 输出 1 | `parsed_output` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
