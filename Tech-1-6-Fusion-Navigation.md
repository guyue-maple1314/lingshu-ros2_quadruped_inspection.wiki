# 1.6 弱纹理环境高精度融合导航

## 验收指标

定位精度 ±2 cm；退化维持率 ≥ 90%

## 实现落点

C++：`multi_sensor_synchronizer`、`kinematic_constraint_builder`、`tightly_coupled_localizer`、`localization_degradation_monitor`、`navigation_executor`、`tech_1_6_node`（`/navigate_goal` Action 服务端）。Python：`fusion_navigation_planner_node`、`localization_status_evaluator`、`localization_metrics`。

## 关键参数

同步容差 5 ms；足端力约束 50 N；关节 ±3.14 rad、±10 rad/s；有效源少于 2 判 Lost；航点容差 0.10 m；退化速度因子 0.3；导航超时 60 s。

## 数据流

五源同步 → 运动学约束 → 紧耦合定位 → 退化监控（激光失效降级，不伪造有效状态）→ `/fusion_pose` 输出 + `/navigate_goal` 导航执行。

## 相关文档

- [C++ 组件说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_execution_cpp/src/tech_1_6/README.md)
- [Python 模块说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_planning_py/inspection_planning_py/tech_1_6/README.md)
- [验收场景清单](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_tests/acceptance/tech_1_6/scenarios.md)

---

[返回首页](Home) ｜ [参数手册](Parameters) ｜ [接口手册](Interfaces)
