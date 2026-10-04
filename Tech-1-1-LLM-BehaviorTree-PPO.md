# 1.1 大模型—行为树—PPO 双环协同

## 验收指标

结构化指令成功率 ≥ 95%；异常切换 ≤ 500 ms

## 实现落点

Python：`llm_client`（DeepSeek 后端 + 本地桩）、`goal_schema`、`llm_online_decision_node`、`goal_replanner_node`、`decision_context_builder`、`decision_metrics`。C++：`tech_1_1_node`、`bt_task_executor`（BehaviorTree.CPP v4）、`behavior_tree_nodes`、`goal_safety_validator`、`abnormal_switch_monitor`、`ppo_runtime_controller`。

## 关键参数

`llm_backend=deepseek`、`llm_model=deepseek-chat`、`llm_timeout_sec=30`；决策时间预算 500 ms；平台最高速度 1.5 m/s；禁止性约束关键词命中即拒绝。

## 数据流

`/operator_instruction` 或 `/inspection_alert` → Python 生成 `/structured_goal` → C++ 安全校验 → `/execute_task` 执行；突发异常在 500 ms 内完成切换。

## 相关文档

- [C++ 组件说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_execution_cpp/src/tech_1_1/README.md)
- [Python 模块说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_planning_py/inspection_planning_py/tech_1_1/README.md)
- [验收场景清单](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_tests/acceptance/tech_1_1/scenarios.md)

---

[返回首页](Home) ｜ [参数手册](Parameters) ｜ [接口手册](Interfaces)
