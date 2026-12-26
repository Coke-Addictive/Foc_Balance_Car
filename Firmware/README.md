# 嵌入式固件

按独立编译与烧录的目标组织工程。`Controller/` 用于主控。`MotorDriver/` 预留给独立电机驱动固件。若一颗 MCU 同时运行平衡控制和电机控制，两者可以放在同一个工程中。`Common/` 放多个目标确实共用的代码和协议定义。

| 主控目录 | 内容 |
| --- | --- |
| [Project](Controller/Project/) | 工程入口、启动配置与链接配置 |
| [Libraries](Controller/Libraries/) | MCU 厂商库和版本说明 |
| [Middlewares](Controller/Middlewares/) | 操作系统及其他中间件，按选型引入 |
| [BSP](Controller/BSP/) | GPIO、ADC、PWM、UART 及板级映射 |
| [Drivers](Controller/Drivers/) | IMU、编码器、栅极驱动器等器件接口 |
| [Control](Controller/Control/) | FOC、PID、滤波、姿态解算与平衡控制 |
| [Service](Controller/Service/) | 通信、参数管理等服务 |
| [App](Controller/App/) | 应用状态、任务和各模块的协作 |
| [System](Controller/System/) | 初始化和系统配置 |

提交首个工程时，补充目标板版次、工具链和依赖版本、打开方式、编译步骤和已验证范围。请队友从新克隆的仓库验证工程可以独立打开和编译。
