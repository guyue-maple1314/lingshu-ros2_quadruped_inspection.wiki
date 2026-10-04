# 1.8 抗振抑扰的动态红外精准测温

## 验收指标

范围内偏差 ≤ 0.2 ℃；动态精度 ±0.5 ℃；效率提升 ≥ 10 倍

## 实现落点

C++：`thermal_visual_imu_synchronizer`、`thermal_image_stabilizer`、`emissivity_compensator`、`angle_distance_compensator`、`thermal_range_validator`、`tech_1_8_node`。Python：`thermal_anomaly_decision_node`、`thermal_metrics`。

## 关键参数

曝光 8 ms、焦距系数 400 px/(rad·ms)；同步容差 5 ms；角度 ±60°、距离 1–5 m、辐射率 (0,1]、修正系数 0.95–1.05；角度修正上限 1.10；异常高温阈值 80 ℃。

## 数据流

红外帧 + IMU → 同步与稳像 → 辐射率补偿 → 角度距离补偿 → 范围校验 → `/thermal_measurement`；超范围标 `out_of_range`，不按范围内精度发布。

## 相关文档

- [C++ 组件说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_execution_cpp/src/tech_1_8/README.md)
- [Python 模块说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_planning_py/inspection_planning_py/tech_1_8/README.md)
- [验收场景清单](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_tests/acceptance/tech_1_8/scenarios.md)

---

[返回首页](Home) ｜ [参数手册](Parameters) ｜ [接口手册](Interfaces)
