# 开始使用

[资料首页](../../README.zh-CN.md) · [English](../en/getting-started.md)

## 1. 核对 EDA 版本

Knit 支持 64 位 Windows 上的 Altium Designer、Cadence Allegro 和 OrCAD Capture。先在[兼容性](compatibility.md)里查一下现有版本。

## 2. 下载安装包

从[官网下载页](https://knitpcb.com/download.html)下载 Windows 客户端。页面列出了当前版本、文件大小和 SHA-256 校验值。

## 3. 校验文件

在安装包所在文件夹打开 PowerShell，执行：

```powershell
Get-FileHash .\Knit-Windows-x64.exe -Algorithm SHA256
```

将返回的哈希值与下载页上的数值对照。当前版本使用开发自签名证书，Windows 可能无法确认发布者。

## 4. 申请试用账户

每家企业可申请一个免费试用账户。在[官网试用区](https://knitpcb.com/#trial)扫描微信二维码，并说明：

- EDA 软件全名和版本号
- 板层数、器件数和引脚数
- 想试做的修改，例如在 Altium Designer 18 中固定 FPGA、调整网口芯片的位置

## 5. 在工程副本里做第一次修改

Knit 会把修改写入当前打开的工程。先复制工程，再打开副本操作，原工程留作对照。

1. 把 FPGA 这类关键器件放到目标位置。
2. 指定哪些器件保持不动，也可以在板图上标注允许调整的范围。
3. 说明希望得到的结果，例如：

   > 保持 U5 和接口位置不变。把 U1 放在网口与 U5 之间，U15 对齐 RF1。

4. 在 Altium Designer 的 Knit 面板打开写入记录，查看改动的器件和走线、跳过的项目以及读回结果。
5. 继续修改前，先检查网络连通性并运行设计规则检查（DRC）。
