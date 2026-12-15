# SelfLift

[简体中文](README.md) · English

## About

Start sampling at low resolution to establish composition, then finish denoising at the target size. An experimental sampler also supports MiniMax H3.

**Features**

- Initial sampling resolution set by `lowres_scale`
- Resolution switch at a configurable `transition_step`
- Optional second model for high-resolution sampling

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Compose at low resolution and refine at full size</summary>

Nodes · [SelfLift Progressive Sampler (Image)](#node-2)

![Compose at low resolution and refine at full size (Chinese diagram)](docs-cn/art/workflow.svg)

![SelfLift Progressive Sampler (Image) wiring diagram](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

Start with [SelfLift Progressive Sampler (Image)](#node-2).

1. Prepare a latent at the target size.
2. Establish composition at low resolution.
3. Finish denoising at full resolution.
4. Decode and inspect fine details.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-selflift-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `SelfLift Progressive Sampler (Image)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>H3 Temporal State Transport (TST)</summary>

Workflow ID `SelfLiftH3TST` · Menu `selflift`

![H3 Temporal State Transport (TST) · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `tau` | `FLOAT` | 0.0 to 1.0 |
| Required | `log_diagnostics` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

</details>

<a name="node-2"></a>

<details>
<summary>SelfLift Progressive Sampler (Image)</summary>

Workflow ID `SelfLiftImageSampler` · Menu `selflift`

![SelfLift Progressive Sampler (Image) · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `seed` | `INT` | Integer |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `transition_step` | `INT` | 1 to 10000 |
| Required | `lowres_scale` | `FLOAT` | 0.25 to 1.0 |
| Required | `rho` | `FLOAT` | 0.0 to 1.0 |
| Required | `w_min` | `FLOAT` | 0.0 to 1.0 |
| Required | `w_max` | `FLOAT` | 0.0 to 1.0 |
| Required | `latent_upsample` | `COMBO` | Dropdown |
| Optional | `model_hires` | `MODEL` | Diffusion model |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

</details>

<a name="node-3"></a>

<details>
<summary>SelfLift Progressive Sampler (MiniMax H3)</summary>

Workflow ID `SelfLiftH3Sampler` · Menu `selflift`

![SelfLift Progressive Sampler (MiniMax H3) · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `seed` | `INT` | Integer |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `transition_step` | `INT` | 1 to 10000 |
| Required | `lowres_scale` | `FLOAT` | 0.25 to 1.0 |
| Required | `rho` | `FLOAT` | 0.0 to 1.0 |
| Required | `w_min` | `FLOAT` | 0.0 to 1.0 |
| Required | `w_max` | `FLOAT` | 0.0 to 1.0 |
| Required | `upscaler_model` | `COMBO` | Dropdown |
| Optional | `model_hires` | `MODEL` | Diffusion model |
| Optional | `highres_tiling` | `BOOLEAN` | Boolean |
| Optional | `upscaler_unload` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
