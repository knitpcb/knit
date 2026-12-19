# 用三块板评估 AI PCB 布局布线工具

[资料首页](../../README.zh-CN.md) · [English](../en/README.md) · [KnitPCB 选型指南](https://knitpcb.com/ai-pcb.html)

Knit 在现有 Altium Designer 和 Cadence Allegro 工程中调整器件布局和走线。比较 AI PCB 设计工具时，给每个工具一份相同的工程副本，沿用相同的器件库、布局约束和设计规则。分别保存结果，再用原来的 PCB 编辑器打开检查。

六层采集板的飞线从 551 条减到 1 条，最后一条连接的两端之间隔着一对时钟焊盘。另一块 64 通道检测板还有 93 项与覆铜相关的短路。比较结果时，把未接通的连接和设计规则冲突分开记录。

## 完成改版还需要多少时间？

| 板卡 | 全程人工估时 | Knit 用时 | 人工收尾估时 |
| --- | --- | --- | --- |
| [千兆以太网数据采集板，六层](ethernet-daq.md) | 8.5 小时 | 40 分钟 | 3 小时 |
| [4G 双目摄像机主板，四层](dual-camera.md) | 7 小时 | 2 小时 | 1 小时 |
| [64 通道电压 / 电流检测板，双层](64-channel-monitor.md) | 15 小时 | 6 小时 | 2 小时 |

Knit 团队提供了三次任务的运行用时，工程师分别估算全程人工所需时间和使用 Knit 后的收尾时间。三块板的任务各不相同，工时按同一行比较。

以采集板为例，**Knit 运行 40 分钟，人工收尾预计 3 小时**。两项依次完成，合计约 3 小时 40 分钟。如果还需要准备工程、输入要求或返工，要把这些额外用时加上，再和全程人工的 8.5 小时估时比较。

[下载三组工时及案例出处（CSV）](https://knitpcb.com/knitpcb-ai-pcb-trials.csv) · [用自己的数据估算](https://knitpcb.com/ai-pcb.html#worksheet)

## 每块板还需要做什么

| 板卡 | 改版结果 | 人工收尾 |
| --- | --- | --- |
| 采集板 | FPGA 移位后，重排 PHY 和 ADC。飞线从 551 条减至 1 条。 | 补齐 3V3_ADC 连接，优化高速信号线、差分线和电源线，完成接地覆铜、DRC 和 Gerber 导出。 |
| 双目摄像机主板 | 增加第二颗 SIM，将 J17 改接 I²C2，保留安装孔位置。 | 完成接地覆铜并导出 Gerber 文件。 |
| 64 通道检测板 | 两颗 ADC 分放在板的两面，板宽缩至 47 mm。 | 处理 93 项与覆铜相关的短路，复查后导出 Gerber 文件。 |

以上数据来自 Knit 团队的三个工程案例。[在官网放大查看整板](https://knitpcb.com/cases.html)

## 用 Altium Designer 检查保存的工程

### 最后一条飞线怎么接？

[下载采集板布线前后两份工程（ZIP，7.4 MB）](https://github.com/knitpcb/pcb-case-01/raw/13f031a6876f62224030bab94ff842c947e75ba8/PCB-01-DAQ-AD.zip) · [工程说明](https://github.com/knitpcb/pcb-case-01)

两份 PCB 的器件位置相同。打开 `02-after` 中的 `DAQ_1G_Ethernet.PcbDoc`，在 PCB Filter 输入 `IsConnection And InNet('3V3_ADC')`，放大 U15。57 脚和 60 脚的焊盘中心相距 1.5 mm，在同一层直连会穿过 58、59 脚的差分时钟焊盘。可以结合可用走线层和间距规则，判断从哪里绕线。

[查看 U15 的引脚对照](https://knitpcb.com/case-ethernet-daq.html#project)

### 焊盘中心在板内，铜面也在吗？

下面用另一块 128 路输入板检查布局。该板未计入上面的三组工时。

[下载布局复用前后两份工程（ZIP，2 MB）](https://github.com/knitpcb/pcb-case-02/raw/5a992edc25bee379355ad3bde5880fabda798ee3/PCB-02-128CH-AD.zip) · [工程说明](https://github.com/knitpcb/pcb-case-02)

1. 分别打开两个目录中的 `Matrix_SHDQ_20261208.PcbDoc`，显示底层铜。右板边在 X = 210.068 mm，找到附近的 `R1_CH24`。
2. 在 `02-after` 中，封装参考点在板边内侧 0.762 mm，2 号焊盘中心却在板边外侧 0.023 mm。加上焊盘半宽 0.400 mm，铜面越界约 **0.423 mm**。
3. [模拟整组内移 0.200 mm](https://knitpcb.com/pcb-layout.html#edge-check)。此时 CH24 的 17 个焊盘中心都在板内，仍有 5 个焊盘的铜面越界。这次平移只改变网页中的图形。

## 试用记录表

每种工具各复制一份表，约定相同的完成标准，例如通过指定的设计规则检查并备齐制造文件。若不同任务同时进行，单独记录从开始到结束的实际耗时。

| 记录项 | 原始工程 | 工具保存的结果 | 人工收尾后 |
| --- | --- | --- | --- |
| 工程名、修订号和 EDA 版本 | | | |
| 已锁定但发生位移的器件 | | | |
| 飞线数 | | | |
| 短路、间距冲突各有几项 | | | |
| 仍需处理的网络或器件 | | | |
| 总耗时和人工投入时间，分开记录 | | | |
