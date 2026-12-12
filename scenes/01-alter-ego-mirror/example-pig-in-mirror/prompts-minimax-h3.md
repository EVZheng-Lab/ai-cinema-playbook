# MiniMax H3 本地版提示词（Ref2VA 官方英文六段式 + 中文对照）

> 适用模型：本地 ComfyUI `MiniMaxH3ReferenceToVideo`（`minimax_h3_ref2va_pruned_bf16` + `qwen3vl_32b_minimax_h3`）  
> 画幅：`21:9 (Ultrawide)`｜说明：本地版送模型的必须是英文六段式结构（`<Picture N>` / `<Subject N>` / `<d>[Chinese] ...</d>`），中文部分仅供导演审阅对照。

---

## S1 · 镜1 低头侧脸 · 从今天开始减肥（5 秒）

- **参考图顺序**：`<Picture 1>` = 角色 A（EV 家居睡衣三视图）、`<Picture 2>` = 单一场景（深夜老旧小浴室）

### 送模型提示词（英文六段式）
```text
subject_definitions:
<Subject 1> is EV in <Picture 1>, a slightly overweight Chinese man in his late thirties with a very short black buzz cut, wearing faded slate-blue cotton pajamas with thin white piping.
<Subject 2> is the cramped old apartment bathroom late at night in <Picture 2>: dull olive-green damp walls, an old white pedestal sink under a small brass-framed mirror and a small wall lamp, a little window behind a sheer pink-orange curtain glowing with streetlight, steam haze in the air.

summary:
[reference generation] The target video shows <Subject 1> leaning forward in <Subject 2> with his head bowed low in quiet remorse, his face and hair completely dry, shot in a tight side-profile medium close-up: the top edge of the frame crops out the top of his head so only his downward-facing side profile, neck, hunched shoulders, and upper arms are visible; his torso and shoulders occupy the left side of the frame leaning slightly right, while his downward-facing profile sits in the upper-left, leaving open warm-dark blurred space on the right side of the frame. Strongly backlit from behind his upper back and neck, his entire face remains in deep shadow. He mutters a resolution to himself with his head still hanging low, and only after he finishes speaking does he raise his head, which travels up and out of the top of the frame. The whole video is one single continuous long take from a completely locked-off fixed camera position on a 50mm lens with shallow depth of field: only one shot, no cuts, no second angle; the camera never moves or follows him even as his head leaves the frame.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - his identity, face, buzz cut, build and slate-blue pajamas with white piping are retained; his face and hair are dry.
<Subject 2> (appears in [Shot 1]): fully_preserved - the olive-green walls, the sink, the glowing pink-orange curtained window, the warm lamp light and the steam haze are retained, softly out of focus behind him.

detailed_description:
A darkly comic modern-day short film set in an old Chinese city apartment, realistic look, 21:9 widescreen composition, East Asian Han Chinese face, natural skin tones, light film grain. Late night, strongly backlit from behind: a warm amber-gold tungsten light source sits behind and slightly above his upper back on the left, casting a bright golden rim glow along his collar, the back of his neck, his shoulder, and the edge of his short dry hair, while steam haze hangs in the air. His entire face, eyes, nose, and jawline sit completely in deep shadow on the dark side away from the backlight, with no direct key light hitting his face. The open background on the right falls into a soft, muted warm-dark gradient. No subtitles or on-screen captions appear. Each character appears only once in any frame.
[Shot 1] This is the only shot of the video: one fixed, continuous long take from the first frame to the last, with no cuts, no change of angle and no second shot. A tight side-profile medium close-up of <Subject 1> leaning forward in quiet remorse: the top edge of the frame crops out the top of his head, framing closely on his downward-facing side profile, neck, hunched shoulder, and upper arms. His torso and shoulders fill the left side of the frame leaning slightly right, his downward-facing profile sits in the upper-left, and the right side of the frame opens into a softly blurred, empty warm-dark background. His face and hair are completely dry, with no water or moisture on his skin. Shot on a 50mm lens with a natural, human-eye perspective and no wide-angle distortion. The camera is absolutely locked off at one fixed position for the whole shot: no push in, no pull out, no pan, no tilt and no track, with no handheld shake at all; it does not move or follow him even when his head leaves the frame. The depth of field is shallow: his shadowed side profile and the edge of his hair catching the warm rim light are in sharp focus, while the warm-dark background on the right melts into soft blur. The lighting is strongly backlit and low-key: the warm amber-gold light from behind his neck and shoulder on the left outlines his collar, shoulder, and hair edge with a glowing rim, leaving the entirety of his downward-facing features in deep shadow. He leans forward with his head hanging low in quiet guilt and his eyes cast steadily downward throughout, his breathing heavy. He stays still for a beat, lets out a long, heavy sigh through his nose, and presses his lips together. Then, with his head still hanging low and his face still pointing downward, without lifting his head at all, <Subject 1> (S1), in a soft, slightly hoarse low-mid male voice, slow and weary, half-muttering as if convincing himself, says: <d>[Chinese] 好了，从今天开始减肥。</d> He keeps his head down throughout the entire line. Exactly as his voice stops, he closes his lips and swallows; keeping his gaze downward, he suddenly snaps his head straight up so his face rises rapidly out of the top edge of the frame. He does not speak again, and the camera stays completely locked off and unmoving until the shot ends.

overall_soundscape:
A tap drips slowly into the sink; a faint electric hum from the wall lamp; his heavy breathing and sigh through the nose; a distant car passes outside the window.

non_diegetic_music:
N/A
```

