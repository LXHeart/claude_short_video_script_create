# claude_short_video_script_create

一个基于 Claude Code 的「短视频分镜创作」仓库，用来跑一整套：

- 制片人 → 导演 → 服化道 → 分镜师
- 上游支持 nano banana2（图像）+ seedance2.0（视频）的协同流程。

核心设计是让 Claude 在这个仓库里，扮演一个小团队，帮你从 Brief 到最终分镜 & 提示词，一条龙跑完。

---

## 1. 角色与 Agent 流程

仓库内通过 `.claude/CLAUDE.md` 定义了四个创作角色：

- **制片人**：对接需求、拆解任务、统筹各子角色输出。
- **导演**（short-video-director 子 Agent）：
  - 确定主题、情绪基调、目标受众；
  - 设计整体结构（开头 Hook → 发展 → 高潮/反转 → 收束）；
  - 给出镜头草案，并审核服化道、分镜师的产出。
- **服化道**（nano-banana2-prompt-creator 子 Agent）：
  - 角色造型（服装、妆发、气质）、场景美术（空间、光线、色调、道具）；
  - 产出可直接用于 **nano banana2** 的图片生成 prompt（中英结合、关键词列表）。
- **分镜师**（seedance2-storyboard-writer 子 Agent）：
  - 写结构化分镜表（Shot#、景别/机位、运镜、画面内容、对白/旁白、时长、声音）；
  - 为每个镜头写 **seedance2.0** 用的提示词，并继承服化道的视觉设定；
  - 交由导演做内容+合规性双重审核。

完整流程：

1. 制片人：确认需求 → 写 Brief（`script/`）
2. 导演：根据 Brief 设计故事结构 & 镜头方向 → `output/<项目>/director*.md`
3. 服化道：人物 & 场景设定 + nano banana2 prompt → `output/<项目>/art*.md`
4. 导演：审核服化道产出，给出通过/修改意见
5. 分镜师：分镜表 + seedance2.0 提示词 → `output/<项目>/storyboard*.md`
6. 导演：对分镜做内容+合规性审核
7. 制片人：汇总全部产出，对接实拍 / 文生视频流程

---

## 2. 目录结构

约定如下结构：

```text
.
├── .claude/                # Claude Code 配置、Agent 定义、CLAUDE.md 等
├── script/                 # 每个项目的 Brief（Markdown）
└── output/
    └── <项目标识>/         # 与 script 中某个 Brief 一一对应
        ├── director.md     # 导演产出（V1 手写版）
        ├── art.md          # 服化道产出（V1 手写版）
        ├── storyboard.md   # 分镜师产出（V1 手写版）
        ├── director_v2.md  # 导演子 Agent 产出（V2）
        ├── art_v2.md       # nano banana2 子 Agent 产出（V2）
        └── storyboard_v2.md# seedance2 子 Agent 产出（V2）
```

命名规则：

- Brief：`script/<项目标识>.md`
- 对应产出目录：`output/<项目标识>/`

---

## 3. 当前示例项目：邵氏风格·雪山农夫救狐

项目标识：`shaoshi_fox_farmer`

### 3.1 简要故事

> 雪山夜里农夫救下一只被夹伤的狐狸，把自己的酱板鸭留给它吃；
> 回到山下小木屋后，桌上的酱板鸭在火光中变成“孙悟空酱板鸭妖”，
> 上门质问他是不是救了狐狸，最后举起金箍棒，以留白方式暗示“报应”，
> 变成一则带黑色幽默的山间怪谈。

风格定位：**邵氏武侠 + 老港片怪谈 + 雪山夜路 + 阴间黑色幽默**

### 3.2 该项目相关文件

- Brief（可按需补写）：
  - `script/shaoshi_fox_farmer.md`（如需要，可从现有内容抽出来整理）

- V1（单 Agent 手写流程版）
  - 导演：`output/shaoshi_fox_farmer/director.md`
  - 服化道：`output/shaoshi_fox_farmer/art.md`
  - 分镜：`output/shaoshi_fox_farmer/storyboard.md`

