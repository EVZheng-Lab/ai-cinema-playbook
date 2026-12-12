# MiniMax H3 本地版提示词编写手册

> 适用范围：本地 ComfyUI `MiniMaxH3ReferenceToVideo` 工作流（含两段式预览抽卡与 2MP 成片）及 MiniMax H3 官方开源提示词规范（`h3-prompt-writing`）。
> 整理依据：MiniMax 官方 `h3-prompt-writing`（`SKILL.md` / `ref-en.txt` / `base-en.txt`）及本地 ComfyUI 实测约定。

---

## 一、为什么本地版必须用官方结构化英文格式

线上海螺网页端会在后台用未开源的 `H3-Context-IR` 把用户的中文描述改写成结构化英文再送入模型；而**本地 ComfyUI 版是把提示词原文直接送入模型**。
本地实测表明：如果直接送入中文散文，模型容易把概述或动作描写当成旁白/台词念出来，且无法正确绑定 `@image1` 这类非官方标签。因此，**本地版送模型的 `prompt` 必须严格使用官方英文结构化格式**，同时可配一份逐句对应的中文对照 `promptZh` 供人审阅。

---

## 二、全参考模式（Ref2VA）标准六段式模板

本地项目最常用的是 **Ref2VA（参考生视频）**，由以下**六个固定字段**按顺序组成：

```text
subject_definitions:
<Subject 1> is [角色拼音/英文名] in <Picture 1>, [一句可见特征：年龄性别 + 1~2个衣着/发型锚点].
<Subject 2> is [场景英文描述] in <Picture 2>, [一句场景锚点].

summary:
[reference generation] The target video shows <Subject 1> ... inside <Subject 2>. [说明镜头数与切镜方式，不转述台词].

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - [保留的特征].
<Subject 2> (appears in [Shot 1]): fully_preserved - [保留的环境特征].

detailed_description:
[整体画风/画幅/时代背景/光线定调]. No subtitles or on-screen captions appear. Each character appears only once in any frame.
[Shot 1] [景别], [运镜]. [构图与机位、人物在画面哪一侧/朝向、光线明暗、动作]. <Subject 1> (S1), [声音描述], says: <d>[Chinese] 台词。</d> [说完闭嘴 + 后续动作].
[Shot 2] At 00:04.000, the shot cuts to ...

overall_soundscape:
[1~4 句英文：环境音、物理动作声、非语言人声（呼吸/喘息等）]

non_diegetic_music:
N/A
```

> 注：如果只是文生视频（T2VA）或首尾帧（I2VA / FL2VA / L2VA）等基础模式，不使用六段式，而是使用三段式：`integrated_multimodal_description` → `overall_soundscape` → `non_diegetic_music`。

---

## 三、核心编写规范与避坑清单

### 1. 标签与引用一致性
- **参考图统一用 `<Picture 1>`、`<Picture 2>`…**，编号与节点挂载的参考图顺序一一对应（**严禁写 `@image1`、`图片1`**）。
- **参考视频用 `<Video N>`，参考音频用 `<Audio N>`**。
- 在 `subject_definitions` 中将 `<Picture N>` 定义为 `<Subject N>` 后，后续 `summary`、`retention_analysis`、`detailed_description` 中**统一使用 `<Subject N>`**，不要中途换称呼。
- **不引入未定义的标签**：所有出现在正文里的 `<Subject N>` / `<Picture N>` 必须在 `subject_definitions` 里先定义。

### 2. 语言规则
- **正文全英文**：六段结构与所有动作、构图、光影、运镜描述全部使用英文。
- **仅以下两类保留原语言（中文）**：
  1. `<d>[Chinese] 台词内容。</d>` 里的对白/歌词。
  2. 画面里真实需要出现的文字（用英文双引号括起，如 `"营业中"`）。