### 中文对照（仅给人看，不送模型）
```text
subject_definitions:
<Subject 1> 是 <Picture 1> 里的 EV，三十大几、微胖的中国男人，很短的黑色寸头，穿褪色的石板蓝棉睡衣，细白滚边。
<Subject 2> 是 <Picture 2> 里深夜的老旧小浴室：暗橄榄绿、发潮的墙，一个旧白色立柱洗手盆，上方一面小铜框镜子和一盏小壁灯，一扇小窗挂着半透明的粉橙色窗帘，透着路灯光，空气里飘着水汽。

summary:
[参考生成] <Subject 1> 在 <Subject 2> 里前倾低头忏悔，脸和头发完全干燥；采用紧致侧拍中近景构图：画面上沿裁切掉头顶，只露出他朝下的侧脸、脖颈、弓起的肩膀和上臂；躯干与肩膀位于画面左侧、朝下的侧脸位于左上方，画面右侧留出柔和虚化的温暖暗背景空间。整体呈强烈背光效果，光源在他后背与后颈上方，他的整张脸完全处于深阴影暗部中。他一直低着头，对自己嘟囔了一句下决心的话，说完之后才抬起头，头抬起来的过程中一路往上出了画。整条视频只有一个镜头，机位完全锁死、一镜到底的长镜头，50mm 镜头、浅景深：只有一个镜头，不切镜，没有第二个角度，他出画时镜头也一动不动、不跟过去。

retention_analysis:
<Subject 1>（出现在 Shot 1）：完全保留——身份、长相、寸头、身材、带白滚边的石板蓝睡衣；脸和头发是干燥的。
<Subject 2>（出现在 Shot 1）：完全保留——橄榄绿墙面、洗手盆、透光的粉橙窗帘小窗、暖色灯光和水汽，在他身后柔和地虚化。

detailed_description:
设定在中国城市老公寓里的现代黑色幽默短片，写实质感，21:9 宽银幕构图，东亚汉族面孔，自然肤色，轻微胶片颗粒。深夜，整体呈强烈背光：一束暖琥珀金色的钨丝光源位于他左后方偏上的后背位置，沿着他的衣领、后颈、肩膀以及干燥短发的边缘勾勒出明亮的金色轮廓光，空气里飘着水汽。他的整张脸、眼睛、鼻子和下颌线完全处在背光面的深阴影暗部里，没有任何直射主光打在脸上。画面右侧的留白背景化作柔和的暖暗渐变。不要字幕，画面上不出现任何文字说明。每个角色在画面里只出现一次。
[Shot 1] 这是整条视频唯一的镜头：从第一帧到最后一帧一个固定的连续长镜头，不切镜、不换角度、没有第二个镜头。侧拍紧致中近景拍前倾低头忏悔的 <Subject 1>：画面上沿裁切掉头顶，紧扣他朝下的侧脸、脖颈、弓起的肩膀和上臂；躯干与肩膀占满画面左侧并微微向右前倾，垂直朝下的侧脸位于画面左上方，画面右侧是大片柔和虚化的暖色暗背景留白。他的脸和头发完全是干的，皮肤上没有水珠也没有湿气。50mm 镜头，人眼一样的自然透视，没有广角畸变。摄影机全程锁死在一个固定位置，不推、不拉、不摇、不俯仰、不移，完全没有手持晃动；就算他的头出了画，镜头也一动不动、不跟过去。浅景深：他处于暗部的侧脸轮廓和挂着暖色轮廓光的发丝边缘清晰锐利，右侧的暖暗背景化成柔和虚化的光斑。布光为强烈的低调背光：来自他左后方颈肩之后的暖琥珀金色光线勾亮了衣领、肩膀和头发边缘，让他朝下的整张脸完全沉在深阴影暗部里。他前倾低头带着愧疚垂视下方，呼吸沉重。他静止一拍，用鼻子长长地叹出一口气，抿住嘴。接着，头依然垂得低低的、脸依然朝下，完全不抬头，<Subject 1> (S1) 用轻柔、略带沙哑的中低男声，又慢又累，半是自言自语，像在说服自己：<d>[Chinese] 好了，从今天开始减肥。</d> 整句话说完之前头一直低着。话音一落，他闭上嘴、咽了一下；视线依然保持朝下，随即干脆利落地猛然笔直抬头，脸部迅速升出画面上沿离开画面。他没有再说话，镜头保持完全锁死、一动不动，直到镜头结束。

overall_soundscape:
水龙头一滴一滴地滴进洗手盆；壁灯微弱的电流嗡嗡声；他用鼻子沉重地呼吸和叹气；窗外远处驶过一辆车。

non_diegetic_music:
N/A
```

---

## S2 · 镜2 镜中猪 · 楼下烧烤开到4点（6 秒）

- **参考图顺序**：`<Picture 1>` = 角色 B（猪 外出服三视图）、`<Picture 2>` = 单一场景（深夜老旧小浴室）

### 送模型提示词（英文六段式）
```text
subject_definitions:
<Subject 1> is the pig in <Picture 1>, a man's body with the photorealistic head of a pink domestic pig, with a flat wet snout, small clever dark eyes and large floppy ears, wearing an unzipped dark olive-green bomber jacket over a white T-shirt.
<Subject 2> is the cramped old apartment bathroom late at night in <Picture 2>: dull olive-green damp walls, a small window behind a sheer pink-orange curtain glowing with streetlight, warm lamp light and steam haze in the air.

summary:
[reference generation] The target video shows <Subject 1> as a reflection in the bathroom mirror of <Subject 2>. At the very start his head is bowed low and his face is hidden in shadow: the mirror shows only the top of his head and his floppy ears, never a full frontal face. Then he snaps his head up quickly in one sharp motion until his pig face turns to face the mirror and the lens head-on, and only then do his eyes lift to lock straight into the camera with a dark, brooding stare, tempting the viewer with a small closed-mouth smile. A single static shot from a locked-off camera that never moves, no cuts.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - the pig head, pink bristly skin, snout, floppy ears, olive-green bomber jacket and white T-shirt are retained.
<Subject 2> (appears in [Shot 1]): fully_preserved - the olive-green walls, the glowing pink-orange curtained window, the warm lamp light and the steam haze are retained, soft and out of focus behind him.

detailed_description:
A darkly comic modern-day short film set in an old Chinese city apartment, realistic cinematic look, 21:9 widescreen composition, light film grain. Late at night: warm amber tungsten light from a small wall lamp above the mirror falls on his face from the front, an orange streetlight glows through the sheer pink-orange curtain far behind him, thick steam haze, deep olive-green shadows, low-key and moody. The pig head looks like a real animal, a completely photographic practical creature effect. No subtitles or on-screen captions appear. Each character appears only once in any frame.
[Shot 1] A Static Shot: an eye-level frontal close-up of <Subject 1> seen as a reflection in the bathroom mirror, as if the camera were the mirror itself. The camera is locked off and does not move at all for the whole shot, with no push in, no pull out, no pan and no drift. The opening frame does not show a full face: his head is bowed deep, chin tucked toward his chest, the pig face angled downward into deep shadow, so the mirror shows only the crown of his head and his floppy ears — no frontal face is visible at all. The old hazy glass sits between him and the camera, so faint toothpaste spots, smudges and grime float softly in front of his face, and the edge of a tarnished brass mirror frame is just visible at the right edge of the frame. The room behind him is soft and out of focus. Then, in one quick, sharp motion, he snaps his head up, his face swinging toward the mirror — this sudden head-raising action is the first thing the audience sees — until his head is level and his full pig face turns to face the mirror and the lens head-on, the whole snout and both eyes now clearly visible in the glass. Only as the head finishes rising do his small dark eyes lift to meet the lens from under his brows; the lamp light catches the tops of his eyes while the lower half of his face sits in shadow, giving a cold, sinister, scheming stare. His eyes stay locked on the lens and do not blink. The corners of his mouth lift into a small, sly closed-mouth smile. Now holding his head up, facing the mirror head-on, with his eyes fixed on the lens, <Subject 1> (S1), in a smooth, warm, slightly nasal male voice, unhurried and coaxing like a late-night talk-show host, dropping almost to a whisper on the last words, says: <d>[Chinese] 楼下烧烤开到4点，没人会知道的。</d> Exactly as his voice stops, his lips close. He keeps the same head-up, eye-to-lens stare, and the closed-mouth smile deepens only slightly at one corner, never opening and never showing teeth; he does not laugh. One ear twitches once and he breathes out softly through his snout. He does not speak again and holds the stare until the end of the shot.

overall_soundscape:
A faint electric hum from the wall lamp; a tap drips slowly; his quiet breathing close to the glass and one soft breath out through his snout; distant late-night traffic outside the window.

non_diegetic_music:
N/A
```

