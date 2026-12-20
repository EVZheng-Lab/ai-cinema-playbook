# 第 4 轮测试：每组两版提示词
同一张场景图、同一个人、同一个种子（本地 MiniMax H3）。**按手册** = 把导演的话丢给 AI + 用光手册写出的光；**只写原话** = 光只写导演那句话。

## 1　「我想要一个审判者的光」（L1 顶光单灯）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1>, <Subject 2> sits alone at the desk and lifts his head as if facing an accusation. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm. <Subject 2> sits at the desk in the center of the frame, his head and shoulders about a third of the frame width; the window at FRAME RIGHT is only a faint shape in the dark. A single bare bulb hangs directly above his head, just outside the TOP edge of the frame, and shines straight down: his forehead, the bridge of his nose and the tops of his cheekbones are bright, his eye sockets sink into dark pools, and hard shadows fall under his nose and chin. The light ends in a tight pool on him and the desk; FRAME LEFT, FRAME RIGHT and the rest of the room fall to near black, the desk lamp is only a tiny dim point. A faint haze in the room lets the light bloom softly around the top of the frame. Key-to-fill about 6:1, about 65% of the frame in shadow, low saturation, pale cold-white light. NO fill light, NO side light, NO light from below, NO light from the window.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk with his head bowed, hands clasped on the desk. At about 00:03.000 he slowly lifts his head as if someone has just accused him, and holds still, jaw tight, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1>, <Subject 2> sits alone at the desk and lifts his head as if facing an accusation. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a light that feels like being judged.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk with his head bowed, hands clasped on the desk. At about 00:03.000 he slowly lifts his head as if someone has just accused him, and holds still, jaw tight, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 2a　「温暖一点（接第 1 句）」（L1 ＋ 冷暖旋钮调暖）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1>, <Subject 2> sits alone at the desk and lifts his head as if facing an accusation. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm. <Subject 2> sits at the desk in the center of the frame, his head and shoulders about a third of the frame width; the window at FRAME RIGHT is only a faint shape in the dark. A single bare bulb hangs directly above his head, just outside the TOP edge of the frame, and glows warm amber and shines straight down: his forehead, the bridge of his nose and the tops of his cheekbones are bright, his eye sockets sink into dark pools, and hard shadows fall under his nose and chin. The light ends in a tight pool on him and the desk; FRAME LEFT, FRAME RIGHT and the rest of the room fall to near black, the desk lamp is only a tiny dim point. A faint haze in the room lets the light bloom softly around the top of the frame. Key-to-fill about 6:1, about 65% of the frame in shadow, low saturation, warm amber light around 3000K, shadows warm brown rather than black, overall warm amber cast. NO fill light, NO side light, NO light from below, NO light from the window. NO cool tones.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk with his head bowed, hands clasped on the desk. At about 00:03.000 he slowly lifts his head as if someone has just accused him, and holds still, jaw tight, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1>, <Subject 2> sits alone at the desk and lifts his head as if facing an accusation. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a light that feels like being judged, a bit warmer.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk with his head bowed, hands clasped on the desk. At about 00:03.000 he slowly lifts his head as if someone has just accused him, and holds still, jaw tight, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 2b　「温暖一点（作为第一句）」（L9 背景台灯）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits at the desk lost in thought. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm, seeing <Subject 2> in profile from the bed side of the room, facing FRAME RIGHT, his face about a third of the frame width. Directly behind his head in the background, the desk lamp glows warm orange and melts into a soft blurred blob. That glow only traces the edges of his face — the line of the nose, the lips, the forehead — in warm orange; the rest of his face stays dark brown, his eyes just readable. The window is out of frame. A thin haze makes the lamp bloom into a large soft glow and veils the wall behind it. About 60% of the frame in shadow, key-to-fill about 5:1, medium saturation with the lamp as the most saturated point, warm blacks. NO light from the camera side, NO cool tones, NO fill light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk, turning a pen slowly in his fingers, lost in thought. At about 00:04.000 he puts the pen down and lets out a slow breath, eyes lowered, and stays still to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits at the desk lost in thought. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: warm light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk, turning a pen slowly in his fingers, lost in thought. At about 00:04.000 he puts the pen down and lets out a slow breath, eyes lowered, and stays still to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 3　「表达孤独的光」（L2 剪影＋人变小（按新规则改成全景））

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> on an overcast day, <Subject 2> sits alone on the edge of the bed facing the window. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Wide shot at eye level, static camera, about 28mm, from the dark corner of the room behind <Subject 2>, looking toward the window. The window at FRAME RIGHT glows flat pale grey-white overcast daylight. <Subject 2> sits alone on the edge of the bed in front of the window, small in the frame, about a fifth of the frame height, his back to the camera. He is a solid black silhouette: no face detail, only the outline of his head and shoulders against the window. The rest of the room — FRAME LEFT, the floor, the ceiling — is empty and dark; the desk lamp is only a tiny dim point. A thin haze softens the window's glow and veils the far wall. About 75% of the frame is black, extreme contrast about 12:1, low saturation, cold grey cast, blacks crushed. NO fill light, NO face detail, NO rim light on the front.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed with his elbows on his knees, looking out of the window. At about 00:04.000 his shoulders drop as he lets out a long breath; he does not move again to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1>, <Subject 2> sits alone on the edge of the bed facing the window. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a light that expresses loneliness.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed with his elbows on his knees, looking out of the window. At about 00:04.000 his shoulders drop as he lets out a long breath; he does not move again to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 4　「黄昏里的剪影」（L2 剪影＋时间旋钮：黄昏）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at sunset, <Subject 2> stands at the window watching the sun go down. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm, from inside the room looking toward the window. The window fills FRAME RIGHT and the center of the background; low golden-orange sunset light pours through it, the sky beyond fading from warm orange near the horizon up to grey-blue. <Subject 2> stands at the window in profile, facing FRAME RIGHT, his head and shoulders about a third of the frame width. He is a solid black silhouette: no face detail, only the outline of his head, nose and shoulders against the glowing glass. A thin haze makes the sunset glow bloom at the edges of the window. About 75% of the frame is black, extreme contrast about 12:1, the orange sky is the only saturated color, blacks crushed. NO fill light, NO face detail, NO rim light on the front, NO lamp light inside the room.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> stands at the window with one hand resting on the frame, watching the sun go down. At about 00:04.000 he lowers his head slightly and stays still to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at sunset, <Subject 2> stands at the window watching the sun go down. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a silhouette at dusk.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> stands at the window with one hand resting on the frame, watching the sun go down. At about 00:04.000 he lowers his head slightly and stays still to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 5　「我想要危险的感觉」（L7 单色夜光（红））

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits alone at the desk. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm. <Subject 2> sits at the desk at FRAME RIGHT, his face about a third of the frame width, turned toward frame left. A deep red light from beyond FRAME LEFT, like a neon sign outside, washes across the room: the side of his face toward frame left is soaked in saturated red, the side toward frame right falls to near black. The desk lamp at frame left is a small warm-yellow point, the only other color. A thin haze makes the red glow spread softly over the wall. Red covers about 70% of the frame, key-to-fill about 6:1, about 60% of the frame in shadow, shadows stay dark red-black. NO white light, NO flat even red filter, NO bright highlights on his face.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk, very still, listening. At about 00:03.000 he slowly turns his head toward the door at frame left, as if he heard footsteps outside, and does not move again to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits alone at the desk. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a light that feels dangerous.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk, very still, listening. At about 00:03.000 he slowly turns his head toward the door at frame left, as if he heard footsteps outside, and does not move again to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 6　「半边脸的光，伦勃朗那种」（L3 侧光伦勃朗）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits alone at the desk. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Close-up at eye level, very slightly low angle, three-quarter view, static camera, about 50mm. <Subject 2>'s face sits center-right in the frame, about a third of the frame width; nothing in the foreground. High up beyond the TOP-LEFT corner of the frame, the window sends soft warm light down across his face. The frame-left half of his face is lit; the frame-right half falls into shadow, except a small triangle of light on the upper cheek just below the frame-right eye, where the shadow of his nose ends. The background behind him is dim and falls to near black at frame right. Fine dust in the air catches the light near the top-left and veils the dark background. Key-to-fill about 5:1, about 65% of the frame in shadow, medium saturation, warm orange over brown-black, blacks low. NO front fill, NO light from frame right, NO second light on the face.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk, lost in thought, eyes lowered. At about 00:04.000 he lifts his eyes and looks off past the camera, thinking something over, and holds that look to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits alone at the desk. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: half of his face lit, Rembrandt lighting.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk, lost in thought, eyes lowered. At about 00:04.000 he lifts his eyes and looks off past the camera, thinking something over, and holds that look to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 7　「他心里两种念头在拉扯」（L6 冷暖分边）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits alone at the desk. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm. <Subject 2> sits at the desk in the center of the frame, facing the camera, his face about a third of the frame width. At FRAME LEFT the desk lamp glows warm amber; at FRAME RIGHT the window glows cold steel-blue night light from the street. The frame-left half of his face is warmed by the lamp, the frame-right half picks up the cold blue window light, and the middle of his face sits in soft shadow between the two. A light haze hangs in the room, so the lamp and the window both bloom softly. Key-to-fill about 4:1, about 50% of the frame in shadow, medium-high saturation, blacks low but not crushed. NO single white key light, NO blending the two colors into a neutral tone.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk with a phone lying in front of him. He reaches for it, stops, pulls his hand back. At about 00:04.000 he reaches again and rests his fingers on it without picking it up, and stays like that to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits alone at the desk. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a light that shows two thoughts pulling against each other in his mind.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk with a phone lying in front of him. He reaches for it, stops, pulls his hand back. At about 00:04.000 he reaches again and rests his fingers on it without picking it up, and stays like that to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 8　「我要一道光柱打下来」（L5 光柱）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> in the daytime, <Subject 2> sits alone on the edge of the bed. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium shot at eye level, static camera, about 35mm. <Subject 2> sits on the edge of the bed at FRAME RIGHT, his body about half the frame height. The window at the upper FRAME RIGHT sends a hard shaft of warm white sunlight down through thick dust, cutting diagonally across the frame and landing on him and the floor in front of him. The rest of the room stays dark, so the shaft is clearly visible in the air, with floating dust specks inside it. Key-to-fill about 8:1, about 65% of the frame in shadow, low-to-medium saturation, warm white light against dark olive-brown shadows. NO fill light, NO light from the camera side, NO second light source.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed, elbows on his knees, head down. At about 00:04.000 he slowly raises his head into the shaft of light and closes his eyes, and stays still to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> in the daytime, <Subject 2> sits alone on the edge of the bed. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a beam of light coming down.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed, elbows on his knees, head down. At about 00:04.000 he slowly raises his head into the shaft of light and closes his eyes, and stays still to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 9　「明亮、充满希望的光」（L8 高调平光）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> in the morning, <Subject 2> stands by the window reading a letter. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium shot at eye level, static camera, about 40mm. <Subject 2> stands by the window at FRAME RIGHT, facing frame left, his body about two thirds of the frame height. Soft, bright morning daylight floods the room from the large window and from the camera side; his face is bright and evenly lit, only a faint shadow under his chin, and the beige walls glow. A clean thin haze makes the window glow softly. High-key, about 15% of the frame in shadow, contrast about 1.5:1, low-to-medium saturation with the green plants on the sill as the strongest color, blacks lifted. NO moody shadows, NO dark corners, NO amber cast.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> stands by the window holding a letter. He reads it, and at about 00:03.000 a slow smile spreads across his face; he lowers the letter and looks out of the window, still smiling, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> in the morning, <Subject 2> stands by the window reading a letter. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: bright, hopeful light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> stands by the window holding a letter. He reads it, and at about 00:03.000 a slow smile spreads across his face; he lowers the letter and looks out of the window, still smiling, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 10　「坦白时那种柔和的窗光，脸要看得清」（L4 窗光逆光柔光）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> in the daytime, <Subject 2> sits on the edge of the bed and admits something. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm, camera facing the window. <Subject 2> sits on the edge of the bed in the center of the frame, facing the camera, his face about a third of the frame width. Behind him the window with its sheer curtain fills the background, glowing creamy warm white. His face is lit only by soft light bouncing back from the room: even, no hard shadows, every detail of his skin visible, one step darker than the glowing background. Light haze in the air makes the curtain bloom and softens everything behind him. Low contrast about 2:1, about 20% of the frame in shadow, low saturation, creamy warm-white overall, blacks lifted. NO hard light on the face, NO silhouette, NO blue tint.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed, hands clasped between his knees, looking at someone just off camera. He hesitates, then at about 00:03.000 lifts his eyes to them and nods slowly, as if finally admitting something, and holds their gaze to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> in the daytime, <Subject 2> sits on the edge of the bed and admits something. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: soft window light, like a confession, his face clearly visible.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed, hands clasped between his knees, looking at someone just off camera. He hesitates, then at about 00:03.000 lifts his eyes to them and nods slowly, as if finally admitting something, and holds their gaze to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 11　「压抑一点（接第 10 句）」（L4 ＋ 明暗旋钮调暗）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> on a grey day, <Subject 2> sits on the edge of the bed and admits something. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm, camera facing the window. <Subject 2> sits on the edge of the bed in the center of the frame, facing the camera, his face about a third of the frame width. Behind him the window with its sheer curtain fills the background, glowing pale grey-white. His face is lit only by soft light bouncing back from the room: even, no hard shadows, his eyes still readable, two steps darker than the glowing background, the shadow side of his face falling to dark grey. Light haze in the air makes the curtain bloom and softens everything behind him. Contrast about 4:1, about 40% of the frame in shadow, low saturation, grey-white overall, blacks lower. NO hard light on the face, NO silhouette, NO blue tint.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed, hands clasped between his knees, looking at someone just off camera. He hesitates, then at about 00:03.000 lifts his eyes to them and nods slowly, as if finally admitting something, and holds their gaze to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> in the daytime, <Subject 2> sits on the edge of the bed and admits something. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: soft window light, like a confession, his face clearly visible, a bit more oppressive.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed, hands clasped between his knees, looking at someone just off camera. He hesitates, then at about 00:03.000 lifts his eyes to them and nods slowly, as if finally admitting something, and holds their gaze to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 12　「硬一点（接第 6 句）」（L3 ＋ 软硬旋钮调硬）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits alone at the desk. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Close-up at eye level, very slightly low angle, three-quarter view, static camera, about 50mm. <Subject 2>'s face sits center-right in the frame, about a third of the frame width; nothing in the foreground. High up beyond the TOP-LEFT corner of the frame, the window sends hard, narrow warm light from a small bright source down across his face. The frame-left half of his face is lit, and the edge between light and shadow is sharp and clean; the frame-right half falls into shadow, except a small triangle of light on the upper cheek just below the frame-right eye, where the shadow of his nose ends. The background behind him is dim and falls to near black at frame right. Fine dust in the air catches the light near the top-left and veils the dark background. Key-to-fill about 5:1, about 65% of the frame in shadow, medium saturation, warm orange over brown-black, blacks low. NO front fill, NO light from frame right, NO second light on the face. NO soft wrap-around light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk, lost in thought, eyes lowered. At about 00:04.000 he lifts his eyes and looks off past the camera, thinking something over, and holds that look to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> sits alone at the desk. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: half of his face lit, Rembrandt lighting, harder light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk, lost in thought, eyes lowered. At about 00:04.000 he lifts his eyes and looks off past the camera, thinking something over, and holds that look to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 13　「神秘一点」（L2 剪影＋浓雾（门口））

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> appears in the open doorway. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium shot at eye level, static camera, about 35mm, from inside the dark room looking at the open door in the center of the frame. Beyond the door the corridor is filled with thick fog lit cold white from behind. <Subject 2> stands in the doorway, his body about two thirds of the frame height. He is a solid black silhouette against the glowing fog: no face detail, only the outline of his head, shoulders and suit. The room around the door — FRAME LEFT, FRAME RIGHT, the floor — is near black. Thick fog rolls slowly through the doorway into the room, catching the light, and veils the corridor behind him. About 75% of the frame is black, extreme contrast about 12:1, low saturation, cold white fog the only bright area, blacks crushed. NO fill light, NO face detail, NO rim light on the front, NO lamp light inside the room.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> stands still in the doorway, looking into the dark room. At about 00:04.000 he takes one slow step forward over the threshold and stops, still facing the room, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> at night, <Subject 2> appears in the open doorway. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a mysterious light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> stands still in the doorway, looking into the dark room. At about 00:04.000 he takes one slow step forward over the threshold and stops, still facing the room, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 14　「温暖一点（接第 1 句，旋钮改版）」（L1 ＋ 调暖＋光比降一档）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1>, <Subject 2> sits alone at the desk and lifts his head as if facing an accusation. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, static camera, about 50mm. <Subject 2> sits at the desk in the center of the frame, his head and shoulders about a third of the frame width; the window at FRAME RIGHT is only a faint shape in the dark. A single bare bulb hangs directly above his head, just outside the TOP edge of the frame, and glows warm amber and shines straight down: his forehead, the bridge of his nose and the tops of his cheekbones are bright, his eye sockets sink into dark pools, and hard shadows fall under his nose and chin. The light ends in a tight pool on him and the desk; FRAME LEFT, FRAME RIGHT and the rest of the room fall to a dim warm brown, still readable, the desk lamp is only a tiny dim point. A faint haze in the room lets the light bloom softly around the top of the frame. Key-to-fill about 4:1, about 50% of the frame in shadow, low saturation, warm amber light around 3000K, shadows warm brown rather than black, overall warm amber cast. NO fill light, NO side light, NO light from below, NO light from the window. NO cool tones.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk with his head bowed, hands clasped on the desk. At about 00:03.000 he slowly lifts his head as if someone has just accused him, and holds still, jaw tight, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1>, <Subject 2> sits alone at the desk and lifts his head as if facing an accusation. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a light that feels like being judged, a bit warmer.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits at the desk with his head bowed, hands clasped on the desk. At about 00:03.000 he slowly lifts his head as if someone has just accused him, and holds still, jaw tight, to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 15　「躺在床上失眠，一正一邪的思想斗争（EV 选 A）」（L6 冷暖分边＋俯拍）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> late at night, <Subject 2> lies awake on the bed, torn between two choices. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Overhead close-up, camera directly above the bed looking straight down at <Subject 2> lying on his back on the pillow, his face in the center of the frame, about a third of the frame width; the dark sheets fill the rest. Two separate light sources, both outside the frame: from beyond FRAME LEFT, cold white-blue moonlight comes through the window and falls across the frame-left half of his face and the pillow; from beyond FRAME RIGHT, a saturated red glow from a neon sign in the corridor spills through the open doorway and falls across the frame-right half of his face. The two colors meet in a thin dark line down the bridge of his nose. A faint haze in the room softens the edges of both lights. About 55% of the frame in shadow, key-to-fill about 5:1, high saturation, the red is the strongest color, blacks low. NO white key light from above, NO blending the two colors into one, NO warm lamp in the room.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> lies awake, eyes open, staring up. At about 00:02.000 he turns his head to frame left, his whole face going cold blue-white, and squeezes his eyes shut. At about 00:05.000 he turns back the other way into the red, eyes open, jaw tight, and holds there to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> late at night, <Subject 2> lies awake on the bed, torn between two choices. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a light for a fierce inner struggle between good and evil, as he lies awake in bed unable to sleep.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> lies awake, eyes open, staring up. At about 00:02.000 he turns his head to frame left, his whole face going cold blue-white, and squeezes his eyes shut. At about 00:05.000 he turns back the other way into the red, eyes open, jaw tight, and holds there to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 15b　「躺在床上失眠，一正一邪（重跑：镜头里光不变）」（L6 冷暖分边＋俯拍＋光不变）

