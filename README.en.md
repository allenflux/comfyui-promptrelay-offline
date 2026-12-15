# PromptRelay

[简体中文](README.md) · English

## About

Keep a global scene description while scheduling local prompts for individual moments in a video. Drag timeline segments to adjust their duration.

**Features**

- Combine a global description with prompts for individual segments
- Edit the timeline or specify segment lengths directly
- Set time units, frame rate, and the frame limit

<a name="catalog"></a>

[Browse all 5 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Schedule character actions on a timeline</summary>

1. Describe the overall scene.
2. Add actions for each interval.
3. Adjust segment lengths on the timeline.
4. Output the model and positive conditioning.

Nodes · [Prompt Relay Encode (Timeline)](docs-en/ports-01.md#node-4)

![Schedule character actions on a timeline (Chinese diagram)](docs-cn/art/workflow.svg)

![Prompt Relay Encode (Timeline) wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Weight prompts by span</summary>

The spans `river [0-10]` and `forest [10-40]` determine prompt weights with token normalization disabled.

Example node · [Prompt Relay Smart Encode Test](docs-en/ports-01.md#node-5)

![Weight prompts by span](docs-cn/art/node-005.svg)

</details>

<details>
<summary>Arrange prompt segments on a timeline</summary>

![Arrange prompt segments on a timeline](assets/timeline_node.png)

</details>

<details>
<summary>Switch prompts by scene or frame range</summary>

![Switch prompts by scene or frame range](assets/smart_nodes.png)

</details>

## ComfyUI workflow

[Weight prompts by span · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/153-relay-segment-span.json)

The preview should contain `Segment 2: text='forest', base_weight=30`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-promptrelay-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Prompt Relay Encode (Timeline)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
