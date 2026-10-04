# 系统架构

## 包结构

| 包 | 语言 | 内容 |
|---|---|---|
| `inspection_interfaces` | msg / srv / action | 15 个消息、2 个服务、2 个动作 |
| `inspection_execution_cpp` | C++17 | 行为树（BehaviorTree.CPP v4）、安全校验、PPO 运行时、MPC 抑振、融合定位、点云与信号处理 |
| `inspection_planning_py` | Python 3.10 | 大模型目标生成、任务池与调度、安全电量策略、离线训练与迁移指标、诊断决策 |
| `inspection_bringup` | YAML / launch | 13 个 launch、QoS、坐标系、设备与验收阈值 |
| `inspection_tests` | Python / C++ | 单元、集成、性能测试与九项技术验收材料 |

## 设计规则

1. **高频闭环下沉 C++**：IMU 1000 Hz、足端力 500 Hz、运动控制、融合估计、点云与音频前处理全部在 C++，不经过 Python 或浏览器。
2. **决策与执行解耦**：Python 只发布结构化目标、任务计划与诊断结论；关节级命令只由 C++ 产生。
3. **硬件走抽象适配器**：本体 SDK、IMU、足力、激光、相机、红外、麦克风均通过抽象接口注入，未接入时标记为无效，不伪造数据。
4. **命名集中管理**：节点名与话题名分别在 `common/node_names.*`、`common/topic_names.*` 定义，代码不散写字符串。
5. **不虚构结果**：超量程、数据过期、有效源不足、模型缺失等情况下明确输出「无效 / 未定位 / 不判定」。

## 主要数据流

| 链路 | 路径 |
|---|---|
| 指令到执行 | `/operator_instruction` → `/structured_goal` → C++ 安全校验 → `/execute_task` |
| 任务调度 | `/task` + `/energy_constraint` → 调度决策 → `/task_decision` → 取消 / 恢复 / 返航 |
| 运动控制 | IMU + 足端力 → 观测组装 → 策略推理 → 关节命令（1.3）；500 Hz 抑振闭环（1.5） |
| 导航定位 | 五源同步 → 紧耦合定位 → `/fusion_pose` → `/navigate_goal` |
| 检测到位置 | `/thermal_measurement`、`/acoustic_diagnosis` → `/inspection_alert` → `/semantic_alarm` |

## 相关文档

- [README（结构与环境说明）](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/README.md)
- [接口说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/docs/interfaces.md)
- [坐标系说明（14 个）](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/docs/coordinate_frames.md)
