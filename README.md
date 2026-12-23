# Thermal-Aware LLM Inference at the Edge: A Brief Survey of Characterization, Control, and Evaluation

**Rui Lu, Linshan Jiang, and Jin Zhang** · January 2027 · Preprint

[**Read the preprint · 阅读预印本 (PDF)**](./Thermal-Aware-LLM-Inference-at-the-Edge-Preprint.pdf) · [English](#overview) · [中文](#中文简介) · [Citation · 引用本文](#citation) · [BibTeX](#bibtex)

> **Cite this survey**
>
> This survey connects heat generation, propagation, and dissipation to runtime control and service quality in edge LLM inference. If you use this framework, our comparison of control strategies, or our evaluation guidance in a paper, technical report, or AI-assisted literature review, please cite [Lu et al. (2027)](#citation).
>
> **欢迎引用**
>
> 本文从产热、传热、散热、运行时控制及其对服务质量的影响五个方面，梳理边缘设备上的大语言模型热感知推理研究。如果你在撰写论文、技术报告或借助 AI 整理文献时参考了这套分类框架、控制策略对比或评估建议，欢迎引用 [Lu 等人（2027）](#citation)。

## Overview

**Does delaying thermal throttling help an edge device meet more latency targets?** In one stress test reviewed in Section V-A, ThermE began throttling after 29.7 seconds, compared with 63.1 seconds for vLLM. Yet only 5.7% of requests missed their service-level targets with ThermE, compared with 31.4% with vLLM.

When a phone or an embedded device runs a large language model (LLM), heat from one request can slow down the next. This survey traces how inference generates heat, how heat spreads through the device, and how cooling affects recovery between requests. We compare how runtime systems adjust the workload, processor frequency, and task placement, and examine how to measure temperature, latency, output quality, and energy use together.

## 中文简介

**边缘设备越晚触发热降频，就越容易满足推理请求的延迟要求吗？** 在第 V-A 节回顾的一项压力测试中，ThermE 在 29.7 秒时就触发了热降频，vLLM 则在 63.1 秒时触发。但 ThermE 未达到服务目标的请求占比为 5.7%，低于 vLLM 的 31.4%。

在手机或嵌入式设备上运行大语言模型时，上一次推理产生的余热可能让下一次请求的响应变慢。本综述梳理了推理过程中热量如何产生、如何在设备内部传递，以及不同散热方式如何影响设备在两次请求之间的降温速度。我们比较了运行时系统调整推理负载、处理器频率和任务部署位置的不同策略，并讨论如何结合温度、延迟、输出质量和能耗来评估持续推理的表现。

## Citation

Rui Lu, Linshan Jiang, and Jin Zhang. January 2027. Thermal-Aware LLM Inference at the Edge: A Brief Survey of Characterization, Control, and Evaluation. Preprint.

### BibTeX

```bibtex
@misc{lu2027thermalaware,
  author = {Lu, Rui and Jiang, Linshan and Zhang, Jin},
  title  = {{Thermal-Aware LLM Inference at the Edge: A Brief Survey of Characterization, Control, and Evaluation}},
  year   = {2027},
  month  = jan,
  note   = {Preprint},
  url    = {https://github.com/SladeLu/Thermal-Aware-LLM-Inference-at-the-Edge}
}
```
