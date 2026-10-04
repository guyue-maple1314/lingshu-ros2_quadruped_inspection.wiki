# 1.2 风险与能耗约束的动态任务抢占与恢复

## 验收指标

多任务执行成功率 92.3%；抢占响应 ≤ 500 ms；安全电量策略按公式触发

## 实现落点

Python：`candidate_task_pool_node`、`task_value_evaluator`、`energy_constraint_node`、`battery_safety_policy`、`preemption_scheduler(+node)`、`scheduler_metrics`。C++：`task_lifecycle_executor`（`/execute_task` Action 服务端 + `/resume_task` 服务）、`task_progress_store`、`task_resume_executor`、`preemption_latency_monitor`。

## 关键参数

安全电量基准 30%、返航余量 10 个百分点、单位距离耗电 0.01 %/m；调度周期 0.1 s；评分权重 风险/收益/紧急度 = 1.0/1.0/1.0；任务进度按 2.0 s 均匀推进。

## 数据流

候选池 → 价值评分 → 能耗与安全电量判定 → `EXECUTE / PREEMPT / RESUME / CHARGE / WAIT`；`SOC ≤ safe_soc` 时保存进度、停发新任务并返航充电。

## 相关文档

- [C++ 组件说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_execution_cpp/src/tech_1_2/README.md)
- [Python 模块说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_planning_py/inspection_planning_py/tech_1_2/README.md)
- [验收场景清单](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_tests/acceptance/tech_1_2/scenarios.md)
- [配置参数文件](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_planning_py/config/battery_safety.yaml)

---

[返回首页](Home) ｜ [参数手册](Parameters) ｜ [接口手册](Interfaces)
