# Foc_Balance_Car

从零开发一台采用磁场定向控制（FOC）的平衡车。本仓库集中管理电路板、嵌入式固件、控制算法、机械结构和联调工具。

**当前阶段**　RevA 主控板原理图设计。第一版采用 AT32F403ARGT7，在同一颗 MCU 上运行左右轮 FOC、姿态解算和平衡控制。先做主控板，预留通讯板接口，暂缓无线通讯板。

## RevA 主控板规划

| 图页 | 设计内容 | 进度 |
| --- | --- | --- |
| P1～P3 | MCU 最小系统、SWD 与串口调试、2S 电池输入、3.3 V 降压、USB 通信与充电 | 已有原理图，待联调验证 |
| P4 | 电池电压采样、整机开关、电机供电与保护 | 待设计，需复核充电期间的电机禁用和制动回馈路径 |
| P5、P6 | 左右轮各一路三相驱动和两相电流采样，共 6 路 PWM、4 路电流信号 | 待设计，先验证单轮再联调双轮 |
| P7 | IMU 姿态检测、供电滤波和数据就绪中断 | 待设计 |
| P8 | 左右轮磁编码器接口、通讯板扩展接口 | 待设计 |

电机、连接器和采样量程尚未确定。参考方案采用 MP6536、TLV9062、MPU6500 和 TLE5012B，最终选型以电机参数和装配尺寸为准。

### RevA 目标引脚分配

[Hardware/RevA](Hardware/RevA/) 保存从设计工程手动同步的备份。对照原理图时，先确认快照中的 J1 串口和 USB 插入检测已迁移到下表所列引脚。

| 功能 | MCU 引脚 | 连接与用途 |
| --- | --- | --- |
| 左轮 PWM | PA8、PA9、PA10 | 依次预留给 TMR1_CH1～CH3 |
| 右轮 PWM | PC6、PC7、PC8 | 依次预留给 TMR8_CH1～CH3 |
| UART4 调试 | PC10 / PC11 | `UART4_TX` 接 J1 第 5 脚，`UART4_RX` 接第 6 脚，调试器收发交叉连接，115200 8N1 |
| USB 插入检测 | PA15 | R8、R9 分压中点 `USB_DET`，高电平表示 VBUS 存在。关闭 JTAG、保留 SWD 后配置为无上下拉输入 |
| USB 数据 | PA11 / PA12 | 分别接 `USB_DM` / `USB_DP` |
| SWD 调试 | PA13 / PA14 | 分别接 SWDIO / SWCLK |

### 时钟与控制频率

外部 8 MHz 晶振经 PLL 30 倍频得到 240 MHz 主频。APB2 为 120 MHz，TMR1 和 TMR8 的计数时钟目标为 240 MHz。ADC 计划从 APB2 六分频得到 20 MHz。下表为初始调试目标，实测结果记入[调试记录](Docs/调试记录.md)。

| 信号或任务 | 目标频率 | 周期 |
| --- | ---: | ---: |
| 左右轮中心对齐 PWM | 20 kHz | 50 µs |
| 每轮电流采样触发、FOC 电流环及占空比更新 | 各 20 kHz | 每个完整 PWM 周期各一次 |
| IMU 读取、姿态解算 | 各 1 kHz | 1 ms |
| 直立环 | 500～1000 Hz | 1～2 ms |
| 速度环 | 100～200 Hz | 5～10 ms |
| 电池电压检测 | 10 Hz | 100 ms |

中心对齐模式下，预分频寄存器设为 0、周期寄存器设为 6000，计数器从 0 到 6000 再回到 0 构成一个完整周期。重复计数器为 0 时，峰顶和谷底都产生更新事件，合计 40 kHz。联调时需核对 ADC 触发点和占空比生效点，避免一个周期误跑两次电流环。

ADC 时钟决定单次转换耗时。以 7.5 个采样周期为例，单通道转换约需 `(7.5 + 12.5) / 20 MHz = 1 µs`，另计触发延迟。台架上需验证低侧电流采样窗口、运放建立时间和双路 FOC 最坏执行时间。

## 目录导航

| 目录 | 常用入口 |
| --- | --- |
| [Docs](Docs/) | [项目介绍与验收条件](Docs/项目介绍.md) · [系统架构](Docs/系统架构.md) · [硬件设计](Docs/硬件设计.md) · [软件设计](Docs/软件设计.md) · [调试记录](Docs/调试记录.md) |
| [Hardware](Hardware/) | [RevA](Hardware/RevA/) 直接放 EDA 工程、BOM 和原理图 PDF。[Library](Hardware/Library/) 放共用符号、封装和器件模型。 |
| [Firmware](Firmware/) | [WorkBench 配置](Firmware/AT32F403ARGT7_WorkBench.ATWP) · [Keil 工程](Firmware/project/MDK_V5/) · [工程源码](Firmware/project/src/) · [芯片库](Firmware/libraries/) |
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
