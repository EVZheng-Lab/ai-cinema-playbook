# AI Cinema Playbook — 影视名场面 AI 复现调度知识库

> **给创作者和 AI 智能体（Agent）共读的实战调度手册。**  
> 本仓库随《AI 复现影视名场面》合集持续迭代：每一期拆解一个经典影视名场面，将其抽象为可复用的**叙事情境调度套路**、**双模型提示词样本（本地 MiniMax H3 + HappyWan）**、**ComfyUI 工作流**与**完整可复现过程示例**。

---

## 一、这个仓库怎么用？

- **如果你是创作者**：在下方「叙事情境路由表」找到你要拍的戏，打开对应的 `PLAYBOOK.md`，直接套用分镜模板、替换角色与台词即可复现（附参考图原图与实跑成片对照）。
- **如果你是 AI 智能体 / 自动化影视工作流**：先检索下方路由表匹配最贴近当前剧本的叙事情境，再读取对应的 `PLAYBOOK.md` 与 `_shared/` 通用规范，完成槽位替换、对话轮次伸缩与逐镜提示词生成。

### 智能体标准执行流程（Agent Workflow）
1. **匹配情境**：根据用户剧本的戏剧需求，在「叙事情境路由表」中定位对应的 `scenes/NN-xxx/PLAYBOOK.md`。
2. **读取底层规范**：查阅 `_shared/` 下的影调反推、参考生视频避坑规则及 MiniMax H3 六段式编写规范。
3. **槽位替换与轮次伸缩**：提取用户剧本中的角色、场景、台词与核心冲突，按该场景 `PLAYBOOK.md` 的四阶段调度模板自由增减对话轮次。
4. **植入逐镜控制点**：遵守每组会话的参考图摘挂规则与逐镜物理状态锚点（可参考同目录下 `example-*/` 的双套提示词作为 Few-Shot）。

---

## 二、叙事情境路由表（持续迭代）

| 编号 | 叙事情境 | 适用触发词（给 Agent 检索用） | 原型出处 | 核心工艺与难点 | 文档与样本入口 |
|---|---|---|---|---|---|
| **01** | **第二人格外化（镜面对峙与接管）** | 人格分裂、心魔对峙、请神上身、被鬼上身、角色黑化、潜意识博弈、镜中异变 | 《泥脸 / 泥面人》（*Clayface*, 2026） | 左人右镜 N 轮反打 · 单场景影调反推 · **渐变生长物理形变** | [PLAYBOOK.md](scenes/01-alter-ego-mirror/PLAYBOOK.md) · [分镜拆组表](scenes/01-alter-ego-mirror/example-pig-in-mirror/storyboard.md) · [H3 提示词](scenes/01-alter-ego-mirror/example-pig-in-mirror/prompts-minimax-h3.md) · [HappyWan 提示词](scenes/01-alter-ego-mirror/example-pig-in-mirror/prompts-happywan.md) |
| **02** | **用光：说一句感觉，写出光** | 孤独、审判、危险、温暖、神秘、亲密、思念、剪影、顶光、光柱、伦勃朗、黄昏、冷暖对比 | 《泥脸 / 泥面人》（*Clayface*, 2026）70 场分场用光 | 感觉词 → 9 种打法 + 旋钮 · 一轮写出光段提示词 · 镜头内光不变（防频闪） | [用光手册.md](scenes/02-lighting/用光手册.md) · [用光与调度知识库.md](scenes/02-lighting/用光与调度知识库.md) · [第 4 轮 25 组对比](scenes/02-lighting/round4-handbook-test/README.md) · [10 场复刻](scenes/02-lighting/remake-10-scenes/README.md) · [本期工作流](scenes/02-lighting/workflows/README.md) |
| **04** | **多人同框：14 个人的法庭戏** | 多人站位、法庭、庭审、群戏、内外反打、过肩、会议桌、对峙、走位、群演 | 案例戏《月光证人》，骨架来自林肯 1858 年的年历案 | 四张图（场景 / 站位 / 反打 / 反打站位）· 第 1 秒静止站位图 · 逐镜写明左右和朝向 · 走动写完整路线 | [README.md](scenes/04-courtroom-blocking/README.md) · [视频提示词](scenes/04-courtroom-blocking/5-视频提示词) · [站位图](scenes/04-courtroom-blocking/3-站位图) · [ComfyUI 工作流](scenes/04-courtroom-blocking/6-ComfyUI工作流) |

*(后续每期持续追加……)*

---

## 三、目录结构

