# 团队协作指南

## 第一次加入

收到邀请后，用对应的 GitHub 账号接受邀请。在准备存放项目的父目录执行以下命令。已有本地仓库的成员直接进入项目目录即可。

```bash
git clone https://github.com/Coke-Addictive/Foc_Balance_Car.git
cd Foc_Balance_Car
git remote -v
```

## 完成第一个任务

在 [Issues](https://github.com/Coke-Addictive/Foc_Balance_Car/issues) 写明负责人、交付文件、完成条件和依赖项。以下用补充坐标定义举例。每次开始新任务，先用 `git status` 检查本地修改。

```bash
git status
git switch main
git pull --ff-only
git switch -c docs/vehicle-axes
```

在[系统架构](Docs/系统架构.md#车体坐标与方向)中补充车体坐标和方向后，检查并提交本次涉及的文件。

```bash
git diff -- "Docs/系统架构.md"
git add -- "Docs/系统架构.md"
git diff --cached
git commit -m "docs: 补充车体坐标和俯仰角正方向"
git push -u origin docs/vehicle-axes
```

在 [Pull requests](https://github.com/Coke-Addictive/Foc_Balance_Car/pulls) 选择 `New pull request`，把 `base` 设为 `main`，`compare` 选自己的任务分支。请受影响的队友评审，确认后再合并。开发和合并流程是团队约定。

## 分工与交接

| 工作类型 | 分支名示例 | 评审时附上 |
| --- | --- | --- |
| 需求和接口 | `docs/vehicle-axes` | 坐标图、单位、符号示例 |
| 电路设计 | `hw/reva` | 原理图或 PCB 预览、变更说明、检查结果 |
| 嵌入式固件 | `fw/imu-readout` | 目标板、编译结果、实测或尚未验证的项目 |
| 机械结构 | `mech/motor-mount` | 装配图、安装基准、关键尺寸 |
| 调试工具 | `tools/serial-plot` | 运行命令、示例输入与输出 |

- 同一份难以合并的 EDA 或 CAD 文件，同一时间由一位成员编辑。开始前在 Issue 里注明文件路径和当前负责人，交接时写明最新提交号。
- 改动车体方向时更新[系统架构](Docs/系统架构.md)，改动引脚或安装孔位时更新[硬件设计](Docs/硬件设计.md)，改动数据格式时更新[软件设计](Docs/软件设计.md)。请接口两端的负责人共同确认。
- 提交前确认没有本机密码、密钥、绝对路径依赖、临时编译文件和大体积原始日志。仅本机使用的资料可以放在仓库根目录的 `Local/`。
- 空目录使用 `.gitkeep` 占位。目录放入实际文件后可移除相应占位文件。
