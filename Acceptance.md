# 验收与指标

## 九项指标

| 技术 | 必测场景 | 指标 |
|---|---|---|
| 1.1 | 状态变化、告警、语音 / 文字指令、异常切换 | 结构化指令成功率 ≥ 95%；异常切换 ≤ 500 ms |
| 1.2 | 多任务并发、突发高优先级、原任务恢复、低电量返航 | 多任务执行成功率 92.3%；抢占 ≤ 500 ms |
| 1.3 | 钢格网、坡道、楼梯、窄通道；仿真到实机 | 复杂地形通行率 > 90%；实机迁移成功率 96.8% |
| 1.4 | 46 cm 机器人通过 75 cm 通道 | 稳定通行；能力 +25%；改造成本 -90% 以上 |
| 1.5 | 钢格网振动、长距离巡检 | 步态异常率 -85% 以上；均速 ≥ 0.8 m/s；单次 2 km |
| 1.6 | 钢格网楼梯、弱纹理、激光退化 | 定位精度 ±2 cm |
| 1.7 | BIM 与 SLAM 对齐、检测事件定位 | 厘米级映射；位置报告准确率 ≥ 98% |
| 1.8 | 0.8 m/s 行进、±60°、1–5 m、不同辐射率 | 范围内偏差 ≤ 0.2 ℃；动态精度 ±0.5 ℃；效率 +10 倍以上 |
| 1.9 | 85 dB 背景噪声、典型故障样本 | SNR 15–20 dB；识别准确率 75% |

阈值取自 [acceptance_thresholds.yaml](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_bringup/config/acceptance_thresholds.yaml)，代码与测试不另设口径。

## 验收材料

每项技术在 [acceptance/](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_tests/acceptance) 下有独立目录，含说明（`README.md`）与场景清单（`scenarios.md`），逐项写明输入、预期与所需证据。

## 证据归档

| 层级 | 证据 |
|---|---|
| 纯逻辑 | 一键脚本输出、单元测试结果 |
| ROS 环境 | `colcon test` 结果、launch 截图、节点与话题列表 |
| 实机验收 | 现场记录、日志、轨迹、统计表，按场景逐项归档 |

提升类指标（+25%、-90%、+10 倍、-85% 等）需项目方提供统一基线后计算。
