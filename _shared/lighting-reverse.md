# 通用技法：关键帧反推影调（4 维锁定法）

> 适用于所有需要复刻电影光影质感、保证多镜头影调统一的 AI 影视复现任务。

## 为什么不能写“暗黑风、电影感”？
笼统的风格词（如 `cinematic lighting`、`dark mood`、`电影感`）在不同镜头、不同抽卡里会被模型随机解释，导致相邻镜头的色温、光向、对比度飘忽不定。

## 标准做法：从原片关键帧反推 4 个维度
从目标参考片里挑出**光影最具代表性的 1 帧画面（关键帧）**，交给多模态大模型，要求它严格按以下 4 个维度提取出一段**固定的影调描述块（Style & Lighting Block）**：

1. **画幅、焦段与胶片质感**
   - 例：`21:9 widescreen composition, realistic cinematic look, 50mm natural human-eye perspective, light film grain`
2. **主光源位置与色温（写清灯在哪、什么颜色）**
   - 例：`Late night: warm amber-gold tungsten light from a small frosted wall lamp directly above the mirror, plus orange streetlight glowing through a sheer pink-orange curtain`
3. **明暗对比与暗部倾向（写清哪里亮、哪里黑）**
   - 例：`Low-key high-contrast lighting, deep olive-green shadows; face remains largely in deep shadow with only warm rim light outlining the hair edge, neck, and shoulders`
4. **空气介质与表面材质（加氛围、藏瑕疵）**
   - 例：`Thick steam haze hanging in the air, tarnished old mirror surface with faint fog and water spots`

## 使用纪律
- **生图 + 视频全流程复用**：把反推出来的这一段固定描述，**同时塞进场景图绘制提示词和每一镜的视频生成提示词开头**。
- **单一场景天然省心**：如果整场戏都在同一个空间内完成，只要锚定这一套影调词和同一张场景参考图，镜头之间的影调一致性就已经能达到很高水准。
- **改图必改词**：如果中途重新抽换了场景参考图（比如灯具造型、墙砖颜色变了），必须同步更新提示词里的场景外观锚点，否则文本和参考图打架会导致画面闪烁。
