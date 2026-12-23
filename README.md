# 若初 Ruochu

这里放着我做的几样东西：一台播放器、一座三维展厅和一个小工具。都是和 AI 协作做的，代码主要由 AI 生成；我负责提需求、定标准、排查问题和验收。

完整介绍和演示视频在 **[ruochu.wiki](https://ruochu.wiki)**（需要邀请码）。没有邀请码也能看展厅：按 [ruochu-hall](https://github.com/ruochuawa/ruochu-hall) 里的说明，在自己电脑上就能打开。

## 不接电脑就能放图片和音乐的播放器

<img src="assets/fpga-board.webp" width="420" alt="运行中的安路开发板：红色数码管显示状态读数，绿色指示灯亮起">

用一块安路 EG4S20 可编程逻辑芯片（FPGA），直接从存储卡读图片和音乐，送到显示器播放，通电约 3 秒出图。

- 2026 年全国大学生嵌入式芯片与系统设计竞赛，FPGA 创新设计赛道，**全国总决赛三等奖**
- 三人参赛，由我独立主导，负责方案、调试和验收
- 43 组仿真检查全部通过；芯片的逻辑单元几乎用满
- 最难的一次排查：切图后一直有噪点。逐个改变条件，发现停留越久噪点越多，最后查到是预先读好的图在内存里太久没读，数据衰减了。改成空闲时从存储卡重新读一遍，噪点消失

代码：[fpga-player](https://github.com/ruochuawa/fpga-player)

## 能走进去的三维展厅

<img src="assets/hall.webp" width="420" alt="三维展厅夜景：圆形展馆，中间是水池和转动的芯片，窗外是月夜的海">

用 Three.js（网页三维库）和 Blender（三维建模软件）做的圆形展馆，作品和获奖经历摆在四周的展台上，可以走近看。笔记本自带的英特尔显卡，全高清画面实测约 60 帧每秒。

代码：[ruochu-hall](https://github.com/ruochuawa/ruochu-hall)

## AI 长对话的用量守卫

和 AI 连续写代码，对话太长就会超限、丢掉进度。这个小脚本盯着对话长度：到第一条线提醒先写交接，到第二条线直接暂停。我自己日常在用。

代码：[claude-context-guard](https://github.com/ruochuawa/claude-context-guard)

## 自己搭的服务

域名邮箱、本地小模型、远程写代码，都挂在自己的域名下，平时自己用。

## 其他

- 2026 年全国大学生数学竞赛，省级一等奖
- C 语言；能阅读和调试 Verilog（硬件描述语言）；借助 AI 写 Python、JavaScript 测试脚本
- 常用 Claude、Gemini、GPT，早期用 DeepSeek
