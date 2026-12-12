# MiniMax H3 本地 ComfyUI 两段式工作流说明

## 1. 工作流文件（ComfyUI API 格式）

> ⚠️ **导入提示**：本目录提供的 JSON 为 **ComfyUI API 格式**（可直接通过 `/prompt` 接口提交；若要在 ComfyUI 网页端加载，请先在右上角设置中开启 **Enable Dev mode Options**，再点击 **Load (API Format)** 导入，切勿直接拖拽到普通画布）。

- `MiniMax-H3-Stage1-Preview-API.json`：**一采预览工作流**（`21:9`、`0.4MP`、8 步 Turbo LoRA + SageAttention + SigmaShift），输出预览 MP4 并分别保存视频与音频 latent（`latents/shot_s2b_demo_v.latent`、`_a.latent`）。
- `MiniMax-H3-Stage2-Final-2MP-API.json`：**二采成片工作流**，从 `input/` 读取一采保存的两个 latent，经 `MinimaxH3LatentUpscalerNode2D` 放大至 `2MP`（默认 `sharpness: 2`），配合 `MiniMaxH3ContextWindows`（`context_length=124, overlap=39`）跑 16 步输出高码率成片。
  - **Latent 衔接注意**：ComfyUI 一采 `SaveLatent` 实际会输出到 `output/latents/shot_s2b_demo_v_00001_.latent`（自动带 `_00001_` 序号）。跑二采前，请将这两个 `.latent` 文件复制到 `input/` 目录，并重命名为 `shot_s2b_demo_v.latent` / `shot_s2b_demo_a.latent`（或同步修改 Node `330` / `331` 的文件名）。

---

## 2. 必备模型文件与自定义节点

### 必备模型（共 6 个）
1. **主模型（UNET）**：`minimax_h3_ref2va_pruned_bf16.safetensors`（存放于 `models/diffusion_models/`）
2. **文本编码器（CLIP）**：`qwen3vl_32b_minimax_h3_int8_convrot.safetensors`（存放于 `models/text_encoders/`）
3. **视频 VAE（必装，Node 119）**：`minimax_h3_video_vae_fp16.safetensors`（存放于 `models/vae/`）
4. **音频 VAE（必装，Node 120）**：`minimax_h3_audio_vae_fp32.safetensors`（存放于 `models/vae/`）
5. **8 步加速 LoRA（Node 201）**：`minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors`（存放于 `models/loras/`；若不挂 LoRA 跑原版，可删除 Node 201 并将步数改为 `20`、采样器改为 `res_multistep`）
6. **2D 潜空间超分模型（二采 Node 211）**：`minimax_h3_latent_upscaler_2d_conv_v1_fp16.safetensors`（存放于 `models/latent_upscale_models/`）

### 必备自定义节点包
- MiniMax H3 官方/社区 ComfyUI 节点（提供 `MiniMaxH3ReferenceToVideo`、`MinimaxH3LatentUpscalerNode2D`、`MiniMaxH3ContextWindows`、`MiniMaxH3SigmaShift`、`MiniMaxH3MemoryEfficientSageAttentionPatch`）
- `ComfyUI-KJNodes`（提供 `PathchSageAttentionKJ`）
- `ComfyUI-VideoHelperSuite`（提供 `VHS_VideoCombine`）
- `ComfyUI-LTXVideo`（提供 `LTXVSeparateAVLatent`、`LTXVConcatAVLatent`）
- `ResolutionSelector` & `ComfyMathExpression`（基础分辨率与帧数计算节点）

---

## 3. 每镜必改的 3 个参数（一采与二采工作流均需同步修改）

1. **参考图槽位（Node `140` / `141` / `142` → `node 136`）**：
   - 将 `scenes/01-alter-ego-mirror/example-pig-in-mirror/assets/` 下的图片放入 ComfyUI `input/` 目录。
   - **模板默认已对齐 `S2B` 配置**（3 张参考图 + 时长 `9` 秒：`char_ev_jiaju.png` + `loc_bathroom.png` + `char_pig_waichu.png`）。
   - 跑仅需 **2 张参考图** 的镜头（`S1`、`S2`、`S3`、`S5`）时，请删除 `node 142` 并移除 `node 136` 的 `ref_images.ref_image_2`，再按各镜参考图顺序填入 `140` 和 `141`。
2. **时长（Node `132`）**：按实际会话修改秒数——`S1 = 5`、`S2 = 6`、`S2B = 9`、`S3 = 6`、`S5 = 8`。
3. **提示词（Node `138`）**：粘贴 `scenes/01-alter-ego-mirror/example-pig-in-mirror/prompts-minimax-h3.md` 中对应会话的**英文六段式提示词**。

> **音轨合并建议**：二采重绘时视频画质提升明显，但音频可能出现重加噪漂移；建议用 `ffmpeg` 将二采成片的视频流与一采预览的音频流无损合成（`-map 0:v:0 -map 1:a:0 -c copy`）。

---

## 4. Python 最小 API 提交示例

```python
import json, requests

COMFY = "http://127.0.0.1:8188"
with open("_shared/workflows/MiniMax-H3-Stage1-Preview-API.json", "r", encoding="utf-8") as f:
    wf = json.load(f)

wf["132"]["inputs"]["value"] = 9   # 例如跑 S2B（9 秒）
# wf["138"]["inputs"]["value"] = "<粘贴对应英文六段提示词>"

r = requests.post(f"{COMFY}/prompt", json={"prompt": wf})
print(r.json())
```