### 中文对照（仅给人看，不送模型）
```text
subject_definitions:
<Subject 1> 是 <Picture 1> 里的猪：人的身体，顶着一颗写实的粉色家猪头，扁平湿润的猪鼻、精明的黑色小眼睛、耷拉的大耳朵，白 T 恤外面敞着一件深橄榄绿飞行员夹克。
<Subject 2> 是 <Picture 2> 里深夜的老旧小浴室：暗橄榄绿的潮湿墙面，一扇小窗挡着半透明的粉橙色窗帘、透着路灯光，暖色灯光，空气里有水汽雾。

summary:
[参考生成] <Subject 1> 作为 <Subject 2> 里浴室镜子中的倒影，开场时头深深低垂、脸藏在阴影里，镜子里只看得到头顶和耳朵，完全没有正脸；然后他快速地把头抬起来，直到猪脸完全转过来正对镜子、正对镜头，这时候眼睛才抬起来直视镜头，目光阴沉，带着一点闭嘴的浅浅坏笑在引诱观众。整条一个固定镜头，机位锁死、全程不动，不切镜。

retention_analysis:
<Subject 1>（出现在 Shot 1）：完全保留——猪头、粉色带硬毛的皮肤、猪鼻、耷拉的耳朵、橄榄绿飞行员夹克和白 T 恤。
<Subject 2>（出现在 Shot 1）：完全保留——橄榄绿墙面、透光的粉橙色窗帘小窗、暖色灯光和水汽雾，在他身后虚化。

detailed_description:
一部发生在中国城市老公寓里的当代黑色喜剧短片，写实电影质感，21:9 宽银幕构图，轻微胶片颗粒。深夜：镜子上方小壁灯的暖琥珀色钨丝灯光从正面照在他脸上，远处身后半透明的粉橙色窗帘透出橙色路灯光，浓重水汽，深橄榄绿的暗部，低调、阴郁。猪头像真实动物一样，完全是实拍特效生物的照片质感。不要字幕。每个角色在画面里只出现一次。
[Shot 1] 固定镜头：平视、正面的 <Subject 1> 近景，是浴室镜子里的倒影，就好像摄影机就是镜子本身。机位锁死，整个镜头完全不动，不推、不拉、不摇、不漂移。开场画面里看不到正脸：他的头深深低着，下巴快抵到胸口，猪脸朝下埋在阴影里，镜子里只看到头顶和耷拉的耳朵，完全没有正脸。他和镜头之间隔着一层蒙了雾的旧镜面，所以脸前面虚虚地浮着淡淡的牙膏点、污渍和水垢，画面右边缘刚好露出一点发乌的黄铜镜框边。身后的房间虚化。然后他用一个快速的动作把头抬起来，脸一下子朝向镜子——这个突然抬头的动作就是观众最先看到的东西——直到头抬平，整张猪脸完全转过来正对镜子、正对镜头，整只猪鼻和两只眼睛都清清楚楚地出现在镜中。头抬到位的那一刻，一双黑色小眼睛才从眉下抬起来迎上镜头；灯光照亮眼睛上沿，脸的下半部分落在阴影里，眼神冷、阴鸷、在打算盘。他的眼睛一直钉在镜头上，不眨眼。嘴角往上提，是一个狡猾的、闭着嘴的浅笑。头抬平、脸正对镜子、眼睛盯着镜头，<Subject 1> (S1)，声音圆润、温暖、略带鼻音的男声，不紧不慢、哄人似的像深夜脱口秀主持人，最后几个字几乎压成耳语：<d>[Chinese] 楼下烧烤开到4点，没人会知道的。</d> 话音一停嘴就闭上。他保持同样的抬头、正面直视镜头的眼神，闭着嘴的笑只在一边嘴角稍微加深一点，始终不张嘴、不露牙，不笑出声。一只耳朵抖了一下，鼻子轻轻呼出一口气。他不再说话，一直这样盯着到镜头结束。

overall_soundscape:
壁灯微弱的电流嗡声；水龙头缓慢滴水；他贴近镜面的轻微呼吸声和一声鼻子轻轻呼气；窗外远处深夜的车流声。

non_diegetic_music:
N/A
```

---

## S2B · 镜2B 摇头拒绝 · 镜中变猪（9 秒）

- **参考图顺序**：`<Picture 1>` = 角色 A（EV 家居睡衣三视图）、`<Picture 2>` = 单一场景（深夜老旧小浴室）、`<Picture 3>` = 角色 B（猪 外出服三视图）

