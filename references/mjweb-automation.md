# mjweb 批量出图

脚本 `scripts/mj_autopost.py` 走 mjweb 原生异步接口（`/imagine` + `/task/{id}`），一次任务固定出 4 张图。本文是脚本的完整用法与边界；提示词规则仍以 [`../SKILL.md`](../SKILL.md) 为准。

## 配置

默认连接 `http://127.0.0.1:8087`（mjweb 的本地端口）。远程部署用环境变量或本地配置文件：

```bash
export MJ_API_BASE="https://your-mjweb-host/mjapi"
export MJ_API_KEY="your-key"
```

也可以写文件（权限建议 600，且不要提交到 Git）：

```bash
mkdir -p ~/.config/mjweb
printf '%s\n' 'https://your-mjweb-host/mjapi' > ~/.config/mjweb/base
printf '%s\n' 'your-key' > ~/.config/mjweb/api_key
chmod 600 ~/.config/mjweb/api_key
```

- Key 在 mjweb 后台创建；owner 主 Key 在服务器 `/home/admin/mjweb/api_key`。
- 如果 Python 报 `CERTIFICATE_VERIFY_FAILED`：先 `pip install certifi`；自建服务证书链不完整时可加 `--insecure`（仅限你自己的服务器）。
- Basic 不支持 private 模式，示例 brief 里 `private: false`。

## 命令

```bash
# 1. 检查服务和 Key
python3 scripts/mj_autopost.py health

# 2. 只检查提示词，不花额度
python3 scripts/mj_autopost.py lint --brief scripts/example-brief.json

# 3. 看单镜头最终提示词，不提交
python3 scripts/mj_autopost.py gen --brief scripts/example-brief.json --shot 01-rain-alley --dry-run

# 4. 批量出图
python3 scripts/mj_autopost.py batch --brief scripts/example-brief.json --out runs/white-tiger

# 5. 挑一张，擦掉人偶
python3 scripts/mj_autopost.py erase --image runs/white-tiger/01-rain-alley/01.png --out runs/white-tiger/clean

# 6. 生成联系表
python3 scripts/mj_autopost.py sheet --dir runs/white-tiger
```

只跑部分镜头：

```bash
python3 scripts/mj_autopost.py batch --brief scripts/example-brief.json \
  --only 01-rain-alley,02-courtyard-noon --out runs/white-tiger
```

强制重跑已完成的镜头：

```bash
python3 scripts/mj_autopost.py batch --brief scripts/example-brief.json --force
```

## brief 格式

```json
{
  "project": "white-tiger",
  "output": "runs/white-tiger",
  "defaults": {
    "version": "8.2",
    "mode": "fast",
    "private": false,
    "style": "photorealistic, cinematic",
    "negative": ["real human", "clothing", "hair", "text", "watermark",
                  "monochrome", "grayscale", "clay render", "white model", "desaturated"],
    "forbidden_terms": ["角色名", "游戏名"]
  },
  "shots": [
    {
      "id": "01-rain-alley",
      "aspect": "3:2",
      "focal": "85mm",
      "camera": "eye-level",
      "framing": "full body shot",
      "composition": "centered composition, space on both sides",
      "mannequin": {
        "size": "slim adult female",
        "pose": "standing beside the tiger's shoulder, holding an oil-paper umbrella, hip cocked, graceful S-curve pose"
      },
      "animal": "a full grown adult white tiger with a muscular body",
      "interaction": "the two in the center of the frame, her entire body including hands and feet inside the frame",
      "scene": "a narrow Jiangnan stone alley, white walls and black tiles, wet flagstones",
      "light": "soft overcast rain light",
      "color": "white plaster walls, black tile roofs, dark wet stone",
      "params": "--style raw --s 100",
      "negative_extra": ["palace", "cat", "kitten"],
      "tags": ["雨巷", "上午"]
    }
  ]
}
```

字段说明：

| 字段 | 说明 |
|---|---|
| `id` | 镜头 id，同时作为输出子目录名 |
| `aspect` | 画幅，如 `3:2`、`4:5`、`9:16`；脚本会自动补 `--ar` |
| `focal` / `camera` / `framing` / `composition` | 焦段、机位、景别、构图，按骨架顺序拼 |
| `mannequin` | `true` / 姿势字符串 / `{size, pose, extra}`；`false` 表示不画人偶 |
| `proxy` | 非人物参照物描述；`mannequin: false` 时拼接，例：`a matte neutral grey product dummy ... at real-world scale` |
| `subject` | 动物/产品/场景主体描述；`animal` 的通用别名 |
| `animal` / `interaction` / `scene` / `light` / `color` | 动物、互动、环境、光线、颜色 |
| `params` | MJ 参数，如 `--style raw --s 100` |
| `negative` / `negative_extra` | `--no` 列表；`negative` 覆盖默认，`negative_extra` 追加 |
| `prompt` | 直接给完整提示词，跳过骨架拼装（仍会 lint） |
| `version` / `mode` / `private` | 可覆盖 defaults |

画幅在 `aspect` 里给，不要在 `prompt` 里再写一遍 `--ar`。

## 输出结构

```text
runs/white-tiger/
├── 01-rain-alley/
│   ├── prompt.txt          # 实际拼出的提示词
│   ├── lint.json           # 错误/提醒
│   ├── task.json           # task_id、提交时间、实际提交词
│   ├── meta.json           # 状态、图片路径、MJ 任务完整返回
│   └── 01.png ... 04.png   # 一次任务固定 4 张
├── clean/
│   ├── clean-01.png ... 04.png
│   └── erase-meta.json
└── sheet.jpg
```

## 注意事项

- `lint` 只抓已知翻车，**不替代看图**；每张图都要目检。
- `batch` 先全部提交再轮询；已成功的镜头自动跳过，`--force` 重跑。
- 一次任务 4 张，Basic 约 200 张/月；跑批前先确认额度。
- 服务端可能对提示词做“整理”。要严格按骨架执行：在 mjweb 后台关掉该 Key 的提示词整理，或用 `task.json` / 任务 meta 里的 `plan.normalized_prompt` 核对实际提交词。
- 创建任务成功不等于出图成功：必须轮询到 `SUCCESS`；`FAILURE` 读 `error`；额度不足先查 Key 的 quota。
- 不把 API Key、Cookie 写进 brief、README、日志或提交到 Git。

## 擦除（erase）的边界

`erase` 走的是 V8.2 垫图编辑（reference edit），不是遮罩 inpainting。它会整图重绘，复杂遮挡、镜面倒影、手部交叠容易留痕或改构图。

- 脚本返回 `SUCCESS` 只代表 MJ 出图成功，**不代表擦干净了**。必须逐张目检：残肢、灰影、倒影、构图漂移、接触点。
- 擦不干净就转 MJ 网页 Editor 的遮罩擦除或 Photoshop 生成式填充。这条流程不承诺“全自动擦除”。
- 擦除提示词只描述空场景，不要写 `person` / `girl` / `human`；脚本会拦截这些词。
- 一次 4 张里挑最干净的一张；影子、倒影、接触点按 SKILL.md 第六步处理。
