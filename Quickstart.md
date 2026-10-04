# 快速开始

## 一、验逻辑（无需 ROS 2）

需要 Python 3.8+ 与 `clang++` 或 `g++`：

```bash
git clone https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection.git
cd lingshu-ros2_quadruped_inspection
bash tools/reproduce.sh
```

Windows：`powershell -ExecutionPolicy Bypass -File tools\reproduce.ps1`

脚本依次执行 Python 单元测试（158 项，含节点级逻辑与工程一致性检查）与 C++ 冒烟测试（38 个组件源文件 + 冒烟程序，脱离 ROS 编译并跑断言）。

## 二、完整链路（Ubuntu 22.04 + ROS 2 Humble）

```bash
source /opt/ros/humble/setup.bash
cd ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch inspection_bringup system.launch.py
```

按技术单独启动：`ros2 launch inspection_bringup tech_1_1.launch.py`（1.1 至 1.9 各有独立 launch）。依赖安装与 BehaviorTree.CPP v4 编译见 [构建与运行](Build-and-Run)。

## 三、可选：大模型后端

结构化目标生成默认使用 DeepSeek，密钥经环境变量注入，不写入仓库：

```bash
export DEEPSEEK_API_KEY=<密钥>
```

未设置时节点自动回退本地桩实现，链路仍可跑通。

## 下一步

- 每项技术做了什么：[九项核心技术索引](Home#九项核心技术索引)
- 参数取值：[参数手册](Parameters)
- 按指标验收：[验收与指标](Acceptance)
