# Foc_Balance_Car

从零开发一台采用磁场定向控制（FOC）的平衡车。本仓库集中管理电路板、嵌入式固件、控制算法、机械结构和联调工具。

**当前阶段**　需求讨论与方案设计。车型、芯片、电机、板卡划分和控制参数均待团队确认。预留的目录可以按方案调整。

## 目录导航

| 目录 | 常用入口 |
| --- | --- |
| [Docs](Docs/) | [项目介绍与验收条件](Docs/项目介绍.md) · [系统架构](Docs/系统架构.md) · [硬件设计](Docs/硬件设计.md) · [软件设计](Docs/软件设计.md) · [调试记录](Docs/调试记录.md) |
| [Hardware](Hardware/) | [RevA](Hardware/RevA/) 直接放 EDA 工程、BOM 和原理图 PDF。[Library](Hardware/Library/) 放共用符号、封装和器件模型。 |
| [Firmware](Firmware/) | [Keil 工程](Firmware/Project/) · [板级支持](Firmware/BSP/) · [器件驱动](Firmware/Drivers/) · [控制算法](Firmware/Control/) · [应用逻辑](Firmware/App/) |
| [Mechanical](Mechanical/) | [零件与加工图](Mechanical/Parts/) · [总装模型与装配图](Mechanical/Assembly/) |
| [Tools](Tools/) | [上位机](Tools/UpperComputer/) · [参数标定和数据分析脚本](Tools/Scripts/) |

## 技术资料

- [Algorithm](Docs/Algorithm/) 放控制原理、公式推导、参数和验证依据。
- [Datasheet](Docs/Datasheet/) 按型号、文档版本和厂商链接整理器件资料。
- [Reference](Docs/Reference/) 放参考设计和学习资料，注明来源与许可。

## 开源项目参考

我们参考了手工饭（ShouGongFan）开源的 **Mini FOC 无刷平衡车 V2.0**。

- **立创开源硬件平台（原理图、PCB、物料清单）**\
  <https://oshwhub.com/nokia82/mini_balancecar>
- **Gitee（程序源码）**\
  <https://gitee.com/handmade-rice/Mini_BalanceCar_V2.0>

## 参与开发

先看[项目介绍](Docs/项目介绍.md)和[系统架构](Docs/系统架构.md)，再到 [Issues](https://github.com/Coke-Addictive/Foc_Balance_Car/issues) 认领任务，按[协作指南](CONTRIBUTING.md)提交修改。完成验证后，在[调试记录](Docs/调试记录.md)中写明板卡版次、固件提交号、装配条件、实测值和结论。
