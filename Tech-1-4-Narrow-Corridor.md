# 1.4 极窄通道智能感知与通行

## 验收指标

机器人宽 46 cm 稳定通过 75 cm 通道；通行能力 +25%；改造成本 -90%

## 实现落点

C++：`dynamic_pointcloud_segmenter`、`visual_texture_validator`、`corridor_fusion`、`narrow_corridor_executor`、`tech_1_4_node`。Python：`narrow_corridor_path_planner(+node)`、`corridor_plan_validator`、`corridor_metrics`。

## 关键参数

机器人宽度 0.46 m、安全裕度 0.10 m、最低视觉置信度 0.6。

## 数据流

点云分割提取边界与中心线 → 视觉纹理验证 → 走廊融合（视觉不过则不通行）→ 窄道执行状态机。

## 相关文档

- [C++ 组件说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_execution_cpp/src/tech_1_4/README.md)
- [Python 模块说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_planning_py/inspection_planning_py/tech_1_4/README.md)
- [验收场景清单](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_tests/acceptance/tech_1_4/scenarios.md)

---

[返回首页](Home) ｜ [参数手册](Parameters) ｜ [接口手册](Interfaces)