- V2（多子 Agent 协作版）
  - 导演（short-video-director 子 Agent）：
    - `output/shaoshi_fox_farmer/director_v2.md`
    - 包含：整体创意 & 主题、30–40 秒故事结构、8 Shot 镜头草案、给服化道 & 分镜师的执行指令。
  - 服化道（nano-banana2-prompt-creator 子 Agent）：
    - `output/shaoshi_fox_farmer/art_v2.md`
    - 包含：
      - 农夫（雪山 / 小屋内）角色图 prompt
      - 狐狸角色图 prompt
      - 孙悟空/酱板鸭妖角色图 prompt
      - 雪山夜路场景 prompt
      - 小木屋内景场景 prompt
    - 每条均为「英文主 prompt + 中文关键词」，统一带
      `Shaw Brothers style, old Hong Kong wuxia film, grainy, cinematic lighting`。
  - 分镜 & seedance2（seedance2-storyboard-writer 子 Agent）：
    - `output/shaoshi_fox_farmer/storyboard_v2.md`
    - 包含：
      - 8 镜头结构化分镜表（Shot#、时长、景别/机位、运镜、画面内容、对白/旁白、声音氛围）；
      - 每个镜头一段 seedance2.0 用提示词（中文为主 + 少量 cinematic / grainy 等风格词）；
      - 明确的暴力边界：只用“影子+灯光+音效”留白，不出现血腥细节。

---

## 4. 如何新增一个项目

假设你要做一个新项目，比如 `coffee_shop_breakup`：

### 4.1 写 Brief

新建：

```text
script/coffee_shop_breakup.md
```

内容建议包含：

- 项目背景 & 甲方需求
- 平台（抖音/快手等）、目标时长
- 目标受众 & 调性
- 核心剧情梗概
- 合规限制（不能出现的元素）

### 4.2 跑一遍多 Agent 流程

1. **导演（short-video-director 子 Agent）**
   - 根据 Brief 写整体创意 & 30–40 秒结构 + 镜头草案；
   - 输出到：`output/coffee_shop_breakup/director_v2.md`。

2. **服化道（nano-banana2-prompt-creator 子 Agent）**
   - 设计人物 & 场景视觉设定；
   - 写 nano banana2 图片 prompt；
   - 输出到：`output/coffee_shop_breakup/art_v2.md`。

3. **分镜师（seedance2-storyboard-writer 子 Agent）**
   - 在导演 & 服化道基础上写分镜表；
   - 写 seedance2.0 逐镜头提示词；
   - 输出到：`output/coffee_shop_breakup/storyboard_v2.md`。

如有需要，也可以像 `shaoshi_fox_farmer` 一样保留一套 V1（人工微调版）：

- `output/coffee_shop_breakup/director.md`
- `output/coffee_shop_breakup/art.md`
- `output/coffee_shop_breakup/storyboard.md`

---

## 5. 与 nano banana2 / seedance2.0 的衔接

- **nano banana2**：
  - 直接使用 `output/<项目>/art_v2.md` 中的角色/场景 prompt；
  - 先生成关键角色 / 关键场景的视觉参考图，作为后续分镜的视觉锚点。

- **seedance2.0**：
  - 使用 `output/<项目>/storyboard_v2.md` 中的逐镜头提示词；
  - 确保其中对服化道设定（服装、发型、场景光线、色调）的描述与 nano banana2 图像一致。

---

## 6. 推荐协作方式

在 Claude Code 中工作时：

- 先打开本仓库根目录（`claude` 在 `/Users/LXH/claude/video`）；
- 按 `CLAUDE.md` 里的流程，从【制片人】开始逐步调用相应子 Agent；
- 每一步的产出都落在对应 `script/` 和 `output/<项目>/` 下面，便于版本管理和对接其他工具。

本项目后续可以继续增补更多示例项目和通用模板，让“短视频分镜 + prompt 生成”流程更加标准化、可复用。
