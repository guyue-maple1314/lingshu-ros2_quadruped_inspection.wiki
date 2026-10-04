# 接口手册

完整字段定义见 [docs/interfaces.md](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/docs/interfaces.md)；名称常量见 `common/topic_names.*`。

## 业务话题（15）

| 话题 | 消息 | 方向 | 技术 |
|---|---|---|---|
| `/robot_state` | `RobotState` | C++ → Python / JS | 1.1 / 1.2 |
| `/operator_instruction` | `OperatorInstruction` | JS → Python / C++ | 1.1 |
| `/inspection_alert` | `InspectionAlert` | C++ / Python → Python / JS | 1.1 / 1.7 / 1.8 / 1.9 |
| `/structured_goal` | `StructuredGoal` | Python → C++ | 1.1 |
| `/task` | `Task` | Python → C++ / JS | 1.2 |
| `/energy_constraint` | `EnergyConstraint` | Python → C++ / JS | 1.2 |
| `/task_decision` | `TaskDecision` | Python → C++ / JS | 1.2 |
| `/terrain_observation` | `TerrainObservation` | C++ → Python / C++ | 1.3 |
| `/grating_status` | `GratingStatus` | C++ → Python / JS | 1.5 |
| `/corridor_state` | `CorridorState` | C++ → Python / JS | 1.4 |
| `/fusion_pose` | `FusionPose` | C++ → Python / JS | 1.6 |
| `/semantic_alarm` | `SemanticAlarm` | C++ → Python / JS | 1.7 |
| `/thermal_measurement` | `ThermalMeasurement` | C++ → Python / JS | 1.8 |
| `/acoustic_diagnosis` | `AcousticDiagnosis` | C++ / Python → Python / JS | 1.9 |
| `/acoustic_mono` | `AcousticFrame` | C++ → Python | 1.9 |

## 服务与动作

| 名称 | 类型 | 作用 |
|---|---|---|
| `/validate_goal` | `ValidateGoal` | 执行前校验结构化目标与安全约束 |
| `/resume_task` | `ResumeTask` | 从已保存进度恢复被抢占任务 |
| `/execute_task` | `ExecuteTask` | 巡检 / 异常 / 采集长任务，含反馈、取消、抢占 |
| `/navigate_goal` | `NavigateGoal` | 动态目标导航，服务端在 `tech_1_6_node` |

## 消息（15）

`RobotState`、`OperatorInstruction`、`InspectionAlert`、`StructuredGoal`、`Task`、`EnergyConstraint`、`TaskDecision`、`TerrainObservation`、`GratingStatus`、`CorridorState`、`FusionPose`、`SemanticAlarm`、`ThermalMeasurement`、`AcousticDiagnosis`、`AcousticFrame`。

## 原始传感器话题

`/imu`（1000 Hz）、`/foot_force`（500 Hz）、`/lidar_scan`、`/image`（30 fps）、`/thermal_image`（30 fps）、`/audio_multi_channel`（8 通道）当前经抽象适配器读取，接入真实传感器后改为订阅。
