# 构建与运行

完整环境说明见 [README「运行环境」](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/README.md)。

## 环境要求

| 项 | 版本 |
|---|---|
| 操作系统 | Ubuntu 22.04 LTS |
| ROS 2 | Humble Hawksbill |
| Python / C++ | 3.10 / C++17（clang++ 14+ 或 g++ 11+） |
| 行为树库 | BehaviorTree.CPP v4（需源码安装，Humble 官方源为 v3） |

## 构建与启动

```bash
source /opt/ros/humble/setup.bash
cd ros2_ws && colcon build --symlink-install
source install/setup.bash
ros2 launch inspection_bringup system.launch.py
```

系统级 launch 启动三层连通骨架：执行层心跳与 1.1 / 1.2 节点、规划层六个节点、ROS 网关。

## 按技术单独运行

```bash
ros2 launch inspection_bringup tech_1_1.launch.py   # 1.1 至 1.9 各有独立 launch
```

每个 launch 装配该技术的 C++ 节点与 Python 节点，参数默认值与 `inspection_bringup/config/` 一致。

## 纯逻辑验证（无需 ROS 2）

```bash
bash tools/reproduce.sh
```
