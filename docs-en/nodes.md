# PromptRelay · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### conditioning/prompt_relay

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Prompt Relay Advanced Options](ports-01.md#node-1) | `PromptRelayAdvancedOptions` | 5 / 0 | `RELAY_OPTIONS` |
| [Prompt Relay Encode](ports-01.md#node-2) | `PromptRelayEncode` | 7 / 1 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Encode (Smart)](ports-01.md#node-3) | `PromptRelaySmartEncode` | 7 / 0 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Encode (Timeline)](ports-01.md#node-4) | `PromptRelayEncodeTimeline` | 9 / 3 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Smart Encode Test](ports-01.md#node-5) | `PromptRelaySmartEncodeTest` | 2 / 1 | `STRING` |