### 送模型提示词（英文六段式）
```text
subject_definitions:
<Subject 1> is EV in <Picture 1>, a slightly heavy-set Chinese man in his late thirties with a very short black buzz cut, wearing faded dusty-blue cotton pajamas with thin white piping on the collar, cuffs and chest pocket, small white buttons, and grey slippers.
<Subject 2> is the cramped old apartment bathroom late at night in <Picture 2>: dull olive-green painted walls above a band of small off-white square tiles, a frosted tulip-shaped glass wall sconce on a brass bracket mounted just above a rounded-corner rectangular mirror with a tarnished antique-gold frame and mottled, clouded silvering, a white pedestal sink with a chrome faucet, a toothbrush cup, a bar of soap and a toothpaste tube, a clawfoot bathtub with a white shower curtain, a small window behind a sheer curtain glowing orange from a streetlight, peeling plaster on the right wall, warm lamp light and steam haze in the air.
<Subject 3> is the pig in <Picture 3>, a man's body with the photorealistic head of a pink domestic pig, with a flat wet snout, small clever dark eyes and large floppy ears, wearing an unzipped dark olive-green bomber jacket over a white T-shirt. In this video <Subject 3> is a separate character who takes over <Subject 1>'s place in the mirror: over several seconds <Subject 1> gradually morphs into <Subject 3> in his entirety - the same pink pig head, the same build, the same unzipped dark olive-green bomber jacket over a white T-shirt. He is a different character, not <Subject 1> wearing a pig face.

summary:
[reference generation] The target video opens with <Subject 1> in <Subject 2>, seen in an eye-level side-profile close-up: his head and upper shoulders sit on the left third of the frame facing right in strict profile toward the vertical edge of the bathroom mirror visible on the far right edge of the frame, with a wide expanse of dimly lit bathroom wall between them; he looks toward the mirror with a wary, tense expression and softly murmurs to himself, then a hard cut to a FRONTAL, head-on close-up: the camera looks straight into the bathroom mirror at face level, and the entire frame is nothing but the mirror and the single reflected person inside it - no over-the-shoulder foreground, no view of the room, just the mirror filling the frame; at the start of the second shot, the reflected EV faces the camera directly, shaking his head and murmuring softly to himself; only after he finishes speaking and closes his mouth does he morph quickly in about two seconds — keeping his eyes open the entire time without ever closing them — into a different character - <Subject 3>, the pig, with his pink pig head, his build and his unzipped dark olive-green bomber jacket over a white T-shirt; only after the transformation is completely finished does the pig begin to speak, speaking in a low, sly, tempting voice; he makes no sound at all while the change is still happening. The change is a true morph of one single face and body physically reshaping in place - never a crossfade, never a dissolve, never one figure fading out while another fades in. It is quick and continuous, never instant and never a jump cut. Two shots with one hard cut. The mirror is old, mottled and clouded. Both cameras are locked off, no movement, no cuts within a shot.

retention_analysis:
<Subject 1> (appears in [Shot 1], and as his own reflection at the start of [Shot 2]): fully_preserved - his identity, face, buzz cut, build and dusty-blue pajamas with white piping are retained; his face and hair are dry; in [Shot 2] his whole reflected figure gradually morphs into a different character, <Subject 3>; by the end EV is gone and only the pig remains in the mirror. At every instant only one character is in the frame, and the change is a true in-place morph of that single body, never a crossfade or dissolve.
<Subject 2> (appears in [Shot 1], [Shot 2]): fully_preserved - the olive-green walls, the off-white tile band, the tulip glass sconce, the tarnished gold-framed mirror with its mottled silvering, the white pedestal sink and its small items, the orange-glowing curtained window and the steam haze are retained.
<Subject 3> (appears in [Shot 2] after the gradual transformation, as the character who has taken <Subject 1>'s place in the mirror): fully_preserved - the complete character from <Picture 3> is retained: the photorealistic pink domestic pig head with a flat wet snout, small clever dark eyes and large floppy ears, the man's body, and the unzipped dark olive-green bomber jacket over a white T-shirt. He is a different character from <Subject 1>, never EV in a pig mask, and he wears no pajamas.

detailed_description:
A darkly comic modern-day short film set in an old Chinese city apartment, realistic cinematic look, 21:9 widescreen composition, East Asian Han Chinese face, natural skin tones, light film grain. Late at night: warm amber tungsten light from a small wall lamp, an orange streetlight glowing through a sheer pink-orange curtain, thick steam haze, deep olive-green shadows, low-key and moody. No subtitles or on-screen captions appear. Each character appears only once in any frame.
[Shot 1] An eye-level side-profile close-up of <Subject 1> in <Subject 2>: the camera is positioned at eye level directly to his side in a 90-degree lateral angle, framing only his head, neck, and the very top of his shoulders on the left third of the 21:9 widescreen frame, facing straight to the right in strict side profile. On the far right edge of the frame, the vertical tarnished-gold frame and a sliver of the mottled bathroom mirror are visible. Between <Subject 1> on the left and the mirror edge on the right lies a wide, empty expanse of dimly lit, softly blurred olive-green bathroom wall. Lighting: a warm orange-amber glow from the curtained window behind him on the far left casts a soft warm rim light along the back of his head, ear, neck, and pajama collar, while his side-profile face sits in dim, moody low-key shadow; a soft warm tungsten glow from the mirror lamp gently illuminates the wall right beside the mirror edge on the far right. The camera is completely static: no push-in, no pan, no tilt, and no handheld shake. He looks straight toward the mirror on the right with a wary, coiled, tense expression, brows slightly furrowed; slowly and reluctantly he shakes his head a little from side to side and <Subject 1> (S1) murmurs softly to himself in a low, hesitant voice, as if talking under his breath: <d>[Chinese] 不，我不吃，我不吃。</d> He closes his lips, keeping his eyes fixed on the mirror.
[Shot 2] At 00:04.000, a hard cut to a FRONTAL, head-on close-up: the camera is placed directly in front of the bathroom mirror at face level and looks straight into it, so the entire frame is filled by nothing but the mirror - the old mirror surface and the reflected person inside it, the tarnished antique-gold frame just visible at the edges, the silvering mottled and clouded. THIS IS NOT AN OVER-THE-SHOULDER SHOT. There is no foreground head, no back of anyone's head, no shoulder and no body of any person in front of the camera; there is no view of the room. The ONLY thing in the frame is the mirror, and inside the mirror there is exactly ONE person - <Subject 1> from the chest up, his dry face and dusty-blue pajamas, facing straight toward the camera (a frontal face-on view), filling the mirror. At the very start of this shot, the reflected <Subject 1> (S1) slowly shakes his head from side to side and murmurs softly to himself in the same low, hesitant voice: <d>[Chinese] 我不吃。</d> Exactly as he finishes the line, he stops shaking his head and closes his lips tightly. From that moment on, he says absolutely nothing while changing: his lips remain shut and he stays completely silent from the first instant of the transformation until it is finished. Throughout the entire transformation, he keeps his eyes wide open, staring straight ahead into the mirror — he NEVER closes or shuts his eyes at any point. Then, quickly, over about two seconds, the reflected man's face physically pushes into a pig's face in clear, separate, visible stages, one feature at a time:
- FIRST THE NOSE: his nose juts forward and protrudes out from the center of his face, growing longer and swelling at the tip, the skin turning pink, until it becomes a broad, wet, flat pink pig snout sticking out toward the glass.
- THEN THE EYES: his eyes stay wide open the entire time and never blink shut or close; they shrink rapidly smaller and narrower, the dark pupils dwindling to two tiny glinting beads set deep in the swelling pink flesh, still open and staring straight ahead.
- THEN THE FACE GROWS BIGGER: his whole face puffs up and expands visibly larger and wider, the cheeks and jaw ballooning outward into heavy rounded pig jowls, pushing the features apart.
- THEN THE EARS: two ears sprout from the sides of his head and grow outward and downward into large floppy pig ears.
Stage by stage the skin turns pink and the head takes on the photorealistic pink domestic pig head of <Subject 3>. Each feature change is an unmistakable physical protrusion, shrinkage, swelling or growth happening on the SAME head - you clearly see the nose push out, the eyes get smaller, the face swell bigger and the ears grow in, in that order. In step with the face, his body and dusty-blue pajamas slowly reshape into <Subject 3>'s build and his unzipped dark olive-green bomber jacket over a white T-shirt.
This must be a true morphological transformation (a morph): ONE single continuous face and body physically reshaping in place, the features pushing out, shrinking, swelling and sprouting on the same head and the same torso, with every intermediate frame showing the same creature caught mid-change - never two separate characters trading places. The whole change is quick and brisk but smooth and continuous: face, body and clothing melt and reform in place, so the audience WATCHES each feature turn into a pig's one at a time. Absolutely NOT a crossfade, NOT a dissolve, NOT one figure fading out while another fades in, no ghosting, no double exposure, no overlapping or superimposed faces, and never a jump cut or a hard swap to another character. At every moment there is exactly one character in the mirror, the same one continuously changing - first EV, then the pig, with no instant in between when both are visible or neither is visible. The fogged old glass keeps the edges of the reflection slightly soft, but every stage of the transformation and the final complete pig character stay clearly readable. Only when the change is completely finished does <Subject 3> (S2) open his mouth and begin to speak; he leans a little toward the glass and says in a low, sly, tempting voice: <d>[Chinese] 听说他们今天有新品，还打折。</d> The camera stays locked off to the end, no movement, no cut within the shot.

overall_soundscape:
His low, hesitant whisper and a small shaky breath in Shot 1; then, during the entire transformation, complete silence - the character does not speak, whisper or move his lips at all; the faint hum of the wall lamp; only after the transformation finishes, a lower, slyer voice with a hint of a chuckle.

non_diegetic_music:
N/A
```

