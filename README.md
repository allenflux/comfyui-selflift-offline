# SelfLift

SelfLift 让采样器先在低分辨率下确定构图，再回到目标尺寸完成去噪。除了图像采样，还提供实验性的 MiniMax H3 音视频采样路径。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["准备目标尺寸的潜变量"] --> B["低分辨率采样确定构图"] --> C["切回目标尺寸去噪"] --> D["解码检查画面细节"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.3**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-selflift-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **H3 Temporal State Transport (TST)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Temporal State Transport (TST)](#node-1) | `SelfLiftH3TST` | 3 / 0 | `MODEL` |
| [SelfLift Progressive Sampler (Image)](#node-2) | `SelfLiftImageSampler` | 15 / 1 | `LATENT` |
| [SelfLift Progressive Sampler (MiniMax H3)](#node-3) | `SelfLiftH3Sampler` | 15 / 3 | `LATENT` |

<a name="node-1"></a>

### H3 Temporal State Transport (TST)

工作流标识 `SelfLiftH3TST`　·　菜单 `selflift`

```mermaid
flowchart LR
    N["H3 Temporal State Transport (TST)"]
    A["model · MODEL<br/>tau · FLOAT<br/>log_diagnostics · BOOLEAN"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `tau` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `log_diagnostics` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### SelfLift Progressive Sampler (Image)

工作流标识 `SelfLiftImageSampler`　·　菜单 `selflift`

```mermaid
flowchart LR
    N["SelfLift Progressive Sampler (Image)"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>另有 11 项"] -->|必填| N
    B["model_hires · MODEL"] -->|可选| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `transition_step` | `INT` | 1 ～ 10000 |
| 必填 | `lowres_scale` | `FLOAT` | 0.25 ～ 1.0 |
| 必填 | `rho` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `w_min` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `w_max` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `latent_upsample` | `COMBO` | 下拉选项 |
| 可选 | `model_hires` | `MODEL` | 扩散模型 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-3"></a>

### SelfLift Progressive Sampler (MiniMax H3)

工作流标识 `SelfLiftH3Sampler`　·　菜单 `selflift`

```mermaid
flowchart LR
    N["SelfLift Progressive Sampler (MiniMax H3)"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>另有 11 项"] -->|必填| N
    B["model_hires · MODEL<br/>highres_tiling · BOOLEAN<br/>upscaler_unload · BOOLEAN"] -->|可选| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `transition_step` | `INT` | 1 ～ 10000 |
| 必填 | `lowres_scale` | `FLOAT` | 0.25 ～ 1.0 |
| 必填 | `rho` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `w_min` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `w_max` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `upscaler_model` | `COMBO` | 下拉选项 |
| 可选 | `model_hires` | `MODEL` | 扩散模型 |
| 可选 | `highres_tiling` | `BOOLEAN` | 布尔值 |
| 可选 | `upscaler_unload` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-selflift-offline

Offline-ready, memory-guarded repackaging of [comfyui-SelfLift](https://github.com/facok/comfyui-SelfLift.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
