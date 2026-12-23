# wuxia — 武侠生图 ComfyUI 工作流

保留原有 `ComfyUI/` 目录结构，无任何第三方自定义节点依赖（全部使用 ComfyUI 内置核心节点，源版本 `commit 2d6b732`）。

## 仓库内容

- `ComfyUI/user/default/workflows/Anima_Wuxia_Portrait_v3.json` — Anima 精细人物立绘工作流（v3）
- `ComfyUI/user/default/workflows/Qwen21_Wuxia_Scene_Infer.json` — Qwen2.1 武侠背景图工作流
- `ComfyUI/models/loras/qwen21_wuxia_scene_768x448_1000_steps.safetensors` — Qwen2.1 场景 LoRA（39 MB，已直接提交）
- `ComfyUI/自定义节点依赖清单.txt` — 内置节点与依赖说明

## 超出 GitHub 单文件 100 MB 限制的大文件说明

以下文件无法直接通过普通 `git push` 提交到仓库正文，请按对应目录放到目标电脑的 `ComfyUI/` 下：

### 1. Anima 精细人物生图工作流 (`Anima_Wuxia_Portrait_v3.json`)
| 类型 | 目标路径 | 大小 | 说明 / 来源 |
|---|---|---:|---|
| 底模 | `ComfyUI/models/diffusion_models/anima-base-v1.0.safetensors` | 3.89 GiB | [circlestone-labs/Anima](https://huggingface.co/circlestone-labs/Anima/tree/main/split_files) |
| 文本编码器 | `ComfyUI/models/text_encoders/qwen_3_06b_base.safetensors` | 1.11 GiB | [circlestone-labs/Anima](https://huggingface.co/circlestone-labs/Anima/tree/main/split_files)（`type: stable_diffusion`） |
| VAE | `ComfyUI/models/vae/qwen_image_vae.safetensors` | 0.24 GiB | [circlestone-labs/Anima](https://huggingface.co/circlestone-labs/Anima/tree/main/split_files) |
| LoRA | `ComfyUI/models/loras/wuxia_portrait_v3.safetensors` | 0.26 GiB | 自训权重（建议上传到本仓库 Release 或从本地 `D:\Anima精细人物工作流.zip` 提取） |

- 默认参数：`strength_model = 0.9`，触发词 `jxportrait`，`832×1216`，`40 steps`，`CFG 4.5`，`er_sde / simple`

### 2. Qwen2.1 武侠背景图工作流 (`Qwen21_Wuxia_Scene_Infer.json`)
| 类型 | 目标路径 | 大小 | 说明 / 来源 |
|---|---|---:|---|
| 底模 | `ComfyUI/models/diffusion_models/qwen_image_2.1_int8_convrot.safetensors` | 6.76 GiB | 本地 `D:\Qwen背景图工作流.zip` / 对应 Qwen-Image 2.1 INT8 模型 |
| 文本编码器 | `ComfyUI/models/text_encoders/qwen3vl_8b_w4a8.safetensors` | 5.88 GiB | 本地 `D:\Qwen背景图工作流.zip` / 对应 Qwen3-VL-8B w4a8（`type: qwen_image`） |
| VAE | `ComfyUI/models/vae/qwen_image_2.1_vae_bf16.safetensors` | 0.63 GiB | 本地 `D:\Qwen背景图工作流.zip` / 对应 Qwen-Image 2.1 VAE |
| LoRA | `ComfyUI/models/loras/qwen21_wuxia_scene_768x448_1000_steps.safetensors` | 0.04 GiB | **已包含在本仓库中** |

- 默认参数：`strength_model = 1.0`，触发词 `wuxia_scene_style`，`896×512`，`20 steps`，`CFG 3.5`，`euler / simple`

## 使用方式

1. 将本仓库中的 `ComfyUI/` 合并复制到目标 Windows 电脑的 ComfyUI 根目录，并补齐上表中的大文件。
2. 启动 ComfyUI 并刷新网页，在左侧 **Workflows** 列表中即可直接打开这两个工作流。
3. 两个工作流彼此独立，切勿混挂对方的底模、LoRA、文本编码器或 VAE。