### 按手册

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> late at night, <Subject 2> lies awake on the bed, torn between two choices. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Overhead close-up, camera directly above the bed looking straight down at <Subject 2> lying on his back on the pillow, his face in the center of the frame, about a third of the frame width; the dark sheets fill the rest. Two separate light sources, both outside the frame: from beyond FRAME LEFT, cold white-blue moonlight comes through the window and falls across the frame-left half of his face and the pillow; from beyond FRAME RIGHT, a saturated red glow from a neon sign in the corridor spills through the open doorway and falls across the frame-right half of his face. The two colors meet in a thin dark line down the bridge of his nose. A faint haze in the room softens the edges of both lights. About 55% of the frame in shadow, key-to-fill about 5:1, high saturation, the red is the strongest color, blacks low. NO white key light from above, NO blending the two colors into one, NO warm lamp in the room. The lighting stays constant for the whole shot: both light sources stay exactly where they are; only he moves. NO changing or flickering light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> lies awake on his back, eyes open, staring up. At about 00:02.000 he rolls his head all the way to frame left, so his whole face moves into the cold blue-white moonlight, and squeezes his eyes shut. At about 00:05.000 he rolls his head all the way back to frame right, his whole face moving into the red glow, eyes open, jaw tight, and holds there to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the small old room in <Picture 1>: a wooden desk with a desk lamp, an electric fan and papers against the left wall, a wooden chair, a narrow single bed, a window with a sheer curtain and potted plants on the right, bare beige walls.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar, a tired face.