### 中文对照（仅给人看，不送模型）
```text
subject_definitions:
<Subject 1> 是 <Picture 1> 里的 EV：微胖的中国男人，三十七八岁，很短的黑色寸头，穿褪色的灰蓝色棉质睡衣，领口、袖口和胸前口袋有细白滚边，小白扣子，灰色拖鞋。
<Subject 2> 是 <Picture 2> 里深夜的老旧小浴室：墙面刷着暗橄榄绿，下半截是一圈米白色小方砖；一盏磨砂郁金香形玻璃壁灯装在黄铜灯座上，就挂在镜子正上方；镜子是圆角长方形，旧金色边框发乌，镜面水银斑驳发雾；白色立柱洗手盆配镀铬龙头，上面放着牙刷杯、一块肥皂和一支牙膏；一只带脚的浴缸挂着白浴帘；一扇小窗隔着薄纱帘被路灯映成橙色；右侧墙面墙皮剥落；暖色灯光，空气里有水汽雾。
<Subject 3> 是 <Picture 3> 里的猪：人的身体配一颗照片般写实的粉红色家猪头，扁而湿润的猪鼻、小而机灵的黑眼睛、大大的耷拉耳朵，穿一件敞开的深橄榄绿飞行夹克，里面是白 T 恤。本片中 <Subject 3> 是接管镜面的另一个角色：镜里的 EV 在几秒里渐渐变成完整的 <Subject 3>——同样的粉红猪头、同样的体型、同样的飞行夹克和白 T 恤。这是另一个角色，不是 EV 戴了个猪面具。

summary:
[参考生成] 目标视频开头是 <Subject 1> 在 <Subject 2> 里的平视正侧面特写：他的头部和肩颈位于画面左侧三分之一处、正侧脸朝右望向画面最右侧边缘露出的浴室镜子竖直边框，中间留出大片昏暗虚化的浴室墙面；他神情警惕而紧绷地盯着右侧镜子，低声喃喃自语；然后硬切到正面、正对镜子的特写：摄影机在镜子正前方、与脸同高，直直拍进镜子里，整个画面除了这面镜子和镜里那一个人什么都没有——不是过肩镜头，没有前景的人头、后脑勺、肩膀或身体，也看不到房间；第二个镜头开头，镜里只有单独一个 EV 正面对着镜头，一边轻轻摇头一边低声喃喃自语；等他说完闭嘴后，才在两秒左右、明显更快地渐渐变成另一个角色——而且整个变化过程中他始终睁着眼睛、绝不闭眼——成为——<Subject 3> 那只猪，粉红猪头、体型、敞开的深橄榄绿飞行夹克和白 T 恤全都变过去；只有等变身完全结束之后猪才开口，用低沉狡黠、充满诱惑的声音开口；变身过程中角色不出任何声音。这是同一张脸、同一个身体在原地的真正形变（morph），绝不是叠化、不是淡出淡入、不是一个形象淡出另一个淡入；变化较快但平滑连续，绝不是突然一下，也不是跳切。两个镜头，一次硬切。镜面又旧又斑驳发雾。两个镜头都是固定机位，镜头一动不动，镜头内部不切。

retention_analysis:
<Subject 1>（出现在 [Shot 1]，以及 [Shot 2] 开头他自己的倒影）：fully_preserved —— 保留他的身份、脸、寸头、体型和带白滚边的灰蓝色睡衣；脸和头发是干的；[Shot 2] 里他镜中的整个人影渐渐变成另一个角色 <Subject 3>；变完之后镜子里只剩猪，EV 消失。任何时刻画面里都只有一个角色，而且是同一个身体在原地的真正形变（morph），不是叠化或淡出淡入。
<Subject 2>（出现在 [Shot 1]、[Shot 2]）：fully_preserved —— 保留橄榄绿墙面、米白方砖墙裙、郁金香玻璃壁灯、旧金色边框和斑驳镜面的镜子、白色立柱洗手盆和上面的小物件、透着橙光的纱帘小窗，以及水汽雾。
<Subject 3>（出现在 [Shot 2] 渐变完成之后，是接管镜面的那个角色）：fully_preserved —— 完整保留 <Picture 3> 里的整个角色：照片般写实的粉红家猪头，扁湿猪鼻、小黑眼睛、大耷拉耳，人的体型，以及敞开的深橄榄绿飞行夹克和白 T 恤。他是和 <Subject 1> 完全不同的另一个角色，不是 EV 戴猪面具，身上也不再有睡衣。

detailed_description:
现代黑色幽默短片，设定在中国城市的老旧公寓里，写实电影质感，21:9 宽银幕构图，东亚汉族面孔，自然肤色，轻微胶片颗粒。深夜：小壁灯发出暖琥珀色钨丝灯光，橙色路灯光透过粉橙色薄纱帘，浓重水汽雾，深橄榄绿阴影，低调、压抑。画面不出现字幕或屏幕文字。每个角色在任何画面里只出现一次。
[Shot 1] 平视正侧面特写拍 <Subject 1>：摄影机架在与他眼睛同高的正侧方 90 度机位，仅取他的头部、脖颈和最上方一点肩膀，放在 21:9 宽银幕画面的左侧三分之一处，正侧脸笔直朝向画面右侧。画面最右侧边缘露出浴室镜子发乌的旧金色竖直边框和一小条斑驳镜面。左侧的 <Subject 1> 与右侧镜框之间，是大片空旷、昏暗、柔和虚化的暗橄榄绿浴室墙面。光影：他左后方透光的粉橙窗帘小窗在画面最左侧打出暖橙琥珀色的轮廓光，勾亮他的后脑勺、耳朵边缘、后颈和睡衣领口，他的侧脸处于低调昏暗的阴影中；画面最右侧镜框旁的墙面被镜上方壁灯照出一小片柔和的暖光过渡。机位完全锁死：不推、不拉、不摇、不俯仰，没有手持晃动。他正眼盯着右侧的镜子，眉头微皱，一副警惕、紧绷、像在硬撑着的样子；他很慢、很不情愿地轻轻左右摇了摇头，<Subject 1> (S1) 低声犹豫地喃喃自语道：<d>[Chinese] 不，我不吃，我不吃。</d> 说完闭上嘴，目光依然盯着右侧的镜子。
[Shot 2] 00:04.000 硬切到正面、正对镜子的特写：摄影机架在浴室镜子正前方、与脸同高，直直拍进镜子里，整个画面除了这面镜面和镜里那个人，什么都没有——发乌的旧金色边框只在边缘露一点，镜面水银斑驳发雾。这不是过肩镜头：画面前方没有任何人的头、后脑勺、肩膀或身体挡着，也完全看不到浴室房间。画面里唯一的物体就是这面镜子，镜子里只有单独一个人——<Subject 1> 从胸口往上，干燥的脸和灰蓝色睡衣，正面朝向镜头（正脸视角），占满镜面。这个镜头刚一开始，镜中的 <Subject 1> (S1) 依然微微左右摇着头，用同样低沉犹豫的声音低声喃喃自语：<d>[Chinese] 我不吃。</d> 话音一落，他停下摇头、紧紧闭上嘴唇。从这一刻起，变身过程中他一句话都不说，嘴唇始终紧闭，从第一个变化瞬间到结束全程沉默；而且整个变化过程中他始终睁着眼睛直视前方镜面，绝不闭眼或眨眼闭上。接着，只用两秒左右（速度明显加快），镜中男人的脸一步步、清清楚楚地拱成猪脸，五官一个接一个地变，顺序如下：
第一步·鼻子：他的鼻子从脸中央往前凸出来、拱出去，越拉越长、鼻头越胀越大，皮肤泛成粉红，最后变成一个又宽又湿、朝镜面翘出来的粉红扁猪鼻。
第二步·眼睛：他的眼睛全程保持睁开、绝不闭眼，迅速缩小、变细，黑眼珠缩成镶在鼓起的粉色皮肉里、依然睁着直视前方的两颗又小又亮的眼珠。
第三步·脸变大：整张脸鼓起来、明显胀得又大又宽，脸颊和下巴向外膨成沉甸甸的圆猪腮，把五官都撑开。
第四步·耳朵：头顶两侧冒出两只耳朵，往外、往下长成大大的耷拉猪耳。
一步一步地，皮肤变成粉红，头变成 <Subject 3> 那种照片般写实的粉红家猪头。每一处变化都是在同一颗头上明明白白地凸出、缩小、鼓大、长出——你看得清鼻子拱出来、眼睛变小、脸胀大、耳朵长出来，按这个顺序发生。脸在变的同时，他的身体和灰蓝色睡衣也慢慢重塑成 <Subject 3> 的体型，以及敞开的深橄榄绿飞行夹克和白 T 恤。
这里必须是真正的形变（morph）：同一张脸、同一个身体在原地物理性地重塑，五官在同一颗头、同一个躯干上凸出、缩小、鼓大、长出，中间每一帧都是同一个正在变形的生物、停在变化的半途——绝不是两个不同角色在交换位置。整个变化较快、但平滑连续，让观众能一个一个看着五官变成猪的。绝对不要叠化、不要淡出淡入、不要一个形象淡出同时另一个淡入、不要残影、不要双重曝光、不要两张脸重叠或叠印，也不是突然一下、不是瞬间切换、不是跳切、更不是硬换成另一个角色。任何时刻镜子里都只有恰好一个角色，而且是同一个角色在连续变化——先是 EV，然后是猪，中间没有任何一帧是两个都可见或两个都不可见。发雾的旧玻璃让倒影边缘略微发虚，但变身的每一步和最后完整的猪角色都要清清楚楚看得见。只有等变身完全结束之后，<Subject 3> (S2) 才开口说话；他朝镜面稍微凑近一点，用低沉、狡黠、诱惑的声音说：<d>[Chinese] 听说他们今天有新品，还打折。</d> 镜头一直锁死到结束，一动不动，镜头内部不切。

overall_soundscape:
镜 1 与镜 2 开头他低声犹豫的喃喃自语和一声轻轻发抖的吸气；进入变身之后全程完全沉默——不说话、不低语、嘴唇不动；壁灯微弱的电流嗡声；只有变完之后猪才开口，换成更低、更狡黠的嗓音，带一点坏笑的气声。

non_diegetic_music:
N/A
```

