# ULVZ Imaging

**核幔边界超低速区的地震成像** · Seismic imaging of ultra-low velocity zones

当地震 P 波在核幔边界反射并返回地表时，地震台站可以记录到这段反射波，称为 **PcP**。如果反射点上方有一层地震波传播速度显著降低的物质，台站记录到的波形会发生怎样的变化？

这个项目从一维模型出发，研究超低速区（ultra-low velocity zone，**ULVZ**）对 PcP 波形的影响，为利用地震记录约束核幔边界附近的结构提供依据。

## 如何比较两条波形

1. **建立参照。** 用 [PREM 地球参考模型](https://doi.org/10.1016/0031-9201%2881%2990046-7) 计算一条合成地震记录，再用加入超低速层的模型计算另一条。
2. **核对配对条件。** 确认两次模拟中的实际震源深度、接收位置和采样时刻一致，再截取相同的 PcP 时间窗。
3. **提取差异。** 在每个采样时刻，用含超低速层的波形减去参考波形，得到随时间变化的波形扰动 Δu(t)。

## 研究问题

给定一个新的超低速层模型，哪种方法更能准确地重建 PcP 波形？

| 方法 | 如何得到预测波形 |
| --- | --- |
| 差分预测 | 预测扰动 Δu(t)，再加回 PREM 参考波形 |
| 直接预测 | 从模型参数直接预测完整波形 |
| 插值 | 利用参数相近的已有模型及其合成波形进行估计 |

比较时，三种方法都以同一目标模型的数值正演波形为参照。

> 本仓库目前仅提供项目介绍，尚未发布代码、波形数据或实验结果。

<details>
<summary>English · Project overview</summary>

### How does an ultra-low velocity zone affect PcP?

PcP is a compressional wave that reflects off the core–mantle boundary. This project investigates how a thin, low-velocity layer above that boundary changes the reflected waveform.

I pair synthetic seismograms from a one-dimensional ULVZ model and the Preliminary Reference Earth Model (PREM). After checking source depth, receiver location and sample times, I subtract the PREM trace from the ULVZ trace within the same PcP window.

The central question is whether predicting this difference and adding it back to the reference trace recovers the waveform more accurately than predicting the full trace directly or interpolating between nearby models. The comparison uses the same numerical simulation as the reference for all three approaches.

This repository currently contains the project overview only.

</details>