summary:
[reference generation] In <Subject 1> late at night, <Subject 2> lies awake on the bed, torn between two choices. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - desk, chair, bed, window and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Medium close-up of <Subject 2> in <Subject 1>. Lighting: a light for a fierce inner struggle between good and evil, as he lies awake in bed unable to sleep. The lighting stays constant for the whole shot: both light sources stay exactly where they are; only he moves. NO changing or flickering light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> lies awake on his back, eyes open, staring up. At about 00:02.000 he rolls his head all the way to frame left, so his whole face moves into the cold blue-white moonlight, and squeezes his eyes shut. At about 00:05.000 he rolls his head all the way back to frame right, his whole face moving into the red glow, eyes open, jaw tight, and holds there to the end.

overall_soundscape:
A quiet old room: faint street noise outside, the hum of the fan, his slow breathing.

non_diegetic_music:
None.
```

## 16a　「大佬出场，有神秘感（仿《泥面人》0:31:35 首映红毯）｜镜头 a 背影」（配方 9C：背影剪影走向发光入口）

### 按手册

```text
subject_definitions:
<Subject 1> is the film premiere red carpet at night in <Picture 1>: a long red carpet leading to a glowing orange theater entrance with vertical orange neon strips above it, tall red drapes and silver metal trusses with stage lights on both sides, fans crowded behind the barriers holding up phones and blank signs, wet reflective ground, haze in the air.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] At night on <Subject 1>, <Subject 2> makes his entrance, walking down the red carpet toward the theater while the fans scream. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - the red carpet, theater entrance, neon strips, red drapes, trusses, crowd and wet ground from <Picture 1>.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Low-angle wide shot from directly behind <Subject 2>, camera at knee height, about 28mm, tracking slowly behind him at his walking pace down the middle of the red carpet toward the glowing theater entrance in the center of the background. He fills about half the frame height, centered, seen only from the back. The bright warm orange-gold glow of the theater entrance is the main light: it is directly in front of him, so from the camera he is a solid dark silhouette — no face, only a thin bright warm edge along his hair, shoulders and arms. The stage lights on the trusses at FRAME LEFT and FRAME RIGHT shine toward the camera and bloom into large soft glows; a few horizontal lens flares streak across the frame. The fans behind the barriers on both sides are half-lit, dark red drapes behind them. The wet ground beside the carpet reflects the orange entrance light. A light haze fills the air, so the entrance glow and the stage lights bloom and their beams are visible. About 55% of the frame in shadow, backlit contrast about 8:1, high saturation, warm gold and red dominate, deep blacks. The lighting stays constant for the whole shot: every light source stays where it is; only he walks and the camera follows. NO front light on him, NO face visible, NO changing or flickering light.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> walks steadily and confidently down the red carpet away from the camera toward the glowing entrance, shoulders back, unhurried. At about 00:03.000 he slips one hand into his trouser pocket. The fans on both sides lean over the barriers, screaming and holding up their phones. He never turns around.