---

## S3 · 镜3+4 怒吼抡拳 · 砸镜（6 秒）

- **参考图顺序**：`<Picture 1>` = 角色 A（EV 家居睡衣三视图）、`<Picture 2>` = 单一场景（深夜老旧小浴室）

### 送模型提示词（英文六段式）
```text
subject_definitions:
<Subject 1> is EV in <Picture 1>, a slightly heavy-set Chinese man in his late thirties with a very short black buzz cut, wearing faded dusty-blue cotton pajamas with thin white piping on the collar, cuffs and chest pocket, small white buttons, and grey slippers.
<Subject 2> is the cramped old apartment bathroom late at night in <Picture 2>: dull olive-green painted walls above a band of small off-white square tiles, a frosted tulip-shaped glass wall sconce on a brass bracket mounted just above a rounded-corner rectangular mirror with a tarnished antique-gold frame and mottled, clouded silvering, a white pedestal sink with a chrome faucet, a toothbrush cup, a bar of soap and a toothpaste tube, a clawfoot bathtub with a white shower curtain, a small window behind a sheer curtain glowing orange from a streetlight, peeling plaster on the right wall, warm lamp light and steam haze in the air.

summary:
[reference generation] The target video shows <Subject 1> in <Subject 2> exploding in anger at the mirror, shouting and swinging his fist, then the fist smashing into the mirror and immediately pulling away, leaving the glass shattered into a spiderweb of radial cracks that the camera holds on. The mirror reflects only <Subject 1> himself. Two shots with a hard cut: a low-angle side shot of <Subject 1>, then a static over-the-shoulder insert pushed in close to the mirror — the mirror dominates the frame, with just a sliver of <Subject 1>'s own buzz-cut head and shoulder visible in the immediate foreground, and his reflection in the damaged, clouded glass blurred and indistinct.

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 2]): fully_preserved - his identity, face, buzz cut, build and dusty-blue pajamas with white piping are retained; his face and hair are dry; in [Shot 2] he is seen as a sliver of the back of his own head and one shoulder in the immediate foreground, as his fist, and as a blurred, indistinct reflection in the cracked mirror.
<Subject 2> (appears in [Shot 1], [Shot 2]): fully_preserved - the olive-green walls, the off-white tile band, the tulip glass sconce, the tarnished gold-framed mirror with its mottled silvering, the white pedestal sink and its small items, the orange-glowing curtained window and the steam haze are retained.

detailed_description:
A darkly comic modern-day short film set in an old Chinese city apartment, realistic cinematic look, 21:9 widescreen composition, East Asian Han Chinese face, natural skin tones, light film grain. Late at night: warm amber tungsten light from a small wall lamp, an orange streetlight glowing through a sheer pink-orange curtain, thick steam haze, deep olive-green shadows, low-key and moody. No subtitles or on-screen captions appear. Each character appears only once in any frame.
[Shot 1] An extreme low-angle medium shot from near the floor looking up at <Subject 1> in side profile, standing at the white pedestal sink and facing screen right toward the mirror just off-screen; the dim olive-green wall rises behind him, the frosted tulip glass sconce glows at the upper right edge of the frame above the unseen mirror, the orange-glowing curtained window is a soft blur in the background on the left, and haze drifts through the warm light. The camera is static and shakes slightly as his anger builds. He grips the edge of the sink, his shoulders rise, his face twists and reddens, the veins on his neck stand out, and he leans forward toward the mirror. <Subject 1> (S1), in a mid-low male voice cracking into a hoarse, furious shout, fast and breathless, says: <d>[Chinese] 我说了不吃，你不要再诱惑我了！</d> The instant the last word leaves his mouth his lips clench, he draws his right fist back past his ear and swings it hard toward the mirror, his arm sweeping through the frame in a heavy motion blur.
[Shot 2] At 00:03.500, the shot cuts to a static over-the-shoulder insert: the camera has been pushed forward close up to the tarnished antique-gold-framed mirror above the sink, looking at the mirror over <Subject 1>'s near shoulder, so the mirror now dominates the frame, filling nearly all of it, the tulip glass sconce glowing at the top edge and the chrome faucet just visible at the bottom edge. In the immediate foreground, at the lower side of the frame, we see only a tiny sliver of <Subject 1>'s own buzz-cut head from behind and the edge of one shoulder in the dusty-blue pajamas — just enough to read as an over-the-shoulder shot, without blocking the mirror. The glass was already clouded and mottled before, and now that it has been smashed, the figure reflected in the damaged mirror is blurred and indistinct: it is <Subject 1> himself, the same man from Shot 1, his red furious face in the dusty-blue pajamas, but his features are soft, murky and out of focus, fragmented by the old silvering and the cracks — not anyone else, and never a sharp clear face. His fist enters from the lower left edge and slams into the center of the glass; on impact the mirror bursts into a spiderweb of radial cracks spreading out from the point of the blow, a few small shards glinting in the lamp light. In the same instant the fist pulls straight back and leaves the frame, so the fist is on screen only for a split second. For the rest of the shot the camera stays completely still and holds on the cracked glass, the sliver of head and shoulder in the foreground unmoving, the fine cracks still creeping outward and settling, the warm sconce light catching each fracture line, and <Subject 1>'s blurred reflected face split into many slightly offset fragments, his heavy breathing visible only as a faint rise and fall of his reflected shoulders. No one speaks.

overall_soundscape:
His heavy, ragged breathing; a whoosh of the swinging arm; a sharp crunch and crack of breaking glass, then a thin lingering creak as the cracks settle, a few tiny shards tinkling into the sink; the faint hum of the wall lamp.

non_diegetic_music:
N/A
```

