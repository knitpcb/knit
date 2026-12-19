# 千兆以太网数据采集板

[全部案例](README.md) · [English](../en/ethernet-daq.md) · [官网互动版](https://knitpcb.com/case-ethernet-daq.html)

这块六层采集板使用 Altium Designer 设计。[下载布线前后的两版工程（ZIP，7.4 MB）](https://github.com/knitpcb/pcb-case-01/raw/13f031a6876f62224030bab94ff842c947e75ba8/PCB-01-DAQ-AD.zip) · [工程说明和校验值](https://github.com/knitpcb/pcb-case-01)

工程师移动 FPGA（U5）并固定位置。Knit 把以太网收发器 U1 放在网口和 U5 之间，将模数转换器 U15 对齐 RF1。布线后，全板飞线从 551 条减至 1 条。

| 全程人工估时 | Knit 用时 | 人工收尾估时 |
| --- | --- | --- |
| 8.5 小时 | 40 分钟 | 3 小时 |

## 布线前后对照

![布线前：551 条飞线](../../media/daq-before.png)

*布线前：551 条飞线*

![布线后：1 条飞线](../../media/daq-after.png)

*布线后：1 条飞线*

| 设计项 | 布线前 | 布线后 |
| --- | --- | --- |
| 飞线 | 551 条 | 1 条 |
| 过孔 | 0 个 | 389 个 |
| 器件 | 318 个 | 318 个 |
| 焊盘 | 1,287 个 | 1,287 个 |
| 网络 | 235 个 | 235 个 |

布线时，318 个器件的位置和朝向保持不变，1,287 个焊盘仍连接原有网络。

## PHY 与 FPGA 之间的 12 条 RGMII 信号

6 条发送信号从 U5 直接连接到 U1。6 条接收信号从 U1 返回 U5，各串联一颗 22 Ω 电阻（R10–R15）。

| 布线前 | 布线后 |
| --- | --- |
| ![U1 与 U5 之间的飞线](../../media/daq-rgmii-before.jpg) | ![U1 与 U5 之间的走线和过孔](../../media/daq-rgmii-after.jpg) |

[逐条查看 12 条信号的引脚、网络名和过孔数](https://knitpcb.com/pcb-routing.html#rgmii-pins)。串联电阻两端各有一个网络名。以 RXD0 为例，U1 的 25 脚通过 `PHY_RXD0/RXDLY` 接到 R10，电阻另一端通过 `RGMII_RXD0` 接到 U5 的 T10 焊盘。

## 在 AD 里找到最后一条飞线

两版工程的布局相同，可以直接比较布线结果。分别打开 `01-before` 和 `02-after` 目录中的 `DAQ_1G_Ethernet.PcbDoc`。

在布线后的文件中打开 **PCB Filter**，输入 `IsConnection And InNet('3V3_ADC')`，然后放大到 U15。

57 脚和 60 脚同接 `3V3_ADC`，焊盘中心相距 1.5 mm。沿飞线直连会穿过 58 脚的 `ACLK_P` 和 59 脚的 `ACLK_N`。这对差分时钟焊盘正好位于两个供电脚之间。

## 还需人工完成的工作

- 补齐 3V3_ADC 网络的最后一处连接，位于 U15 的 57 脚与 60 脚之间
- 优化高速信号线、差分线和电源线
- 完成 GND 覆铜
- 运行设计规则检查（DRC）并导出 Gerber 文件

飞线数只反映网络连通情况。线宽、间距和覆铜引起的短路要结合 DRC 判断。