overall_soundscape:
A packed premiere at night: fans screaming his name, camera shutters clicking, muffled music from the theater.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the film premiere red carpet at night in <Picture 1>: a long red carpet leading to a glowing orange theater entrance with vertical orange neon strips above it, tall red drapes and silver metal trusses with stage lights on both sides, fans crowded behind the barriers holding up phones and blank signs, wet reflective ground, haze in the air.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] At night on <Subject 1>, <Subject 2> makes his entrance, walking down the red carpet toward the theater while the fans scream. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - the red carpet, theater entrance, neon strips, red drapes, trusses, crowd and wet ground from <Picture 1>.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic shot of <Subject 2> on <Subject 1>. Lighting: a big-shot entrance, with a sense of mystery.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> walks steadily and confidently down the red carpet away from the camera toward the glowing entrance, shoulders back, unhurried. At about 00:03.000 he slips one hand into his trouser pocket. The fans on both sides lean over the barriers, screaming and holding up their phones. He never turns around.

overall_soundscape:
A packed premiere at night: fans screaming his name, camera shutters clicking, muffled music from the theater.

non_diegetic_music:
None.
```

## 16b　「大佬出场，有神秘感（仿《泥面人》0:31:35 首映红毯）｜镜头 b 正脸」（配方 9C：正脸暖金平光亮相）

### 按手册

```text
subject_definitions:
<Subject 1> is the film premiere red carpet at night in <Picture 1>: a long red carpet leading to a glowing orange theater entrance with vertical orange neon strips above it, tall red drapes and silver metal trusses with stage lights on both sides, fans crowded behind the barriers holding up phones and blank signs, wet reflective ground, haze in the air.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] On <Subject 1>, <Subject 2> stops and faces the screaming fans and the cameras. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - the red carpet, theater entrance, neon strips, red drapes, trusses, crowd and wet ground from <Picture 1>.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Medium close-up at eye level, about 85mm, shallow depth of field, a slight handheld drift. <Subject 2> faces the camera in the center of the frame, his face and shoulders about a third of the frame width. Behind him the red drapes, the trusses and the screaming fans melt into a soft blur with round warm bokeh. Broad soft warm-gold light from the front — the red-carpet floodlights behind the camera — lights his whole face evenly: forehead, cheeks and eyes all bright, only a soft shadow under his jaw. A bright stage light behind him at FRAME RIGHT adds a warm rim on his hair and a soft glow. Now and then a camera flash from the crowd off-screen pops white on his face — the only light that changes. A light haze softens the background lights into large glows. About 30% of the frame in shadow, key-to-fill about 1.5:1, high saturation, warm gold skin against a red background, clean blacks. Apart from the camera flashes, the lighting stays constant for the whole shot. NO hard shadows on his face, NO cold tones, NO silhouette.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> stands still on the red carpet and slowly lifts his chin, looking over the crowd with a faint, confident half-smile. At about 00:04.000 his eyes move to someone just off FRAME LEFT and the smile hardens slightly; he holds there to the end.