### 中文对照（仅给人看，不送模型）
```text
subject_definitions:
<Subject 1> 是 <Picture 1> 里的 EV：微胖的中国男人，三十七八岁，很短的黑色寸头，穿褪色的灰蓝色棉质睡衣，领口、袖口和胸前口袋有细白滚边，小白扣子，灰色拖鞋。
<Subject 2> 是 <Picture 2> 里深夜的老旧小浴室：墙面刷着暗橄榄绿，下半截是一圈米白色小方砖；一盏磨砂郁金香形玻璃壁灯装在黄铜灯座上，就挂在镜子正上方；镜子是圆角长方形，旧金色边框发乌，镜面水银斑驳发雾；白色立柱洗手盆配镀铬龙头，上面放着牙刷杯、一块肥皂和一支牙膏；一只带脚的浴缸挂着白浴帘；一扇小窗隔着薄纱帘被路灯映成橙色；右侧墙面墙皮剥落；暖色灯光，空气里有水汽雾。

summary:
[reference generation] 目标视频：<Subject 1> 在 <Subject 2> 里对着镜子暴怒，吼叫着抡起拳头，拳头砸进镜子后立刻收回，镜面裂成放射状的蛛网纹，镜头停在碎镜上。镜子里映出的只有 <Subject 1> 自己。两个镜头，硬切：先是 <Subject 1> 的低机位侧面镜头，再切到往前推近、贴到镜子前的固定过肩插入镜头——镜子占满画面大半，画面最近处只露出 <Subject 1> 自己一丁点后脑勺和肩膀；被砸坏、本来就发雾的镜面里，他的倒影模糊不清。

retention_analysis:
<Subject 1>（出现在 [Shot 1]、[Shot 2]）：fully_preserved —— 保留他的身份、脸、寸头、体型和带白滚边的灰蓝色睡衣；脸和头发是干的；[Shot 2] 里只看到画面最近处他自己的一点后脑勺和一侧肩膀、他的拳头，以及碎镜里模糊不清的倒影。
<Subject 2>（出现在 [Shot 1]、[Shot 2]）：fully_preserved —— 保留橄榄绿墙面、米白方砖墙裙、郁金香玻璃壁灯、旧金色边框和斑驳镜面的镜子、白色立柱洗手盆和上面的小物件、透着橙光的纱帘小窗，以及水汽雾。

detailed_description:
暗黑喜剧风格的当代短片，故事发生在中国城市的老旧公寓里，写实电影质感，21:9 宽银幕构图，东亚汉族面孔，自然肤色，轻微胶片颗粒。深夜：小壁灯发出暖琥珀色钨丝灯光，橙色路灯光透过粉橙色薄纱帘，浓重水汽雾，深橄榄绿阴影，低调、压抑。画面不出现字幕或屏幕文字。每个角色在任何画面里只出现一次。
[Shot 1] 极低机位中景，机器贴近地面往上拍 <Subject 1> 的侧脸：他站在白色立柱洗手盆前，面朝画右、对着画外的镜子；身后是昏暗的橄榄绿墙面，郁金香玻璃壁灯在画面右上边缘发光（在画外那面镜子的上方），左侧背景里透着橙光的纱帘小窗虚成一片，水汽在暖光里飘。机位固定，随着他的怒气上涨轻微晃动。他攥住洗手盆边沿，肩膀耸起，脸扭曲涨红，脖子上青筋暴起，身子朝镜子压过去。<Subject 1> (S1)，中低男声嘶哑破音地怒吼，又快又喘，说：<d>[Chinese] 我说了不吃，你不要再诱惑我了！</d> 最后一个字出口的瞬间他嘴唇咬紧，右拳往后拉过耳边，狠狠朝镜子抡过去，手臂带着重重的动态模糊扫过画面。
[Shot 2] 00:03.500 硬切到一个固定过肩插入镜头：机位已经往前推近、贴到洗手盆上方那面旧金色边框镜子前，隔着 <Subject 1> 的近侧肩膀看向镜子，镜子占满画面大半，郁金香玻璃壁灯在画面上边缘发光，镀铬龙头刚好露在下边缘。画面最近处、靠下的位置，只露出 <Subject 1> 自己一丁点寸头后脑勺和一侧肩膀的边（穿灰蓝色睡衣），刚够看出是个过肩镜头，不挡住镜子。镜面本来就斑驳发雾，现在被砸坏了，镜子里那个人影模糊不清：是 <Subject 1> 自己，就是 Shot 1 里那个人，他涨红暴怒的脸、灰蓝色睡衣，但五官是虚的、发浑、不聚焦，被旧水银斑和裂纹打碎——不是别人，也绝不是清晰锐利的脸。他的拳头从左下边缘伸进来，砸中镜面正中；一砸下去，镜子从落点炸开放射状的蛛网裂纹，几块小碎片在灯光里闪了一下。同一瞬间拳头直直收回、出画，拳头在画面里只停留一刹那。之后镜头纹丝不动，停在碎镜上，前景那一点后脑勺和肩膀也不动，细裂纹还在往外爬、慢慢定住，壁灯的暖光照亮每一道裂痕，<Subject 1> 那张模糊的倒影脸被切成许多略微错位的碎块，粗重的喘息只表现为倒影里肩膀微微起伏。没有人说话。

overall_soundscape:
他粗重、急促的喘息；手臂抡过去的呼的一声；玻璃碎裂的清脆咔嚓声，接着是裂纹定住时一声细长的嘎吱，几粒小碎片叮叮落进洗手盆；壁灯微弱的电流嗡声。

non_diegetic_music:
N/A
```

---

## S5 · 镜5+6 猪EV端详 · 碎镜群猪（8 秒）

- **参考图顺序**：`<Picture 1>` = 角色 B（猪 外出服三视图）、`<Picture 2>` = 单一场景（深夜老旧小浴室）

