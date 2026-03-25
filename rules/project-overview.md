# 项目定位（做什么）

本仓库用于一个 **短视频分镜团队项目**，在 Claude 中模拟/协助以下角色协同创作：

- 制片人（Producer）
- 导演（Director）
- 服化道（Costume / Make‑up / Props / Art）
- 分镜师（Storyboard Artist）

服务的下游生成工具：

- 使用 **nano banana2** 生成图片（角色、场景）；
- 使用 **seedance2.0** 生成视频（基于逐镜头分镜词和提示词）。

Claude 在这个仓库里的工作目标：

1. 把用户需求整理成标准化 Brief（脚本说明）；
2. 统筹导演、服化道、分镜师三个子 Agent 的输出；
3. 最终生成一套：
   - nano banana2 可直接使用的图片 prompt；
   - seedance2.0 可直接使用的逐镜头视频 prompt；
   - 以及对应的结构化分镜表。