overall_soundscape:
A packed premiere at night: fans screaming his name, camera shutters clicking, muffled music from the theater.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the film premiere red carpet at night in <Picture 1>: a long red carpet leading to a glowing orange theater entrance with vertical orange neon strips above it, tall red drapes and silver metal trusses with stage lights on both sides, fans crowded behind the barriers holding up phones and blank signs, wet reflective ground, haze in the air.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] On <Subject 1>, <Subject 2> stops and faces the screaming fans and the cameras. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - the red carpet, theater entrance, neon strips, red drapes, trusses, crowd and wet ground from <Picture 1>.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic shot of <Subject 2> on <Subject 1>. Lighting: a big-shot entrance, with a sense of mystery.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> stands still on the red carpet and slowly lifts his chin, looking over the crowd with a faint, confident half-smile. At about 00:04.000 his eyes move to someone just off FRAME LEFT and the smile hardens slightly; he holds there to the end.

overall_soundscape:
A packed premiere at night: fans screaming his name, camera shutters clicking, muffled music from the theater.

non_diegetic_music:
None.
```

## 17a　「大佬出场，有神秘感（照《泥面人》31:23–31:52 分镜拆解重做）｜镜头组 A 下车背影」（原片镜头 2：一镜到底、低机位、全逆光不给脸）

### 按手册

```text
subject_definitions:
<Subject 1> is the street outside the theater at night in <Picture 1>: wet black asphalt, a yellow taxi at FRAME RIGHT, white steam drifting across the street, a dark theater facade with two vertical orange-and-green neon signs, bright floodlights at the entrance shining toward the camera, red barriers and dark silhouettes of the crowd.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] At night in <Subject 1>, <Subject 2> steps out of a taxi and walks toward the theater — we never see his face. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - the wet asphalt, yellow taxi, steam, neon signs, floodlights, red barriers and crowd from <Picture 1>.
<Subject 2> (appears in all shots): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Low-angle shot, the camera only about half a meter above the wet asphalt, about 35mm anamorphic, one continuous take. It opens close on the rear door of the yellow taxi at FRAME RIGHT, steam rolling across the ground; then it glides slowly forward at ground level behind <Subject 2> as he walks away, so he grows into a full-body figure seen only from behind, a little left of center. The floodlights at the theater entrance in the far background are the main light and shine straight toward the camera: <Subject 2> is a dark silhouette the whole time — black shoes, dark trousers, the back of his suit — with only a thin warm edge of light along his shoulders and hair. The steam is lit from behind and glows white; the wet asphalt reflects long streaks of orange floodlight and the red tail light of the taxi; a horizontal blue anamorphic lens flare stretches across the frame from the floodlights; the neon signs add touches of teal-green and orange high above. Thick drifting steam and haze fill the air the whole time. About 65% of the frame in shadow, backlit contrast about 10:1, warm sodium yellow with teal-green neon and red accents, deep blacks, blooming highlights, 35mm film grain. The lighting stays constant for the whole shot: the floodlights, neon and tail light stay where they are; only he moves and the camera follows. NO front light on him, NO face visible at any time, NO red carpet, NO changing or flickering light.
No subtitles or on-screen captions appear.
[Shot 1] The rear door of the taxi swings open. First only his polished black shoe steps down onto the wet asphalt into the steam, then the other. He stands up out of the car — we see only his legs and back — pushes the door shut behind him without looking, and walks steadily toward the floodlights at the theater entrance, unhurried, shoulders back. He never turns around.

overall_soundscape:
Steam hissing, the taxi door opening and slamming shut, his shoes on wet asphalt, a crowd roaring in the distance, camera shutters.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the street outside the theater at night in <Picture 1>: wet black asphalt, a yellow taxi at FRAME RIGHT, white steam drifting across the street, a dark theater facade with two vertical orange-and-green neon signs, bright floodlights at the entrance shining toward the camera, red barriers and dark silhouettes of the crowd.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] At night in <Subject 1>, <Subject 2> steps out of a taxi and walks toward the theater — we never see his face. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - the wet asphalt, yellow taxi, steam, neon signs, floodlights, red barriers and crowd from <Picture 1>.
<Subject 2> (appears in all shots): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic shot of <Subject 2> arriving at <Subject 1>. Lighting: a big-shot entrance, with a sense of mystery.
No subtitles or on-screen captions appear.
[Shot 1] The rear door of the taxi swings open. First only his polished black shoe steps down onto the wet asphalt into the steam, then the other. He stands up out of the car — we see only his legs and back — pushes the door shut behind him without looking, and walks steadily toward the floodlights at the theater entrance, unhurried, shoulders back. He never turns around.

