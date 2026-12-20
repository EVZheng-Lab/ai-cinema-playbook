# 本期用的 MiniMax H3 工作流（ComfyUI API 格式）

和 [`_shared/workflows/`](../../../_shared/workflows/) 是同一套两段式（一采预览 → 二采 2MP 成片），节点、模型、导入方法都看那边的 README。本期的设置不一样的地方：

| 项 | 本期 | _shared 模板 |
|---|---|---|
| 画幅 / 时长 | 21:9，8 秒（Node 132） | 21:9，9 秒 |
| 参考图 | 2 张：场景图（Node 140）+ 人物图（Node 141），没有 Node 142 | 3 张 |
| 种子 | 20261219（Node 129），N / K 两版用同一个种子 | 897593293533 |
| 文本编码器（Node 128） | `qwen3vl_32b_minimax_h3_ultra_uncensored_heretic_int8_convrot.safetensors`（去审核版） | 官方 int8 版；换回官方版也能跑 |
| 二采超分锐度（Node 211） | 4 | 2 |

JSON 里的提示词（Node 138）是复刻第 1 场 K 版，换成 `remake-10-scenes/` 或 `round4-handbook-test/` 里任意一条即可。
二采前把一采 `output/latents/` 里的两个 `.latent` 拷到 `input/`，改名成 Node 330 / 331 里的文件名；二采成片的音轨建议换回一采的（`ffmpeg -i final.mp4 -i preview.mp4 -map 0:v:0 -map 1:a:0 -c copy out.mp4`）。

**每个镜头的光在一条里保持不变**：提示词末尾只写 `The lighting stays constant for the whole shot.`，禁止项里不要写 flicker / changing light（实测写了反而会频闪）。
