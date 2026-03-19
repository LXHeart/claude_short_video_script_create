# 分镜师产出模板（demo_project）

> 说明：本文件位于 `output/demo_project/storyboard.md`。分镜需参考导演镜头草案与已通过审核的服化道设定，并为 seedance2.0 生成逐镜头提示词。

## 1. 项目信息
- 项目名：示例项目（demo_project）
- 对应 Brief：`script/demo_project.md`
- 参考文件：
  - 导演产出：`output/demo_project/director.md`
  - 服化道产出：`output/demo_project/art.md`

## 2. 分镜表（结构化）

> 建议用表格，控制总时长符合目标平台要求（如 15–30 秒）。

```markdown
| Shot # | 预估时长(s) | 景别/机位             | 运镜方式         | 画面内容描述                                                | 对白/旁白/字幕                             | 声音/音乐氛围             |
|-------|-------------|-----------------------|------------------|-------------------------------------------------------------|--------------------------------------------|----------------------------|
| 1     | 2           | 中景 / 稍微仰拍       | 固定机位         | 女主坐在咖啡馆窗边发呆，阳光打在脸上，桌上放着一杯咖啡     | 字幕："又是加班后的第 N 个深夜"           | 咖啡馆环境声 + 轻柔钢琴   |
| 2     | 3           | 近景 / 平视           | 缓慢推进（推镜） | 手机屏幕特写，消息提醒不断弹出，女主表情略显疲惫          | 手机消息提示音                             | 环境声降低，音乐稍增强    |
| 3     | 3           | 大全景 / 平视         | 轻微手持         | 咖啡馆整体一瞥，人来人往，女主孤单地坐在角落              | 旁白："有时候，忙到忘记了照顾自己"       | 音乐情绪略带希望感        |
| ...   | ...         | ...                   | ...              | ...                                                         | ...                                        | ...                        |
```

> 使用时请根据项目实际内容增删行，并替换为中文/英文具体描述。

## 3. seedance2.0 逐镜头提示词

> 为方便对接 seedance2.0，可将每个 Shot 的提示词单独列出；需要明确角色形象和场景风格，且与服化道设定保持一致。

### Shot 1 提示词示例

```text
A medium shot of the main female character sitting alone by the window in a cozy modern coffee shop at night, warm yellow lights, wooden table, a cup of coffee on the table, soft city lights outside the window, tired but gentle expression, cinematic, slow-paced, shallow depth of field.
```

- 关联服化道设定要点：
  - 角色服装/妆容/发型：
  - 场景光线与色调：

### Shot 2 提示词示例

```text
Close-up of a smartphone screen in the woman's hand, multiple message notifications popping up quickly, screen glow reflecting on her slightly tired face, dark blurred background, cinematic, slow push-in.
```

- 关联服化道设定要点：
  - 手部与饰品特征（如有）：
  - 光线反射效果：

### Shot 3 提示词示例

```text
Wide shot of the entire coffee shop interior, warm atmosphere, several groups of people chatting, the main character sitting alone in the corner near the window, slight handheld camera feeling, subtle film grain.
```

- 关联服化道设定要点：
  - 场景布局与道具：
  - 主角相对人群的位置：

> 实际使用时，请为每个 Shot 编写对应的 seedance2.0 提示词，并确保与 `art.md` 中的视觉设定一致。

## 4. 导演审核与合规结论

### 4.1 内容审核
- 当前状态：待审核 / 已通过 / 需修改
- 导演意见摘要：
  - 故事与节奏：
  - 镜头设计与情绪表达：
  - 需调整的 Shot 编号与理由：

### 4.2 合规性审核
- 当前状态：待检查 / 已通过 / 需规避风险
- 潜在风险点：
  -
- 调整建议：
  -

### 4.3 最终结论
- 结论：通过 / 需修改后再审
- 备注：