### 送模型提示词（英文六段式）
```text
subject_definitions:
<Subject 1> is the pig in <Picture 1>, a man's body with the photorealistic head of a pink domestic pig, with a flat wet snout, small clever dark eyes and large floppy ears, wearing an unzipped dark olive-green bomber jacket over a white T-shirt.
<Subject 2> is the cramped old apartment bathroom late at night in <Picture 2>: dull olive-green damp walls, an old white pedestal sink under a small brass-framed mirror, warm lamp light and steam haze in the air.

summary:
[reference generation] The target video shows <Subject 1> standing in front of the shattered mirror in <Subject 2>, studying his reflection with growing delight, then the shattered mirror showing blurred, hard-to-read reflections of the same pig behind a dense spiderweb of cracks. <Subject 1> is the only character, and there is no human face anywhere. Two shots with a hard cut: a side close-up of <Subject 1>, then an over-the-shoulder shot of the cracked mirror.

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 2]): fully_preserved - the pig head, pink bristly skin, snout, eyes, floppy ears, olive-green bomber jacket, white T-shirt, crossbody bag and silver chain are retained.
<Subject 2> (appears in [Shot 1], [Shot 2]): fully_preserved - the olive-green walls, the brass-framed mirror now cracked, the white sink, the warm lamp light and the steam haze are retained.

detailed_description:
A darkly comic modern-day short film set in an old Chinese city apartment, realistic cinematic look, 21:9 widescreen composition, light film grain. Late at night: warm amber tungsten light from a small wall lamp, an orange streetlight glowing through a sheer pink-orange curtain, thick steam haze, deep olive-green shadows, low-key and moody. The pig head looks like a real animal, a completely photographic practical creature effect. No subtitles or on-screen captions appear. <Subject 1> is the only character; there is no human face anywhere in the video, neither in the room nor in any reflection. Each character appears only once in any frame; in Shot 2 the many pig faces are only reflections in the broken mirror.
[Shot 1] A static close-up of <Subject 1> in side profile from the shoulders up, facing screen right toward the mirror, his pig head positioned clearly toward the left of the frame (around the left third), leaving noticeably more empty space on the right, warm lamp light raking across the pink skin of his face and snout, the plain olive-green wall soft and out of focus filling the right side of the frame, the tarnished brass edge of the mirror frame just visible at the far right edge. The collar of the olive-green bomber jacket shows at his thick pink neck. He leans in a little, tilts his pig head slowly one way and then the other, his small dark eyes moving from shard to shard as he studies the cracked mirror, his snout twitching, and the corner of his mouth curls up. <Subject 1> (S1), in a smooth, warm, slightly nasal male voice, unhurried and amused like a late-night talk-show host, says: <d>[Chinese] 现在好多个你啊。</d> He closes his mouth, his grin widens, and his ears give a small flick.
[Shot 2] At 00:04.000, the shot cuts to a static over-the-shoulder shot from behind <Subject 1>, the same pig from Shot 1: the back of his pink pig head, one floppy ear and the shoulder of the olive-green bomber jacket fill the lower-left foreground, large, dark and out of focus. The brass-framed mirror hangs to the left of center in the frame, and its left border is completely hidden from view, blocked by the pig's head and shoulder in the foreground — only the top, right and bottom of the mirror frame can be seen, no left edge. The mirror is shattered into a dense spiderweb of cracks radiating from a point of impact, irregular web-like shards of glass; the cracks, the steam haze and the dim amber light make everything inside the mirror soft and blurred, so that the features of the reflection are indistinct and cannot be clearly made out — you cannot clearly see who or what is looking back. Behind the web of cracks there is only a vague, murky shape faintly smiling, its outline broken up and distorted by the shards, never sharp. The reflection is still the same pig head as in Shot 1; under no circumstance does a human face appear anywhere. As he speaks, the blurred reflections shift only slightly. <Subject 1> (S1), lower and more pleased, savoring each word, says: <d>[Chinese] 看来可以吃更多东西了。</d> He closes his mouth; the vague reflection seems to grin a little wider, and one gives a soft snort. Nothing else moves until the end of the shot.

overall_soundscape:
A tap drips slowly; a faint electric hum from the wall lamp; a tiny glass shard slides and tinkles into the sink; a soft, pleased snort; distant late-night traffic.

non_diegetic_music:
N/A
```

### 中文对照（仅给人看，不送模型）
```text
subject_definitions:
<Subject 1> 是 <Picture 1> 里的猪：人的身子、写实的粉色家猪头，湿漉漉的扁鼻子，机灵的小黑眼，耷拉的大耳朵；敞怀的深橄榄绿飞行员夹克，里面白 T 恤。
<Subject 2> 是 <Picture 2> 里深夜的老旧小浴室：受潮的暗橄榄绿墙，旧白瓷立式洗手池上方一面黄铜框小镜子，暖色灯光，空气里有水汽。

summary:
[参考生成] <Subject 1> 站在 <Subject 2> 里砸碎的镜子前，越看自己的倒影越得意；然后是碎镜，蛛网般的密裂纹后面是同一头猪模糊、看不太清的倒影。<Subject 1> 是唯一的角色，任何地方都没有人脸。两个镜头，硬切：<Subject 1> 侧脸近景，然后过肩拍碎镜。

retention_analysis:
<Subject 1>（出现在 Shot 1、Shot 2）：完全保留——猪头、带鬃毛的粉皮、鼻子、眼睛、耷拉耳朵、橄榄绿飞行员夹克、白 T 恤。
<Subject 2>（出现在 Shot 1、Shot 2）：完全保留——橄榄绿墙、已经砸裂的黄铜框镜子、白色洗手池、暖色灯光和水汽。

detailed_description:
带点黑色幽默的现代短片，中国城市老旧公寓，写实电影质感，21:9 宽银幕构图，轻微胶片颗粒。深夜：小壁灯的琥珀色钨丝灯光，粉橙纱帘透进橙色路灯光，浓浓的水汽，暗部是深橄榄绿，低调、压抑。猪头像真动物，完全照片级的实拍特效化妆质感。不要字幕。<Subject 1> 是唯一的角色，屋里和任何倒影里都没有人脸。每个角色在画面里只出现一次；Shot 2 里那么多猪脸都只是碎镜里的倒影。
[Shot 1] <Subject 1> 侧脸近景，肩部以上，固定机位，脸朝画面右侧对着镜子；猪头明显往画面左边挪，放在左侧约三分之一处，右边留出更多空白处；暖色壁灯斜着扫过他粉色的脸和鼻子，画面右侧是虚焦的素橄榄绿墙，最右边缘刚好露出一点发乌的黄铜镜框。粗粗的粉脖子上露出橄榄绿夹克的领子。他姿态沉稳冷静地看着右侧的碎镜，神情从容得意，嘴角微微翘起。<Subject 1> (S1)，男声，顺滑、温和、带点鼻音，不紧不慢、觉得好玩，像深夜脱口秀主持人：<d>[Chinese] 现在好多个你啊。</d>说完闭嘴，笑得更开，耳朵轻轻扇了一下。
[Shot 2] 00:04.000 硬切到过肩镜头，固定机位，从 <Subject 1> 背后拍，就是 Shot 1 那头猪：他粉色的猪头后脑、一只耷拉耳朵和橄榄绿夹克的肩膀占住左下前景，又大又暗、虚焦。黄铜框镜子挂在画面偏左的位置，镜子的左边框被前景的猪头和肩膀完全挡住、看不到，只露出镜框的上、右、下三边，没有左边。镜子从砸击点碎成密密的蛛网裂纹，一片片像蜘蛛网；裂纹、水汽加上昏暗的琥珀灯光，让镜里的影像又软又糊，里面那个倒影五官虚得看不太清，看不清是谁、长什么样。蛛网裂纹后头只有一个模糊昏暗的影子在隐隐地笑，轮廓被碎片切得七零八落、扭曲变形，始终不清晰。倒影仍然是 Shot 1 那同一头猪，任何情况下都不出现人脸。他说话时，模糊的倒影只是微微动一下。<Subject 1> (S1)，声音更低、更得意，一字一字地品：<d>[Chinese] 看来可以吃更多东西了。</d>说完闭嘴；镜里那个模糊的影子笑得更开一点，其中一个轻轻哼了一声。之后直到镜头结束什么都不动。

overall_soundscape:
水龙头慢慢滴水；壁灯微弱的电流嗡声；一小块碎玻璃滑落、叮的一声掉进洗手池；一声满意的轻哼；窗外远处深夜的车声。

non_diegetic_music:
N/A（不要配乐）
```