### 3. 台词与说话人规范（防漏词、防乱念、防字幕）
- **台词只出现一次**：完整台词只能写在 `<d>[Chinese] ...</d>` 内部。`summary`、`retention_analysis`、动作描写和音效段里**绝不转述、不概括台词内容**，也不要写 `announces that...`、`tells him to...` 这类间接引语。
- **说话人编号 `(S1)` `(S2)`**：按本条视频中首次开口的顺序编号，全程不变；不开口的角色不编号；多人同时开口写 `(S1, S2)`。
- **音色描述并入首次开口句**：在说话人第一次开口时，用英文短语描述音高、音色、语速和语气，例如：`<Subject 1> (S1), in a soft, slightly hoarse low-mid male voice, slow and weary, says: <d>[Chinese] 好了，从今天开始减肥。</d>`。**不要写方言/口音**（本地模型无法稳定还原口音）。
- **标点标准化**：`<d>` 内部只使用标准标点 `，。？！`，且结尾必须有句末标点；不要用 `……`、`——`、`~` 等符号（停顿或拖音写在 `<d>` 外面）。
- **说完必须写“闭嘴”**：每句台词结束后紧接着写明嘴唇闭合（如 `He closes his lips and ...`），并写清台词之后的动作或环境声，**不要留白**，否则模型容易自由发挥补出多余台词。
- **画外音 / 垫在听者脸上**：写明 `says in an off-screen voiceover: <d>...</d> while <Subject 2>'s lips remain completely closed.`。
- **台词跨切点**：前一个镜头末尾接 `<scenetrans>`，下一镜头开头写 `<scenetrans>` 并注明 `the line continues seamlessly across the cut`。

### 4. 构图、光影与运镜（少用玄学词，多用具象描述）
- **禁止空洞形容词**：少用 `cinematic`、`masterpiece`、`beautiful`、`stunning` 等词；改用可执行的摄影语言：
  - **构图与方位**：明确写清主体在画面左侧还是右侧、头朝哪边、脸朝向何处（如 `His body and shoulders occupy the left side of the frame, while his head is angled toward the right with his face looking downward`）。
  - **光影与明暗**：写清光源位置（背光/逆光 `backlit`、侧逆光、顶光）、照射区域与暗部位置（如 `strongly backlit from behind... his entire face remains in deep shadow, with only a warm golden rim light tracing his collar, shoulder, and wet hair strands`）。
  - **镜头与机位**：使用明确的摄影术语：`Static Shot`（固定机位）、`Push In` / `Pull Out`、`Pan Left/Right`、`Truck Left/Right`、`Tracking Shot`、`Shake Slightly`，可配合幅度 `with small/large amplitude` 和速度 `at slow/fast speed`。若要求一镜到底不切镜，必须明确写出 `one single continuous long take, no cuts, completely locked-off fixed camera`。
- **微表情只放近景/特写**：中景、全景写肢体动作，不写细微眼神/微表情。

### 5. 硬性兜底与时长控制
- **防字幕与防重影**：在 `detailed_description:` 开头（风格句之后）固定加上：
  `No subtitles or on-screen captions appear. Each character appears only once in any frame.`
- **时长匹配**：H3 单次生成建议 **4–15 秒**。中文台词粗估按 **4–5 字/秒** 安排；若台词短于总时长，必须写清剩余时间里人物的动作与画面变化。
- **多镜头切镜**：`[Shot 1]` 不写起始时间；从 `[Shot 2]` 起必须以严格递增的时间戳开头（且小于总时长），如 `[Shot 2] At 00:04.000, the shot cuts to ...`。
- **无配乐**：不需要背景音乐时，`non_diegetic_music:` 固定写 `N/A`。

---

## 四、新建项目 / 改词自检清单

- [ ] **六段齐全且顺序正确**：`subject_definitions` → `summary` → `retention_analysis` → `detailed_description` → `overall_soundscape` → `non_diegetic_music`
- [ ] **标签统一**：只用 `<Picture N>` / `<Subject N>`，没有 `@image1`
- [ ] **语言合规**：除 `<d>[Chinese] ...</d>` 和画面文字外全英文；`promptZh` 中文对照同步更新
- [ ] **台词合规**：只在 `<d>` 中出现一次；标点只用 `，。？！`；开口含音色描述且无口音；说完明确写闭嘴及后续动作
- [ ] **兜底句齐全**：包含 `No subtitles or on-screen captions appear.` 和 `Each character appears only once in any frame.`
- [ ] **构图与光影具象**：明确左右方位、头部朝向、光源位置、受光面与暗部范围、机位是否锁死
