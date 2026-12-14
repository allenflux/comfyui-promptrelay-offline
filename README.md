# PromptRelay

在一条全局提示词上叠加分时段的局部描述，控制视频中不同阶段的动作与场景。可拖动时间轴编辑片段，也可先检查带时间标记的文本如何分段。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/153-relay-segment-span.json)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["编写全片场景描述"] --> B["为各时段补充动作"] --> C["调整时间轴片段长度"] --> D["输出模型与正向条件"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.3**　·　**5** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-promptrelay-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Prompt Relay Advanced Options**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Prompt Relay Advanced Options](docs-cn/ports-01.md#node-1) | `PromptRelayAdvancedOptions` | 5 / 0 | `RELAY_OPTIONS` |
| [Prompt Relay Encode](docs-cn/ports-01.md#node-2) | `PromptRelayEncode` | 7 / 1 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Encode (Smart)](docs-cn/ports-01.md#node-3) | `PromptRelaySmartEncode` | 7 / 0 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Encode (Timeline)](docs-cn/ports-01.md#node-4) | `PromptRelayEncodeTimeline` | 9 / 3 | `MODEL` · `CONDITIONING` |
| [Prompt Relay Smart Encode Test](docs-cn/ports-01.md#node-5) | `PromptRelaySmartEncodeTest` | 2 / 1 | `STRING` |

<a name="original"></a>

## 原版说明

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
