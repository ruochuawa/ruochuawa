# 若初 Ruochu

这里放着我做的项目，按 **5 个文件夹** 收纳整理。两个课程设计的方案和电路是我自己做的，兔头流水灯从原理图、电路板到焊接也都是我一个人做的；其余是和 Gemini、Claude、Grok、DeepSeek、GPT 这些 AI 协作，代码主要由它们生成，我负责提需求、定标准、排查问题和验收。

**想先看个大概，可以直接[走进三维展厅](https://ruochuawa.github.io/ruochu-hall/)**，大部分作品都摆在里面，打开网页就能逛（国内打开可能慢，有时打不开）。更完整的介绍和演示视频在 [ruochu.wiki](https://ruochu.wiki)，需要邀请码。

## 项目文件夹目录

点击下方**筛选链接**可直接在 GitHub 仓库列表里只看对应文件夹，也可以直接展开下面的折叠抽屉查看图文介绍：

| 文件夹 | 数量 | 包含项目 | GitHub 列表筛选 |
| --- | :---: | --- | --- |
| 📁 **电类交互实验室** | 9 站 | 通信、射频、数字逻辑、电磁波、PID 控制、DSP、SPICE、RISC-V CPU、电力电子 | [只看本类仓库 →](https://github.com/ruochuawa?tab=repositories&q=topic%3Aruochu-ee-labs) |
| 📁 **竞赛、电路与硬件** | 5 项 | FPGA 播放器、自动拨号机、函数发生器、兔头流水灯、嘉立创 EDA 技能包 | [只看本类仓库 →](https://github.com/ruochuawa?tab=repositories&q=topic%3Aruochu-hardware) |
| 📁 **三维展厅、仿真与游戏** | 5 项 | 三维展厅、实时液体仿真、VRM 穿模检查、《星渊》模组、MC AI 伙伴 | [只看本类仓库 →](https://github.com/ruochuawa?tab=repositories&q=topic%3Aruochu-3d-games) |
| 📁 **个人数字基础设施** | 6 项 | 短链密信、状态看板、遥测通知、文件快传、域名邮箱、邀请码门禁 | [只看本类仓库 →](https://github.com/ruochuawa?tab=repositories&q=topic%3Aruochu-infra) |
| 📁 **AI 效率与本地模型** | 2 项 | AI 长对话用量守卫、本地小模型网页 | [只看本类仓库 →](https://github.com/ruochuawa?tab=repositories&q=topic%3Aruochu-ai-tools) |

---

<details open>
<summary><strong>📁 电类交互实验室（9 站 · 零构建浏览器实时仿真，支持跨站参数联动）</strong></summary>

<br>

### 通信与信号交互实验室

在浏览器里做调制、信道、误码、滤波和定点量化实验。全部计算都在当前页面完成。

直接打开：[lab.ruochu.wiki](https://lab.ruochu.wiki/)　代码：[ruochu-lab](https://github.com/ruochuawa/ruochu-lab)

### 射频阻抗匹配实验室

用史密斯圆图看负载阻抗，可以一键求解 L 型匹配，并扫频看回波损耗。

直接打开：[rf.ruochu.wiki](https://rf.ruochu.wiki/)　代码：[ruochu-rf](https://github.com/ruochuawa/ruochu-rf)

### 数字逻辑与总线协议波形工作台

看 UART、I2C、SPI 波形，画状态机和卡诺图，并导出 Verilog。

直接打开：[logic.ruochu.wiki](https://logic.ruochu.wiki/)　代码：[ruochu-logic](https://github.com/ruochuawa/ruochu-logic)

### 二维电磁波与天线辐射实验室

在浏览器里实时跑二维 FDTD（时域有限差分），可以直接手绘金属导体、介质和吸波材料，观察相控阵波束扫描、杨氏双缝干涉、介质透镜聚焦和金属波导截止现象，并导出场图和探针数据。代码由 Gemini（Antigravity）编写，我负责提需求与验收。

直接打开：[ruochuawa.github.io/ruochu-em](https://ruochuawa.github.io/ruochu-em/)　代码：[ruochu-em](https://github.com/ruochuawa/ruochu-em)

### PID 与控制系统实时沙盒

内置质量-弹簧-阻尼、滞后温控炉、直流电机和非线性小车倒立摆四套被控对象，实时调 PID 参数、加抗饱和回算、点击画布注入冲量扰动，同时看时域指标和开环 Bode 裕度。主体代码由 Grok 编写，Gemini（Antigravity）协助验收与细节打磨。

直接打开：[ruochuawa.github.io/ruochu-ctrl](https://ruochuawa.github.io/ruochu-ctrl/)　代码：[ruochu-ctrl](https://github.com/ruochuawa/ruochu-ctrl)

### 数字信号处理与滤波器实时实验室

在网页里合成含噪信号与扫频信号，对比 FIR 窗函数与 IIR 二阶节滤波效果；可以直接在 Z 平面上拖拽零极点观察频响变化与发散告警，并导出嵌入式 C 语言系数头文件。主体代码由 Grok 编写，Gemini（Antigravity）协助验收与细节打磨。

直接打开：[ruochuawa.github.io/ruochu-dsp](https://ruochuawa.github.io/ruochu-dsp/)　代码：[ruochu-dsp](https://github.com/ruochuawa/ruochu-dsp)

### 模拟电路与 SPICE 实时沙盒

纯前端改进节点分析法（MNA）与非线性牛顿迭代求解器，带 RC 低通、RLC 谐振、桥式整流滤波、反相运放、Sallen-Key 有源滤波和弛张振荡器六套电路，实时展示节点电压着色、电流粒子流向、示波器与 AC 波特图，支持导出 SPICE 网表。代码由 Gemini（Antigravity）编写，我负责提需求与验收。

直接打开：[ruochuawa.github.io/ruochu-spice](https://ruochuawa.github.io/ruochu-spice/)　代码：[ruochu-spice](https://github.com/ruochuawa/ruochu-spice)

### RISC-V 五级流水线 CPU 可视化沙盒

纯前端 RV32I 汇编器与五级流水线（IF / ID / EX / MEM / WB）实时处理器沙盒，支持单步与连续执行、EX/MEM 与 MEM/WB 数据前递高亮、Load-Use 气泡停顿、分支冲刷，以及寄存器堆、数据存储器与 CPI 性能实时观测。主体代码由 Grok 编写，Gemini（Antigravity）协助统一导航合拢与发布，我负责提需求与验收。

直接打开：[ruochuawa.github.io/ruochu-cpu](https://ruochuawa.github.io/ruochu-cpu/)　代码：[ruochu-cpu](https://github.com/ruochuawa/ruochu-cpu)

### 电力电子与开关电源实时沙盒

基于浏览器离散状态空间求解器，内置 Buck 降压、Boost 升压、Buck-Boost 升降压与单相 H 桥 SPWM 逆变器四套拓扑；实时展示开关管/续流二极管交替导通发光路径、自动判别 CCM/DCM 导通模式、观测输出纹波与谐波 THD，并支持导出 CSV/PNG 及跨站联动 PID 与 SPICE。代码由 Gemini（Antigravity）编写，与 Grok 协作完成 9 站导航体系，我负责提需求与验收。

直接打开：[ruochuawa.github.io/ruochu-power](https://ruochuawa.github.io/ruochu-power/)　代码：[ruochu-power](https://github.com/ruochuawa/ruochu-power)

</details>

<details>
<summary><strong>📁 竞赛、电路与硬件（5 项 · FPGA 国奖、纯硬件课设、PCB 与 EDA 工具）</strong></summary>

<br>

### 不接电脑就能放图片和音乐的播放器

<img src="assets/fpga-board.webp" width="420" alt="运行中的安路开发板：红色数码管显示状态读数，绿色指示灯亮起">

用一块安路 EG4S20 可编程逻辑芯片（FPGA），直接从存储卡读图片和音乐，送到显示器播放，通电约 3 秒出图。

- 2026 年全国大学生嵌入式芯片与系统设计竞赛，FPGA 创新设计赛道，**全国总决赛三等奖**
- 三人参赛，由我独立主导，负责方案、调试和验收
- 43 组仿真检查全部通过；芯片的逻辑单元几乎用满
- 最难的一次排查：切图后一直有噪点。逐个改变条件，发现停留越久噪点越多，最后查到是预先读好的图在内存里太久没读，数据衰减了。改成空闲时从存储卡重新读一遍，噪点消失

代码：[fpga-player](https://github.com/ruochuawa/fpga-player)

### 能随便改号码的自动拨号机

<img src="assets/dialer-running.webp" width="420" alt="仿真运行画面：数码管显示正拨到第 7 位，数字是 7">

用计数器、选择芯片和逻辑门搭的，没有单片机。一秒拨一位，数码管同时显示拨到第几位、这一位是几。号码和位数放在小开关里，换号码不用动电路，1 到 15 位都能设。

说明和仿真工程：[auto-dialer](https://github.com/ruochuawa/auto-dialer)

### 用八个运放搭的函数发生器

<img src="assets/function-generator.webp" width="420" alt="仿真示波器画面：方波、三角波和正弦波">

同时输出方波、三角波和正弦波，频率分三档，幅度也能调，没有用专门的波形芯片。仿真里量到的频率从约 5.8 Hz 到 4.9 kHz，调幅度时频率基本不变。

说明和仿真工程：[function-generator](https://github.com/ruochuawa/function-generator)

### 用 73 颗灯珠摆成的兔头流水灯

<img src="assets/rabbit-board.webp" width="420" alt="电路板三维图：红色灯珠摆成一只眨着眼的兔子头，右边是两个芯片插座、电容和可调电阻">

灯珠摆成一只眨着眼的兔子头，分 10 步轮流点亮。没有单片机，也没有程序：NE555（定时芯片）打节拍，CD4017（计数芯片）数步数。原理图、电路板和焊接都是我一个人做的。

上面是立创软件生成的三维图，不是实拍。

说明和电路板工程：[rabbit-led-chaser](https://github.com/ruochuawa/rabbit-led-chaser)

### 让 Claude 直接画电路板的技能包

<img src="assets/lceda-example.webp" width="420" alt="例子电路板的三维图：左边一个电阻和灯，右边是 NE555 闪灯电路">

装上以后，用中文说想要什么电路，Claude（AI 助手）就能在电脑上的嘉立创EDA专业版（画电路板的软件）里放元件、连线、核对、画板。个人作品，不是官方插件，代码主要由 Claude 写。

自带的例子在软件里从头跑过，两块板的设计规则检查都是 0 错误，没有拿去打样。上面是其中一块的三维预览。

代码：[lceda-skill](https://github.com/ruochuawa/lceda-skill)

</details>

<details>
<summary><strong>📁 三维展厅、仿真与游戏（5 项 · Three.js 展厅、流体仿真、Minecraft 模组与 AI 伙伴）</strong></summary>

<br>

### 能走进去的三维展厅

<a href="https://ruochuawa.github.io/ruochu-hall/"><img src="assets/hall.webp" width="420" alt="三维展厅夜景：圆形展馆，中间是水池，两边是展台，窗外是月夜的海"></a>

用 Three.js（网页三维库）和 Blender（三维建模软件）做的圆形展馆，作品按四类摆在展台上，可以走近看；接上自带的轻量联机服务后，也能几个人同时进馆逛、做动作和发短消息。笔记本自带的英特尔显卡，全高清画面实测约 60 帧每秒。

直接逛：[ruochuawa.github.io/ruochu-hall](https://ruochuawa.github.io/ruochu-hall/)　代码：[ruochu-hall](https://github.com/ruochuawa/ruochu-hall)

### 网页里的实时液体仿真

<a href="https://ruochuawa.github.io/liquid-sim/"><img src="assets/liquid-sim.webp" width="420" alt="玻璃水槽里，塌下来的水柱刚撞上圆柱桥墩，两边溅起水珠，池底有晃动的光斑"></a>

水柱塌下来撞上桥墩，翻起浪花再慢慢静下来。水是打开网页后在显卡上现算的，同时给出桥墩受力和动能，能换场景、慢放、导出数据。原版由 Gemini 生成，水的算法和画面由 Claude 重写。没有和真实实验对比过，适合看现象，不能拿去做工程设计。

直接玩：[ruochuawa.github.io/liquid-sim](https://ruochuawa.github.io/liquid-sim/)（要用电脑上新版的 Chrome 或 Edge）　代码：[liquid-sim](https://github.com/ruochuawa/liquid-sim)

### 角色动作穿模检查

<img src="assets/clip-run.webp" width="420" alt="公开角色在展厅里跑步，裙摆和头发跟着动作摆">

展厅角色站、走、跑、冲刺、跳的时候，裙子和头发可能穿进身体。这个脚本先按人形骨骼和弹簧骨挂点认出腿、裙子、头发，再自动跑这五个动作。判断裙子有没有陷进腿，看绑定姿势下的腿轮廓，深过 3 毫米才算。示例用的是公开角色 Victoria：这五个动作里，裙子都没有陷进腿。陷腿按 Claude 先前定下的尺子量，部位识别和回归脚本由 Grok 写。

代码：[vrm-clip-check](https://github.com/ruochuawa/vrm-clip-check)

### 我的世界冒险模组《星渊》

<img src="assets/xingyuan-rift.webp" width="420" alt="游戏截图：发光的蓝色裂隙立在祭坛上，外面绕着符文圆环">

给《我的世界》1.20.1 加的一条冒险线：从末地继续往下，走进几个新世界，各有自己的生物、建筑、装备和首领。我定世界观、玩法和数值，进游戏试手感，再逐项提修改。

- 约 70 种生物和首领，49 座建筑，325 个配方
- 还在开发，前两个世界已经成形

代码：[shattered-stars](https://github.com/ruochuawa/shattered-stars)

### 陪我联机玩《我的世界》的 AI 伙伴

<img src="assets/companion-hut.webp" width="420" alt="AI 伙伴站在照图纸盖好的石头小屋旁边，测试世界，用网页查看器画的">

会进到游戏里跟我一起玩：听得懂中文，能挖矿、合成、盖房、打怪、送东西，没人派活时自己找事做。底子是开源项目 [Mindcraft](https://github.com/mindcraft-bots/mindcraft)，我在上面改。

代码：[minecraft-ai-companion](https://github.com/ruochuawa/minecraft-ai-companion)

</details>

<details>
<summary><strong>📁 个人数字基础设施（6 项 · 自建短链、监控、遥测、快传、域名邮箱与门禁）</strong></summary>

<br>

### 短链和加密密信

自己用的短链统计，以及浏览器本地加密的阅后即焚密信。

直接打开：[link.ruochu.wiki](https://link.ruochu.wiki/)　代码：[ruochu-link](https://github.com/ruochuawa/ruochu-link)

### 服务状态看板

定时检查公开站点是否还能打开，记下延迟、证书天数，连续失败才记为故障。

直接打开：[status.ruochu.wiki](https://status.ruochu.wiki/)　代码：[ruochu-status](https://github.com/ruochuawa/ruochu-status)

### 硬件遥测和长任务通知

脚本跑完可以发通知，实验板可以上报数字并画成曲线。

直接打开：[hook.ruochu.wiki](https://hook.ruochu.wiki/)　代码：[ruochu-hook](https://github.com/ruochuawa/ruochu-hook)

### 文件快传和云剪贴板

跨设备传小文件和文字片段的中转柜：文件自动分片上传、流式合并下载，也能开 6 位取件码免登录取件或阅后即焚。

直接打开：[drop.ruochu.wiki](https://drop.ruochu.wiki/)　代码：[ruochu-drop](https://github.com/ruochuawa/ruochu-drop)

### 轻量多前缀域名邮箱

配合域名收信路由的自建邮局：一个账号下能开多个前缀子邮箱，来信可先原样转发到常用邮箱再入库保存。

代码：[ruochu-mail](https://github.com/ruochuawa/ruochu-mail)

### 静态站点邀请码门禁

拦在整站前面的看门程序：输对邀请码才放行页面、模型和分块流式视频，支持单码随时撤销和网络试错限流，同一套逻辑能跑在云端也能跑在自有服务器上。

代码：[ruochu-gate](https://github.com/ruochuawa/ruochu-gate)

</details>

<details>
<summary><strong>📁 AI 效率与本地模型（2 项 · 上下文守卫、8GB 显存本地模型面板与自建服务）</strong></summary>

<br>

### AI 长对话的用量守卫

和 AI 连续写代码，对话太长就会超限、丢掉进度。这个小脚本盯着对话长度：到第一条线提醒先写交接，到第二条线直接暂停。我自己日常在用。

代码：[claude-context-guard](https://github.com/ruochuawa/claude-context-guard)

### 用自己的显卡跑小模型的网页

点哪个模型就载入哪个，能看显存占用，可以多账号。最初是给一台只有 8 GB 显存的笔记本写的，一次只放得下一个模型，所以换模型和看显存放在最显眼的地方。

代码：[local-model-lab](https://github.com/ruochuawa/local-model-lab)

### 自己搭的其他服务

本地小模型、远程写代码等平时自己用的服务，也挂在自己的域名下。主要由 Gemini 做，Claude 后续修改。

</details>

---

## 其他

- 2026 年全国大学生数学竞赛，省级一等奖
- C 语言；能阅读和调试 Verilog（硬件描述语言）；借助 AI 写 Python、JavaScript 测试脚本
- 常用 Claude、Gemini、Grok、GPT，早期用 DeepSeek
