<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/knit-logo-on-dark.svg">
  <img src="media/knit-logo-on-white.svg" alt="Knit" width="180">
</picture>

# Knit · AI PCB 布局布线

[English](README.md) · [下载](https://knitpcb.cn/download.html) · [视频](https://knitpcb.cn/pcb-demo.html)

[knitpcb.com](https://knitpcb.com/)（主站） · [knitpcb.cn](https://knitpcb.cn/)（国内） · [knitpcb.ai](https://knitpcb.ai/en/)（海外）

Knit 在 Altium Designer 和 Cadence Allegro 中调整布局与布线，在 OrCAD Capture 中编辑原理图。工程师沿用现有工程、器件库和设计规则。

先确定关键器件的位置，再用文字、语音、参考图或板上标注说明要改什么。Knit 按原理图找出相连的器件，完成布局和布线，再从工程中读回结果，供工程师核对。

[![六层采集板布线前后对照](media/video-zh.jpg)](https://knitpcb.cn/pcb-demo.html)

*点击观看 1 分 27 秒的产品视频。[分段说明](docs/zh/video-chapters.md)列出了每一段的内容。*

## 支持版本

| 软件 | 版本 | Knit 能做的工作 |
| --- | --- | --- |
| Altium Designer | 6.9、18、22、26 | PCB 布局与布线 |
| Cadence Allegro | SPB 16.6、26.1 | PCB 布局与布线 |
| Cadence OrCAD Capture | SPB 16.6、26.1 | 编辑原理图 |

具体功能因软件和版本而异。参考板卡规模为 1–8 层，器件数不超过 1,000 个，引脚数不超过 3,000 个。客户端适用于 64 位 Windows。详见[兼容性](docs/zh/compatibility.md)。

## 三块板的改版工时

| 板卡 | 全程人工估时 | Knit 用时 | 人工收尾估时 |
| --- | --- | --- | --- |
| [千兆以太网数据采集板，六层](cases/zh/ethernet-daq.md) | 8.5 小时 | 40 分钟 | 3 小时 |
| [4G 双目摄像机主板，四层](cases/zh/dual-camera.md) | 7 小时 | 2 小时 | 1 小时 |
| [64 通道电压 / 电流检测板，双层](cases/zh/64-channel-monitor.md) | 15 小时 | 6 小时 | 2 小时 |

全程人工和人工收尾由工程师估算，Knit 用时为该次任务的实际运行时间。

以六层采集板为例，工程师移动并锁定 FPGA 后，Knit 重新摆放网口芯片和 ADC，再进行布线。飞线从 551 条减至 1 条。剩下的一条连接 U15 的 57 脚和 60 脚，属于 3V3_ADC 电源网络。高速线优化、接地覆铜和设计规则检查计入人工收尾。

[AI PCB 选型指南](https://knitpcb.cn/ai-pcb.html) · [下载三组工时及案例来源（CSV）](https://knitpcb.cn/knitpcb-ai-pcb-trials.csv)

## 资料目录

- [开始使用](docs/zh/getting-started.md)：下载、校验安装包、申请试用、在工程副本里做第一次修改
- [功能说明](docs/zh/features.md)：布局、布线、通道复用、丝印整理和写入记录
- [兼容性](docs/zh/compatibility.md)：EDA 版本、板卡规模和试用前要核对的信息
- [使用问答](docs/zh/faq.md)：修改范围、撤销方式和读回结果的含义
- [应用案例](cases/zh/README.md)：改版前后的板图和数据

## 免费试用

每家企业可申请一个免费试用账户，[预登记第二阶段内测](https://knitpcb.cn/beta-phase2.html)。

## 关于这个仓库

这里存放 Knit 的产品资料。Knit 是商业软件，源代码不在此公开。内容如与[官网](https://knitpcb.com/)不一致，以官网为准。

Knit 由深圳七炎科技有限公司开发。Altium Designer 是 Altium 的商标，Allegro 和 OrCAD 是 Cadence Design Systems 的商标。Knit 是独立产品。
