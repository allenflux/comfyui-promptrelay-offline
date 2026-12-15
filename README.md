# PromptRelay

简体中文 · [English](README.en.md)

## 简介

在一条全局提示词上叠加分时段的局部描述，控制视频中不同阶段的动作与场景。

**主要功能**

- 全局场景描述与分段提示词可同时生效
- 支持时间轴编辑和显式片段长度
- 可配置时间单位、帧率和总帧数上限

<a name="catalog"></a>

[查看全部 5 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按时间轴切换人物动作</summary>

用全局提示词交代整段视频的环境，再为不同时段写入人物动作或镜头变化。拖动时间轴上的片段边界，可以调整每段描述的生效时长。

相关节点　[Prompt Relay Encode (Timeline)](docs-cn/ports-01.md#node-4)

![按时间轴切换人物动作](docs-cn/art/workflow.svg)

![Prompt Relay Encode (Timeline) 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>按区间分配提示词权重</summary>

按 `river [0-10]` 和 `forest [10-40]` 的区间长度计算权重，关闭按词元数归一化。

示例节点　[Prompt Relay Smart Encode Test](docs-cn/ports-01.md#node-5)

![按区间分配提示词权重](docs-cn/art/node-005.svg)

</details>

<details>
<summary>在时间轴上编排分段提示词</summary>

![在时间轴上编排分段提示词](assets/timeline_node.png)

</details>

<details>
<summary>按场景或帧区间切换提示词</summary>

![按场景或帧区间切换提示词](assets/smart_nodes.png)

</details>

## ComfyUI 工作流

[按区间分配提示词权重 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/153-relay-segment-span.json)

预览文本应包含 `Segment 2: text='forest', base_weight=30`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-promptrelay-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Prompt Relay Encode (Timeline)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-promptrelay-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-PromptRelay](https://github.com/kijai/ComfyUI-PromptRelay.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