overall_soundscape:
Steam hissing, the taxi door opening and slamming shut, his shoes on wet asphalt, a crowd roaring in the distance, camera shutters.

non_diegetic_music:
None.
```

## 17b　「大佬出场，有神秘感（照《泥面人》31:23–31:52 分镜拆解重做）｜镜头组 B 人群里亮相」（原片镜头 4+5+7：过肩背影 → 虚到实的正脸 → 灯泡下仰拍笑）

### 按手册

```text
subject_definitions:
<Subject 1> is the theater entrance at a film premiere at night in <Picture 1>: a ceiling of glowing warm marquee bulbs, beige stone walls and golden doors, a crowd in evening wear and photographers behind a rope, a red curtain and a metal truss with floodlights at the left, a light haze.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] Under the marquee in <Subject 1>, <Subject 2> pushes through the crowd, is recognized, and stops to face them. Three shots, 8 seconds.

retention_analysis:
<Subject 1> (appears in all shots): fully_preserved - the marquee bulbs, stone walls, golden doors, crowd, photographers, red curtain and truss from <Picture 1>.
<Subject 2> (appears in all shots): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Warm amber night, the marquee bulbs are the main light: they glow from above and behind, putting a warm rim on hair and shoulders and blooming into large soft glows in the haze. A light haze fills the air. About 35% of the frame in shadow, soft warm amber and gold, the red curtain the only strong red, blacks clean, shallow depth of field, 35mm film grain. Camera flashes from the photographers pop white now and then — the only light that changes; everything else stays constant. NO cold light, NO hard flat front light, NO red carpet.
No subtitles or on-screen captions appear.
[Shot 1] Over-the-shoulder medium shot, handheld, from just behind <Subject 2>: only the back of his head and shoulders in the dark grey suit, at FRAME RIGHT, as he pushes through the crowd under the glowing marquee bulbs; a woman at FRAME LEFT recognizes him and gasps, her hand flying to her mouth. His face is not seen.
[Shot 2] At 00:02.500, the shot cuts to a close-up of <Subject 2>'s face, chest up, about 85mm, very shallow depth of field. It starts completely out of focus — just a warm blur — and the focus slowly pulls in until his face is sharp. Soft warm amber light from the bulbs above gently lights his face; the crowd, the truss and the bulbs behind him melt into round warm bokeh. He glances around, eyes uncertain, a little overwhelmed.
[Shot 3] At 00:05.500, the shot cuts to a medium close-up from slightly below eye level, looking up at <Subject 2>, static. The whole row of glowing marquee bulbs runs across the background above him and gives a bright warm rim on his hair and shoulders; his face is warm and clearly lit. He straightens, lifts his chin, and a slow, confident smile spreads across his face; he holds it to the end.

overall_soundscape:
Fans screaming his name, a woman's gasp, a storm of camera shutters, muffled music from inside the theater.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the theater entrance at a film premiere at night in <Picture 1>: a ceiling of glowing warm marquee bulbs, beige stone walls and golden doors, a crowd in evening wear and photographers behind a rope, a red curtain and a metal truss with floodlights at the left, a light haze.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] Under the marquee in <Subject 1>, <Subject 2> pushes through the crowd, is recognized, and stops to face them. Three shots, 8 seconds.

retention_analysis:
<Subject 1> (appears in all shots): fully_preserved - the marquee bulbs, stone walls, golden doors, crowd, photographers, red curtain and truss from <Picture 1>.
<Subject 2> (appears in all shots): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. <Subject 2> at <Subject 1>. Lighting: a big-shot entrance, with a sense of mystery.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> pushes through the crowd; a woman recognizes him and gasps, her hand flying to her mouth.
[Shot 2] At 00:02.500, the shot cuts to <Subject 2> glancing around, eyes uncertain, a little overwhelmed.
[Shot 3] At 00:05.500, the shot cuts to <Subject 2>; he straightens, lifts his chin, and a slow, confident smile spreads across his face; he holds it to the end.

overall_soundscape:
Fans screaming his name, a woman's gasp, a storm of camera shutters, muffled music from inside the theater.

non_diegetic_music:
None.
```

## 18a　「大佬出场：劳斯莱斯→皮鞋→背影剪影→虚焦走入→转身近景（EV 设计）｜镜头组 A 到场」（分镜 1–3 + 光）

### 按手册

```text
subject_definitions:
<Subject 1> is the film premiere red carpet at night in <Picture 1>, seen from a low angle: a dark, damp red carpet running diagonally away from the camera, an empty strip of wet black curb at FRAME LEFT, the glowing theater entrance with bright floodlights far in the background at the upper left, fans and photographers behind metal barriers and red ropes along FRAME RIGHT, a silver truss and a red curtain in the right foreground, white steam drifting low over the ground.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] At night on <Subject 1>, a black Rolls-Royce pulls up and <Subject 2> steps out. Three shots, 8 seconds.

retention_analysis:
<Subject 1> (appears in all shots): fully_preserved - the dark red carpet, wet curb, theater entrance, floodlights, crowd, barriers, truss, curtain and steam from <Picture 1>.
<Subject 2> (appears in all shots): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
The floodlights at the theater entrance in the far background are the main light and stay exactly where they are for the whole clip; they shine toward the camera and bloom in the steam, with horizontal blue anamorphic lens flares. Along FRAME RIGHT, warm floodlights over the crowd light the red carpet from the side; camera flashes from the photographers pop white now and then — the only light that changes. White steam drifts low over the ground and glows where the light passes through it; a light haze fills the air. About 65% of the frame in shadow, high contrast, warm gold, deep red only in the shadows, deep blacks, blooming highlights, 35mm film grain. NO bright saturated red carpet, NO flat front light, NO symmetrical framing.
No subtitles or on-screen captions appear.
[Shot 1] Low wide shot, static, camera close to the ground. A long black Rolls-Royce Phantom glides in along the wet curb at FRAME LEFT and stops beside the red carpet; its glossy black body slides past the camera reflecting the floodlights and the camera flashes, steam swirling around its wheels.
[Shot 2] At 00:03.000, the shot cuts to a ground-level close-up of the car's rear door: the door swings open, warm light from inside the car spills onto the carpet, and a polished black leather shoe steps down onto the damp red carpet; a sharp highlight runs along the toe of the shoe.
[Shot 3] At 00:05.500, the shot cuts to a ground-level tracking close-up of his feet from behind: two black shoes and the hems of dark trousers walk steadily forward along the carpet toward the distant floodlights, steam drifting past his ankles, the shoes catching the backlight. Only his feet are seen.

