# 1.5 钢格网地面主动抑振

## 验收指标

步态异常率降低 85% 以上（≤15%）；平均速度 ≥ 0.8 m/s；单次巡检 ≥ 2 km

## 实现落点

C++：`foot_contact_estimator`、`vibration_estimator`、`mpc_vibration_controller`、`grating_metrics_recorder`、`tech_1_5_node`（500 Hz 独立高频线程 + 10 Hz 状态发布）。Python：`grating_motion_supervisor_node`、`grating_metrics`。

## 关键参数

控制频率 500 Hz；实心地面足力阈值 30 N、钢格网最低力 8 N；振动分级 1.5 / 3.0 / 5.0 m/s²；共振频段 3–12 Hz。

## 数据流

足端力 + IMU → 接触与振动估计 → MPC 抑振（求解器未注入时不修正）→ 经 `/grating_status` 输出实测指标；无实测数据时 `valid=false`。

## 相关文档

- [C++ 组件说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_execution_cpp/src/tech_1_5/README.md)
- [Python 模块说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_planning_py/inspection_planning_py/tech_1_5/README.md)
- [验收场景清单](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_tests/acceptance/tech_1_5/scenarios.md)

---

[返回首页](Home) ｜ [参数手册](Parameters) ｜ [接口手册](Interfaces)