```text
ai-cinema-playbook/
├── LICENSE                                                  # MIT 开源协议
├── README.md                                                # 总入口与叙事情境路由表
├── _shared/                                                 # 跨期沉淀的通用底层技法与工作流
│   ├── lighting-reverse.md                                  # 关键帧反推影调 4 维模板
│   ├── ref2vid-pitfalls.md                                  # 参考生视频通用踩坑与避坑清单
│   ├── minimax-h3-prompt-guide.md                           # 本地 MiniMax H3 六段式提示词规范
│   └── workflows/                                           # 本地 ComfyUI 两段式工作流
│       ├── README.md                                        # API 导入说明、6 个必备模型与自定义节点
│       ├── MiniMax-H3-Stage1-Preview-API.json               # 一采预览（21:9 / 0.4MP / 8 步 Turbo / 3 图槽位）
│       └── MiniMax-H3-Stage2-Final-2MP-API.json             # 二采成片（2MP 潜空间超分 / 16 步分窗）
└── scenes/                                                  # 按「叙事情境」组织的场景知识库（每期追加）
    ├── 01-alter-ego-mirror/                                 # 01：第二人格外化
    │   ├── PLAYBOOK.md                                      # 左人右镜 N 轮反打模板 + 逐镜技巧 + 迁移示范
    │   └── example-pig-in-mirror/                           # 《镜中猪》完整可复现示例包
    │       ├── storyboard.md                                # 8 个画面 → 5 会话拆组合并方案
    │       ├── prompts-minimax-h3.md                        # 本地 MiniMax H3 全 5 会话提示词（中英对照）
    │       ├── prompts-happywan.md                          # HappyWan 全 5 会话定稿中文提示词
    │       ├── assets/                                      # 3 张基础参考图
    │       │   ├── char_ev_jiaju.png
    │       │   ├── char_pig_waichu.png
    │       │   └── loc_bathroom.png
    │       └── outputs/happywan/                            # 5 条 HappyWan 720P 实跑成片
    │           ├── HappyWan_720P_S1.mp4
    │           ├── HappyWan_720P_S2.mp4
    │           ├── HappyWan_720P_S2B.mp4
    │           ├── HappyWan_720P_S3.mp4
    │           └── HappyWan_720P_S5.mp4
    ├── 02-lighting/                                         # 02：用光
    │   ├── 用光手册.md                                        # 丢给 AI 用：说一句感觉 → 写出光段提示词
    │   ├── 用光与调度知识库.md                                # 手册底稿：14 条配方 + 全片基调块 + 片中时间码
    │   ├── round4-handbook-test/                            # 第 4 轮：25 组「按手册 vs 只写原话」提示词 + 视频 + HappyWan
    │   ├── remake-10-scenes/                                # 10 场复刻：N / K / HappyWan 三版提示词 + 成片
    │   └── workflows/                                       # 本期 21:9 两段式 H3 工作流（API 格式）
    └── 04-courtroom-blocking/                               # 04：多人同框站位（法庭戏《月光证人》）
        ├── README.md                                        # 做法 + 资产清单 + 用法
        ├── 1-人物图/  2-场景图/  3-站位图/                  # 参考图原图
        ├── 4-出图提示词/  5-视频提示词/                     # 出图和 6 个镜头组的提示词
        ├── 6-ComfyUI工作流/                                 # 一采 + 二采，直接拖进 ComfyUI
        └── 剧本-月光证人.txt
```

---

## 四、更新日志

### 2026-12-29　第 04 期：多人同框站位
- 新增 [法庭戏《月光证人》资产包](scenes/04-courtroom-blocking/README.md)：8 张人物图、2 张场景图、4 张站位图和手绘调度图，出图提示词，6 个镜头组的视频提示词，剧本。
- 新增 [一采、二采工作流](scenes/04-courtroom-blocking/6-ComfyUI工作流)：可以直接拖进 ComfyUI，节点按步骤分了区。二采沿用一采的声音，不重新算。

### 2026-12-20　第 02 期：用光
- 新增 [用光手册.md](scenes/02-lighting/用光手册.md)：从《泥面人》70 场戏的用光里提炼，丢给 AI、说一句想要的感觉，就能写出光的那一段提示词；配套底稿 [用光与调度知识库.md](scenes/02-lighting/用光与调度知识库.md)。
- 新增 [第 4 轮测试](scenes/02-lighting/round4-handbook-test/README.md)：25 组「按手册 vs 只写导演原话」的提示词和视频，另有 HappyWan 版本。
- 新增 [10 场复刻](scenes/02-lighting/remake-10-scenes/README.md)：同一场戏 N / K / HappyWan 三种写光的提示词和成片。
- 新增 [本期工作流](scenes/02-lighting/workflows/README.md)：21:9、8 秒、2 张参考图的两段式 H3 工作流。
- 实测发现：提示词的禁止项里写 flicker / changing light，光反而会频闪；只在末尾写一句 `The lighting stays constant for the whole shot.` 就能稳住。

### 2026-12-12　第 01 期：第二人格外化
- 新增 [第二人格外化 PLAYBOOK](scenes/01-alter-ego-mirror/PLAYBOOK.md) 和《镜中猪》完整示例（分镜拆组、H3 / HappyWan 双套提示词、参考图、成片）。
- 新增 `_shared/` 通用规范：影调反推、参考生视频避坑、MiniMax H3 六段式提示词，以及本地 ComfyUI 两段式工作流。

---

## 五、关于本项目

- **作者**：EV（抖音：**EV的硅基培养皿**）
- **定位**：用最少的人力，在能力范围内做出最好的美术效果。本仓库所有方案均来自经典影片拉片 + 真实 AI 影视工作流实测跑通，不做纯理论纸上谈兵。
