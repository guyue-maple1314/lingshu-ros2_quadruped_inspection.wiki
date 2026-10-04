# 1.9 强噪声环境下的定向声纹早期诊断

## 验收指标

输出 SNR 15–20 dB；典型故障识别准确率 ≥ 75%

## 实现落点

C++：`microphone_synchronizer`、`directional_beamformer`、`spatial_filter`、`snr_estimator`、`tech_1_9_node`（发布 `/acoustic_diagnosis` 与 `/acoustic_mono`）。Python：`acoustic_model_loader`、`adaptive_deep_filter_node`、`acoustic_fault_diagnosis_node`、`acoustic_metrics`。

## 关键参数

8 路麦克风、间距 0.03 m、声速 343 m/s、无混叠上限约 5.71 kHz；同步最大时延 20 ms；告警置信度阈值 0.5；音频帧时延上限 1.0 s。

## 数据流

多通道音频 → 同步 → 定向波束形成 → 空间滤波与 SNR 估计 → `/acoustic_mono` 交 Python 模型推理 → 回填 `fault_class`；无模型或无新鲜音频时不回填。

## 相关文档

- [C++ 组件说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_execution_cpp/src/tech_1_9/README.md)
- [Python 模块说明](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_planning_py/inspection_planning_py/tech_1_9/README.md)
- [验收场景清单](https://github.com/guyue-maple1314/lingshu-ros2_quadruped_inspection/blob/main/ros2_ws/src/inspection_tests/acceptance/tech_1_9/scenarios.md)

---

[返回首页](Home) ｜ [参数手册](Parameters) ｜ [接口手册](Interfaces)
