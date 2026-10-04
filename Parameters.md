# 参数手册

全量清单见 [数据参数清单](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/docs/数据参数清单.txt)；按技术的具体取值见 [参数数据表](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/docs/参数数据表.txt)；验收阈值集中在 [acceptance_thresholds.yaml](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_bringup/config/acceptance_thresholds.yaml)，代码不另设口径。

## 系统与传感器

| 参数 | 取值 |
|---|---|
| IMU / 足端力采样率 | 1000 Hz / 500 Hz |
| 视觉 / 红外帧率 | 30 fps / 30 fps |
| 麦克风阵列 | 8 通道 |
| QoS | 高频 best_effort + keep_last(1)；任务 reliable + transient_local(10)；事件 reliable + volatile(10) |

## 安全电量（1.2）

| 参数 | 取值 |
|---|---|
| 安全电量基准 | 30% |
| 返航额外余量 | 10 个百分点 |
| 单位距离耗电 | 0.01 %/m |
| 动态安全阈值 | `max(30%, 预计返航耗电 + 10pp)` |
| 新任务准入 | 电量 − 预计任务耗电 − 预计返航耗电 ≥ 10pp |

30% 是任务调度层的临时运行阈值，不是电池 BMS 的硬件保护值；实机完成最不利地形与最长返航路线标定前不得调低。

## 各技术关键参数

| 技术 | 关键参数 |
|---|---|
| 1.1 | 决策时间预算 500 ms；平台最高速度 1.5 m/s；禁止性约束命中即拒绝 |
| 1.3 | 观测 17 维 / 动作 12 维；足力归一 50 N；策略输出时效 100 ms |
| 1.4 | 机器人宽 0.46 m；安全裕度 0.10 m；最低视觉置信度 0.6 |
| 1.5 | 控制 500 Hz；足力阈值 30 N / 8 N；振动分级 1.5 / 3.0 / 5.0 m/s²；共振 3–12 Hz |
| 1.6 | 同步容差 5 ms；足力约束 50 N；关节 ±3.14 rad、±10 rad/s；航点容差 0.10 m |
| 1.7 | 栅格 0.05 m；权重 0.4 / 0.3 / 0.3；匹配半径 0.30 m；置信度下限 0.3 |
| 1.8 | 曝光 8 ms；角度 ±60°；距离 1–5 m；修正系数 0.95–1.05；角度修正上限 1.10 |
| 1.9 | 8 麦间距 0.03 m；无混叠上限约 5.71 kHz；告警置信度 0.5；音频时效 1.0 s |
