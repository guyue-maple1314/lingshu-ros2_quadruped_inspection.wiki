# 测试与复现

## 一键复现

```bash
bash tools/reproduce.sh
```

Windows：`powershell -ExecutionPolicy Bypass -File tools\reproduce.ps1`

## Python 单元测试（158 项）

位置：`ros2_ws/src/inspection_tests/unit_python/tech_1_1_to_1_9/`，共 20 个文件，覆盖五类内容：

| 类别 | 覆盖内容 |
|---|---|
| 决策与调度 | 结构化目标 schema、大模型客户端、任务价值评分、能耗约束、抢占调度、安全电量策略 |
| 运动与地形 | 地形参数化与随机化、训练与迁移指标、走廊规划、抑振指标 |
| 感知与诊断 | 定位指标、语义地图关联、测温指标与异常判定、声纹诊断 |
| 节点级逻辑 | 1.5 监督节点指标聚合、1.9 诊断节点推理与防自激 |
| 工程一致性 | 命名表两语言一致、topics.yaml 覆盖、接口登记、launch 注册、验收与参数表同步、模块引用完整 |

## C++ 冒烟测试

38 个组件源文件 + `smoke_test_core.cpp`，以 `-std=c++17 -Wall -Wextra -Wpedantic` 编译，零告警并断言通过，覆盖 1.1–1.9 全部纯逻辑组件（安全约束、观测组装、输出校验、走廊融合、抑振、同步、定位、位置匹配、温度补偿、波束形成等）。

依赖 ROS 与 BehaviorTree.CPP 的节点文件不在冒烟测试范围内，需在 ROS 2 环境构建后用 `colcon test` 验证。

## 集成与性能测试

位于 `inspection_tests/integration/` 与 `inspection_tests/performance/`，需 ROS 2 环境；三层连通、任务抢占、低电量返航等已实现，其余为占位桩，需在具备 ROS 环境的机器上补齐。
