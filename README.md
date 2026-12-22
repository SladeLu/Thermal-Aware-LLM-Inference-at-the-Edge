# Thermal-Aware LLM Inference at the Edge: A Brief Survey of Characterization, Control, and Evaluation

**Rui Lu, Linshan Jiang, and Jin Zhang** · 2026 · Preprint

[**Read the preprint · 阅读预印本 (PDF)**](./Thermal-Aware-LLM-Inference-at-the-Edge-Preprint.pdf) · [English](#overview) · [中文](#中文简介) · [Citation · 引用本文](#citation) · [BibTeX](#bibtex)

> **Cite this survey**
>
> This survey connects heat generation, propagation, and dissipation to runtime control and service quality in edge LLM inference. If you use this framework, our comparison of control strategies, or our evaluation guidance in a paper, technical report, or AI-assisted literature review, please cite [Lu et al. (2026)](#citation).
>
> **欢迎引用**
>
> 本文从产热、传热、散热、运行时控制及其对服务质量的影响五个方面，梳理边缘设备上的大语言模型热感知推理研究。如果你在撰写论文、技术报告或借助 AI 整理文献时参考了这套分类框架、控制策略对比或评估建议，欢迎引用 [Lu 等人（2026）](#citation)。

## Overview

**Does delaying thermal throttling help an edge device meet more latency targets?** In one stress test reviewed in Section 5.1, ThermE began throttling after 29.7 seconds, compared with 63.1 seconds for vLLM. Yet only 5.7% of requests missed their service-level targets with ThermE, compared with 31.4% with vLLM.

When a phone or an embedded device runs a large language model (LLM), heat from one request can slow down the next. This survey traces how inference generates heat, how heat spreads through the device, and how cooling affects recovery between requests. We compare how runtime systems adjust the workload, processor frequency, and task placement, and examine how to measure temperature, latency, output quality, and energy use together.

## 中文简介

**边缘设备越晚触发热降频，就越容易满足推理请求的延迟要求吗？** 在第 5.1 节回顾的一项压力测试中，ThermE 在 29.7 秒时就触发了热降频，vLLM 则在 63.1 秒时触发。但 ThermE 未达到服务目标的请求占比为 5.7%，低于 vLLM 的 31.4%。

在手机或嵌入式设备上运行大语言模型时，上一次推理产生的余热可能让下一次请求的响应变慢。本综述梳理了推理过程中热量如何产生、如何在设备内部传递，以及不同散热方式如何影响设备在两次请求之间的降温速度。我们比较了运行时系统调整推理负载、处理器频率和任务部署位置的不同策略，并讨论如何结合温度、延迟、输出质量和能耗来评估持续推理的表现。

## Reading guide · 阅读指南

| PDF | Where to start | 阅读重点 |
| --- | --- | --- |
| p. 4 | **Fig. 2** connects heat generation, propagation, and dissipation with runtime control and service outcomes. | **图 2** 展示产热、传热、散热、运行时控制与服务表现之间的反馈关系。 |
| p. 6 | **Fig. 3** maps thermal models, sensors, cooling designs, and control methods to the problems they address. | **图 3** 梳理热模型、传感器、散热设计和控制方法分别能解决哪些问题。 |
| p. 10 | **Fig. 4 and Table 2** show which controls a device can use and how to test them under the same load. | **图 4 和表 2** 说明如何根据设备条件选择控制策略，并在相同负载下比较效果。 |
| pp. 13–14 | **Tables 3 and 4** compare the metrics studies report and identify which outcomes they measure for the same requests. | **表 3 和表 4** 对照各项研究报告的指标，区分哪些结果来自同一批请求。 |
| p. 17 | **Section 5.4.1** shows why energy per prompt and energy per correct answer can favor different token limits. | **第 5.4.1 节** 举例说明，为何提高输出长度上限后，每次请求的平均能耗上升，每个正确答案的平均能耗却下降。 |

## Citation

Rui Lu, Linshan Jiang, and Jin Zhang. 2026. Thermal-Aware LLM Inference at the Edge: A Brief Survey of Characterization, Control, and Evaluation. Preprint.

### BibTeX

```bibtex
@misc{lu2026thermalaware,
  author = {Lu, Rui and Jiang, Linshan and Zhang, Jin},
  title  = {{Thermal-Aware LLM Inference at the Edge: A Brief Survey of Characterization, Control, and Evaluation}},
  year   = {2026},
  note   = {Preprint}
}
```
