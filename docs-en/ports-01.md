# PromptRelay · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Prompt Relay Advanced Options](#node-1) | `PromptRelayAdvancedOptions` | 5 / 0 | `RELAY_OPTIONS` |
| [Prompt Relay Encode](#node-2) | `PromptRelayEncode` | 7 / 1 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Encode (Smart)](#node-3) | `PromptRelaySmartEncode` | 7 / 0 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Encode (Timeline)](#node-4) | `PromptRelayEncodeTimeline` | 9 / 3 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Smart Encode Test](#node-5) | `PromptRelaySmartEncodeTest` | 2 / 1 | `STRING` |

<a name="node-1"></a>

### Prompt Relay Advanced Options

Workflow ID `PromptRelayAdvancedOptions` · Menu `conditioning/prompt_relay`

![Prompt Relay Advanced Options · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `video_window_scale` | `FLOAT` | 0.0 to 4.0 |
| Required | `audio_epsilon` | `FLOAT` | 0.0 to 0.99 |
| Required | `audio_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `audio_window_scale` | `FLOAT` | 0.0 to 4.0 |
| Output 1 | `relay_options` | `RELAY_OPTIONS` | — |

<a name="node-2"></a>

### Prompt Relay Encode

Workflow ID `PromptRelayEncode` · Menu `conditioning/prompt_relay`

![Prompt Relay Encode · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `global_prompt` | `STRING` | Text |
| Required | `local_prompts` | `STRING` | Text |
| Required | `segment_lengths` | `STRING` | Text |
| Required | `epsilon` | `FLOAT` | 1e-06 to 0.99 |
| Optional | `relay_options` | `RELAY_OPTIONS` | — |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |

<a name="node-3"></a>

### Prompt Relay Encode (Smart)

Workflow ID `PromptRelaySmartEncode` · Menu `conditioning/prompt_relay`

![Prompt Relay Encode (Smart) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `global_prompt` | `STRING` | Text |
| Required | `smart_prompt` | `STRING` | Text |
| Required | `normalize_by_tokens` | `BOOLEAN` | Boolean |
| Required | `epsilon` | `FLOAT` | 1e-06 to 0.99 |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |

<a name="node-4"></a>

### Prompt Relay Encode (Timeline)

Workflow ID `PromptRelayEncodeTimeline` · Menu `conditioning/prompt_relay`

![Prompt Relay Encode (Timeline) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `global_prompt` | `STRING` | Text |
| Required | `max_frames` | `INT` | 1 to 10000 |
| Required | `timeline_data` | `STRING` | Text |
| Required | `local_prompts` | `STRING` | Text |
| Required | `segment_lengths` | `STRING` | Text |
| Required | `epsilon` | `FLOAT` | 1e-06 to 0.99 |
| Optional | `fps` | `FLOAT` | 0.1 to 240.0 |
| Optional | `time_units` | `COMBO` | Dropdown |
| Optional | `relay_options` | `RELAY_OPTIONS` | — |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |

<a name="node-5"></a>

### Prompt Relay Smart Encode Test

Workflow ID `PromptRelaySmartEncodeTest` · Menu `conditioning/prompt_relay`

![Prompt Relay Smart Encode Test · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `smart_prompt` | `STRING` | Text |
| Required | `normalize_by_tokens` | `BOOLEAN` | Boolean |
| Optional | `clip` | `CLIP` | Text encoder |
| Output 1 | `parsed_output` | `STRING` | Text |

[Node index](nodes.md)
