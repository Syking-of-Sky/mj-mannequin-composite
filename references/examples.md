# 两条完整示例

这两条是人物类的定稿，覆盖了两个最常见的翻车：老虎比例失控、整张图发灰。写新 prompt 时照着改，不要只抄关键词；换成动物、产品、场景时，按 [`subjects.md`](subjects.md) 第五节的映射表替换主体和负向词。

## 白虎 · 雨巷居中（解决“老虎像猫”的问题）

```text
85mm, eye-level full body shot, centered composition, a full grown adult white tiger with a muscular body standing on all four paws in the middle of a narrow Jiangnan stone alley, a slim adult female faceless matte grey artist mannequin with smooth jointed limbs standing beside its shoulder holding an oil-paper umbrella over herself, hip cocked to one side, one hand resting on the tiger's back, glancing back over her shoulder, graceful S-curve pose, both in the center of the frame with space on both sides, white walls and black tiles on either side, wet flagstones reflecting the light, soft overcast rain light, photorealistic, cinematic --ar 3:2 --style raw --s 100 --no real human, palace, cat, kitten, text, watermark
```

这条对应的修正：

- 老虎写 `full grown adult white tiger with a muscular body`，并放在人偶之前；
- 伞只给人撑（`over herself`），不写“两个都在伞下”；
- 加 `centered composition, space on both sides`，两边留出空间；
- `--no` 里加 `palace, cat, kitten`，防止宫殿化和猫化。

## 维琳娜 · 茶会主视觉（解决“整张图发灰”的问题）

```text
85mm, eye-level, centered composition, a tall slim adult female faceless matte grey artist mannequin with smooth jointed limbs sitting elegantly on a floating ivory and gold Rococo armchair, holding a cobalt blue and white porcelain teacup with a gold rim, a large white folding fan with gold ribs and blue edges in her other hand, a floating teapot, saucers and a tiered gold cake stand drifting around her, a spiral of amber tea swirling in the wind, warm ivory European hall with champagne gold moldings and tall arched windows, soft warm daylight, only the mannequin is matte grey, the rest of the scene in full rich color, photorealistic, cinematic --ar 4:5 --s 200 --no real human, clothing, hair, anime, monochrome, grayscale, clay render, white model, desaturated, text, watermark
```

这条对应的修正：

- 每样东西都写具体颜色：`ivory and gold`、`cobalt blue and white porcelain`、`champagne gold`；
- 加 `only the mannequin is matte grey, the rest of the scene in full rich color`，防止灰色串满全图；
- 没有 `--style raw`，因为要颜色更饱满；`--s 200`；
- `--no` 里显式加 `anime`，防止茶会场景被拉成二次元。
