# SelfLift

简体中文 · [English](README.en.md)

## 简介

SelfLift 让采样器先在低分辨率下确定构图，再回到目标尺寸完成去噪。

**主要功能**

- 用 `lowres_scale` 设置首段采样分辨率
- 在 `transition_step` 指定的步数切换至高分辨率
- 高分辨率阶段可单独指定 `model_hires`

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>先定构图再细化画面</summary>

相关节点　[SelfLift Progressive Sampler (Image)](#node-2)

![先定构图再细化画面](docs-cn/art/workflow.svg)

![SelfLift Progressive Sampler (Image) 接线图](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

在画布上添加 [SelfLift Progressive Sampler (Image)](#node-2)。

先用较低分辨率确定画面布局，再切换到目标尺寸补足细节。固定随机种子，调整切换步数，观察主体位置和边缘纹理的变化。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-selflift-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `SelfLift Progressive Sampler (Image)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>H3 Temporal State Transport (TST)</summary>

工作流标识 `SelfLiftH3TST`　·　菜单 `selflift`

![H3 Temporal State Transport (TST) · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `tau` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `log_diagnostics` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

</details>

<a name="node-2"></a>

<details>
<summary>SelfLift Progressive Sampler (Image)</summary>

工作流标识 `SelfLiftImageSampler`　·　菜单 `selflift`

![SelfLift Progressive Sampler (Image) · 接线图](docs-cn/art/node-002.svg)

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

</details>

<a name="node-3"></a>

<details>
<summary>SelfLift Progressive Sampler (MiniMax H3)</summary>

工作流标识 `SelfLiftH3Sampler`　·　菜单 `selflift`

![SelfLift Progressive Sampler (MiniMax H3) · 接线图](docs-cn/art/node-003.svg)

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

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
