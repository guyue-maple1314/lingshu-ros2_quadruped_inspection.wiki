# 灵枢巡检机器人 LingShu Inspector

基于 ROS 2 三层架构的四足机械狗巡检机器人：C++ 执行层负责实时控制与感知，Python 规划决策层负责任务与决策，人机交互层负责展示与指令。覆盖 9 项核心技术（1.1–1.9）。

**版本**：V0.9.5 ｜ **团队**：青岛港湾职业技术学院 · 灵枢智行团队（qdgw / lszx_byc）
**仓库**：https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection

## 三层架构

| 层 | 语言 | 包 | 职责 |
|---|---|---|---|
| 执行层 | C++17 | `inspection_execution_cpp` | 传感器接入、行为树、安全校验、PPO / MPC / 导航控制、信号处理 |
| 规划决策层 | Python 3.10 | `inspection_planning_py` | 结构化目标、任务调度、重规划、训练与诊断 |
| 人机交互层 | JavaScript | ROS WebSocket 网关 | 指令输入、状态 / 任务 / 地图 / 热像 / 声纹展示 |

## 三分钟复现（无需 ROS 2）

```bash
git clone https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection.git
cd lingshu-ros2_quadruped_inspection
bash tools/reproduce.sh
```

Windows：`powershell -ExecutionPolicy Bypass -File tools\reproduce.ps1`

预期结果：158 项 Python 单元测试全部通过；38 个 C++ 组件源文件加冒烟测试以 `-Wall -Wextra -Wpedantic` 零告警编译、断言全部通过。

## 九项核心技术索引

| 编号 | 技术 | 详情 |
|---|---|---|
| 1.1 | 大模型—行为树—PPO 双环协同 | [详情](Tech-1-1-LLM-BehaviorTree-PPO) |
| 1.2 | 风险与能耗约束的动态任务抢占与恢复 | [详情](Tech-1-2-Task-Preemption-Recovery) |
| 1.3 | 面向多场景的机器人运动智能迁移 | [详情](Tech-1-3-Locomotion-Transfer) |
| 1.4 | 极窄通道智能感知与通行 | [详情](Tech-1-4-Narrow-Corridor) |
| 1.5 | 钢格网地面主动抑振 | [详情](Tech-1-5-Grating-Vibration) |
| 1.6 | 弱纹理环境高精度融合导航 | [详情](Tech-1-6-Fusion-Navigation) |
| 1.7 | 高精度时空融合的语义地图构建与定位 | [详情](Tech-1-7-Semantic-Map) |
| 1.8 | 抗振抑扰的动态红外精准测温 | [详情](Tech-1-8-Thermal-Measurement) |
| 1.9 | 强噪声环境下的定向声纹早期诊断 | [详情](Tech-1-9-Acoustic-Diagnosis) |

## 导航

- [快速开始](Quickstart) — 环境、克隆、一键复现、ROS 环境构建
- [系统架构](System-Architecture) — 分层职责、包结构、主要数据流
- [接口手册](Interfaces) — 话题 / 服务 / 动作 / 消息速查
- [参数手册](Parameters) — 关键参数与阈值
- [构建与运行](Build-and-Run) — Ubuntu + ROS 2 Humble 完整步骤
- [测试与复现](Testing-and-Reproduction) — 测试构成与预期输出
- [验收与指标](Acceptance) — 九项指标、场景与证据归档
- [常见问题](FAQ) — 高频疑问
- [版本发布](Releases) — 版本记录
- [版权与使用须知](License-and-Notice)