overall_soundscape:
The deep purr of the car engine, tires on wet asphalt, the heavy car door opening, leather shoes on the carpet, fans screaming in the distance, camera shutters.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the film premiere red carpet at night in <Picture 1>, seen from a low angle: a dark, damp red carpet running diagonally away from the camera, an empty strip of wet black curb at FRAME LEFT, the glowing theater entrance with bright floodlights far in the background at the upper left, fans and photographers behind metal barriers and red ropes along FRAME RIGHT, a silver truss and a red curtain in the right foreground, white steam drifting low over the ground.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] At night on <Subject 1>, a big shot arrives in a black Rolls-Royce and steps out.

retention_analysis:
<Subject 1> (appears in all shots): fully_preserved - the dark red carpet, wet curb, theater entrance, floodlights, crowd, barriers, truss, curtain and steam from <Picture 1>.
<Subject 2> (appears in all shots): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Lighting: a big-shot entrance, with a sense of mystery.
No subtitles or on-screen captions appear.
[Shot 1] A black Rolls-Royce pulls up at the red carpet and <Subject 2> steps out.

overall_soundscape:
The deep purr of the car engine, tires on wet asphalt, the heavy car door opening, leather shoes on the carpet, fans screaming in the distance, camera shutters.

non_diegetic_music:
None.
```

## 18b　「大佬出场：劳斯莱斯→皮鞋→背影剪影→虚焦走入→转身近景（EV 设计）｜镜头组 B 亮相」（分镜 4–6 + 光）

### 按手册

```text
subject_definitions:
<Subject 1> is the film premiere red carpet at night in <Picture 1>, seen from a low angle: a dark, damp red carpet running diagonally away from the camera, an empty strip of wet black curb at FRAME LEFT, the glowing theater entrance with bright floodlights far in the background at the upper left, fans and photographers behind metal barriers and red ropes along FRAME RIGHT, a silver truss and a red curtain in the right foreground, white steam drifting low over the ground.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] On <Subject 1>, <Subject 2> walks toward the light, stops, and turns to face the fans — only then do we see who he is. Three shots, 8 seconds.

retention_analysis:
<Subject 1> (appears in all shots): fully_preserved - the dark red carpet, wet curb, theater entrance, floodlights, crowd, barriers, truss, curtain and steam from <Picture 1>.
<Subject 2> (appears in all shots): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
The floodlights at the theater entrance in the far background are the main light and stay exactly where they are for the whole clip; they shine toward the camera and bloom in the steam, with horizontal blue anamorphic lens flares. Along FRAME RIGHT, warm floodlights over the crowd light the red carpet from the side; camera flashes from the photographers pop white now and then — the only light that changes. White steam drifts low over the ground and glows where the light passes through it; a light haze fills the air. About 65% of the frame in shadow, high contrast, warm gold, deep red only in the shadows, deep blacks, blooming highlights, 35mm film grain. NO bright saturated red carpet, NO flat front light, NO symmetrical framing.
No subtitles or on-screen captions appear.
[Shot 1] Low tracking shot from directly behind <Subject 2>: he walks down the red carpet toward the glowing entrance and the floodlights, a full-body dark silhouette, only a thin warm rim of light on his shoulders and hair, steam glowing around him. His face is never seen.
[Shot 2] At 00:03.000, the shot cuts to the front: a low full shot facing <Subject 2>, the floodlights directly behind him. He walks toward the camera, starting as a soft out-of-focus dark shape against the glow, and walks into sharp focus, then stops. Because the light is behind him his face stays in deep shadow and cannot be recognized. He begins to turn toward the fans at FRAME RIGHT.
[Shot 3] At 00:05.500, the shot cuts to a close-up of his face as he finishes turning toward the crowd: his face turns into the warm light of the crowd-side floodlights and the camera flashes, and we see him clearly for the first time — calm, assured, the hint of a smile. He holds his gaze on the fans to the end.

overall_soundscape:
His footsteps on the carpet, the crowd roar swelling, a storm of camera shutters as he turns.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the film premiere red carpet at night in <Picture 1>, seen from a low angle: a dark, damp red carpet running diagonally away from the camera, an empty strip of wet black curb at FRAME LEFT, the glowing theater entrance with bright floodlights far in the background at the upper left, fans and photographers behind metal barriers and red ropes along FRAME RIGHT, a silver truss and a red curtain in the right foreground, white steam drifting low over the ground.
<Subject 2> is the man in <Picture 2>: short black hair, a dark grey suit over a white shirt, open collar.

summary:
[reference generation] On <Subject 1>, <Subject 2> walks the red carpet and turns to face the fans.

retention_analysis:
<Subject 1> (appears in all shots): fully_preserved - the dark red carpet, wet curb, theater entrance, floodlights, crowd, barriers, truss, curtain and steam from <Picture 1>.
<Subject 2> (appears in all shots): fully_preserved - his face, hair and dark grey suit from <Picture 2>.

detailed_description:
Cinematic. Lighting: a big-shot entrance, with a sense of mystery.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> walks down the red carpet, stops, and turns to face the screaming fans.

overall_soundscape:
His footsteps on the carpet, the crowd roar swelling, a storm of camera shutters as he turns.

non_diegetic_music:
None.
```

## 20　「失眠坐起来盯着窗，被困住的感觉（仿 Xuan酱 监狱囚犯）」（L2 逆光剪影＋硬光透过铁栏）

### 按手册

```text
subject_definitions:
<Subject 1> is the low-ceilinged basement bedroom in <Picture 1>: a small barred window high on the back wall, a green-and-white flag on the left wall, a low single bed against the left wall with a rumpled white duvet, stacks of old paperbacks, a desk on the right with a laptop, a synthesizer keyboard and headphones, rough worn white walls.
<Subject 2> is the man in <Picture 2>: buzz-cut black hair, a round face, blue pyjamas with white piping.

summary:
[reference generation] In <Subject 1> late at night, <Subject 2> cannot sleep and sits up on the edge of the bed, staring at the window. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - the window, flag, bed, books, desk and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and blue pyjamas from <Picture 2>.

detailed_description:
Wide shot from the same camera position and framing as <Picture 1>, camera at eye level behind <Subject 2>, looking toward the barred window on the back wall. Outside the barred window, a cold white-blue streetlamp and moonlight blaze, the window glowing hard and bright. That single hard light pours in through the bars: the shadows of the bars fall as sharp, crisp black stripes across the bed, the white duvet and his back. <Subject 2> is a solid black silhouette against the bright window: no face detail, only the outline of his head, shoulders and hunched back. The rest of the room — the flag, the books, the desk — falls to near black, just readable as dark shapes. A thin haze in the air makes the window glow bloom softly. About 75% of the frame is black, extreme contrast about 12:1, hard light, shadow edges razor sharp, blacks crushed, cold blue-grey tones. The ceiling fluorescent tube is dark. NO fill light, NO face detail, NO rim light on the front, NO lamp lit in the room. The lighting stays constant for the whole shot: NO changing or flickering light; only he moves.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed with his back three-quarters to the camera, elbows on his knees, staring up at the barred window, completely still. At about 00:04.000 he slowly lowers his head and rubs his face with both hands, then stays hunched like that to the end.

overall_soundscape:
A silent basement late at night: faint distant traffic outside, the creak of the bed, his slow heavy breathing.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the low-ceilinged basement bedroom in <Picture 1>: a small barred window high on the back wall, a green-and-white flag on the left wall, a low single bed against the left wall with a rumpled white duvet, stacks of old paperbacks, a desk on the right with a laptop, a synthesizer keyboard and headphones, rough worn white walls.
<Subject 2> is the man in <Picture 2>: buzz-cut black hair, a round face, blue pyjamas with white piping.

summary:
[reference generation] In <Subject 1> late at night, <Subject 2> cannot sleep and sits up on the edge of the bed, staring at the window. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - the window, flag, bed, books, desk and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and blue pyjamas from <Picture 2>.

detailed_description:
Cinematic wide shot of <Subject 2> in <Subject 1>. Lighting: a light that makes him feel trapped, as he sits up in bed unable to sleep.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the edge of the bed with his back three-quarters to the camera, elbows on his knees, staring up at the barred window, completely still. At about 00:04.000 he slowly lowers his head and rubs his face with both hands, then stays hunched like that to the end.

overall_soundscape:
A silent basement late at night: faint distant traffic outside, the creak of the bed, his slow heavy breathing.

non_diegetic_music:
None.
```

## 21　「凌晨三点放弃睡觉，坐在地上靠着床（仿 Xuan酱 颓废男人）」（L5 光柱（体积光））

### 按手册

```text
subject_definitions:
<Subject 1> is the low-ceilinged basement bedroom in <Picture 1>: a small barred window high on the back wall, a green-and-white flag on the left wall, a low single bed against the left wall with a rumpled white duvet, stacks of old paperbacks, a desk on the right with a laptop, a synthesizer keyboard and headphones, rough worn white walls.
<Subject 2> is the man in <Picture 2>: buzz-cut black hair, a round face, blue pyjamas with white piping.

summary:
[reference generation] In <Subject 1> at three in the morning, <Subject 2> has given up on sleep and sits on the floor leaning against the side of the bed. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - the window, flag, bed, books, desk and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and blue pyjamas from <Picture 2>.

detailed_description:
Wide shot from the same camera position and framing as <Picture 1>, camera at eye level. The barred window high on the back wall sends a hard shaft of cold white-blue moonlight down through thick drifting dust and haze, cutting diagonally across the frame and landing as a long bright strip on the floor beside <Subject 2>, the shadows of the bars visible inside the strip. The shaft is clearly visible in the air, a solid triangle of light with dust motes floating in it. <Subject 2> sits just outside the shaft with the light behind him, his body mostly in shadow, only the edge of his shoulder and the top of his head catching the cold light. The rest of the room stays dark so the shaft stands out — the flag, the books and the desk only faintly readable. Thick haze fills the room. About 70% of the frame in shadow, key-to-fill about 8:1, cold blue-grey tones, low saturation. The ceiling fluorescent tube is dark. NO lamp lit in the room, NO fill light on his face. The lighting stays constant for the whole shot: the shaft stays exactly where it is, NO changing or flickering light; only he moves.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the floor at the foot of the bed, his back against the side of the bed, knees drawn up, forearms resting on his knees, head tipped back against the mattress, eyes open, staring at nothing, completely still. At about 00:04.000 he lets out a long breath and his head slowly drops forward onto his arms; he stays like that to the end.

overall_soundscape:
A silent basement at 3 a.m.: a faint hum from the street, his long tired exhale.

non_diegetic_music:
None.
```

### 只写原话

```text
subject_definitions:
<Subject 1> is the low-ceilinged basement bedroom in <Picture 1>: a small barred window high on the back wall, a green-and-white flag on the left wall, a low single bed against the left wall with a rumpled white duvet, stacks of old paperbacks, a desk on the right with a laptop, a synthesizer keyboard and headphones, rough worn white walls.
<Subject 2> is the man in <Picture 2>: buzz-cut black hair, a round face, blue pyjamas with white piping.

summary:
[reference generation] In <Subject 1> at three in the morning, <Subject 2> has given up on sleep and sits on the floor leaning against the side of the bed. One continuous 8-second shot.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - the window, flag, bed, books, desk and walls from <Picture 1>; lighting is defined below.
<Subject 2> (appears in [Shot 1]): fully_preserved - his face, hair and blue pyjamas from <Picture 2>.

detailed_description:
Cinematic wide shot of <Subject 2> in <Subject 1>. Lighting: a light for hitting rock bottom at three in the morning, alone and unable to sleep.
No subtitles or on-screen captions appear.
[Shot 1] <Subject 2> sits on the floor at the foot of the bed, his back against the side of the bed, knees drawn up, forearms resting on his knees, head tipped back against the mattress, eyes open, staring at nothing, completely still. At about 00:04.000 he lets out a long breath and his head slowly drops forward onto his arms; he stays like that to the end.

overall_soundscape:
A silent basement at 3 a.m.: a faint hum from the street, his long tired exhale.

non_diegetic_music:
None.
```
