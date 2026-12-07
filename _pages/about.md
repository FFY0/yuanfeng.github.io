---
permalink: /
#title: "Academic Pages is a ready-to-fork GitHub Pages template for academic personal websites"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a Ph.D. candidate at USTC, jointly supervised by [Prof. Xike Xie](http://staff.ustc.edu.cn/~xkxie/) and [Prof. S. Kevin Zhou](https://scholar.google.com/citations?user=8eNm2GMAAAAJ&hl=en). I am also a research intern at the <img src="{{ site.url }}{{ site.baseurl }}/images/qwen.png" alt="" style="height:1em;vertical-align:-0.15em;"> **Qwen Team**, Alibaba, focusing on visual efficiency and intelligence for long-horizon, real-time interaction.

------

## Research Interests:

🎯 **Visual Efficiency and Intelligence.**

1. <span style="color:#002FA7;">**[Tech Report]**</span> Qwen-3.8-Omni-Flash: Towards Native Omni-Modal Agents. [link](https://arxiv.org/abs/2609.25611)

    *Core contributor, working on visual token efficiency and agentic capabilities.*

2. <span style="color:#BEBEBE;">**[arXiv]**</span> VisionWeave: Weaving Elastic Visual Representations as a Native Capability of MLLMs. [link](https://arxiv.org/abs/2610.07987)

    *We make elastic visual representation a native capability of MLLMs through self-distillation alone. The architecture has been validated on Qwen3.8-27B with 30K+ A100 hours.*

3. <span style="color:#002FA7;">**[Project Report]**</span> FrontierVideo: Benchmarking Coding Agents for Professional Video Production. [link](https://arxiv.org/abs/2611.39988) [homepage](https://frontiervideo.github.io/)

    *Co-first author. A benchmark of 100 professional video-production tasks that evaluates coding agents on editable, executable video creation.*

🎯 **LLM Efficiency.**

1. <span style="color:#002FA7;">**[NeurIPS 2025]**</span> Ada-KV: Optimizing kv cache eviction by adaptive budget allocation for efficient llm inference. [link](https://arxiv.org/abs/2407.11550)
  
    *We introduced the first head-wise adaptive cache compression method and open-sourced our code. Through active collaboration with the community, we have helped drive progress in head-wise cache compression, enabling many follow-up works. Explore our [github repo](https://github.com/FFY0/AdaKV)*

2. <span style="color:#002FA7;">**[ICML 2026]**</span> CriticalKV: Optimizing KV Cache Eviction from an Output Perturbation Perspective. [link](https://arxiv.org/abs/2502.03805v1)

    *We present the first perturbation-based analysis showing that KV cache eviction improves when integrating value-cache information with LLM pretrained parameters. We believe this work offes a novel theoretical perspective on KV cache importance estimation.*

3. <span style="color:#002FA7;">**[ICLR 2026]**</span> DefensiveKV: Taming the Fragility of KV Cache Eviction in LLM Inference. [link](https://openreview.net/forum?id=nJgS06sX3O)

    *We reveal the underlying stability assumption in KV cache eviction is inherently fragile, advocating a shift from average eviction loss optimization to worst-case risk control. We employ an extremely simple defensive aggregation (two-line code) to address this, reducing quality loss by up to 4.3× versus SOTA across 18 datasets.*

4. <span style="color:#002FA7;">**[EMNLP 2025 findings]**</span> SkewRoute: Training-Free LLM Routing for Knowledge Graph Retrieval-Augmented Generation via Score Skewness.  [link](https://arxiv.org/pdf/2505.23841)

    *We propose the first LLM routing method for KG-RAG, based on the observation of a strong correlation between query difficulty and the skewness of the RAG retrieval score distribution.*

🎯 **Learnable Data Compression through End-to-End Training.**

1. <span style="color:#002FA7;">**[AAAI 2023 Oral]**</span>  Meta-sketch: A neural data structure for estimating item frequencies of data streams. <span > [link](https://ojs.aaai.org/index.php/AAAI/article/view/25846)</span>
2. <span style="color:#002FA7;">**[ICLR 2024 Spotlight]**</span>  Mayfly: a Neural Data Structure for Graph Stream Summarization. <span >   [link](https://openreview.net/pdf?id=n7Sr8SW4bn)</span>
3. <span style="color:#002FA7;">**[TPAMI24]**</span>  Learning to Sketch: A Neural Approach to Item Frequency Estimation in Streaming Data. <span> [link](https://ieeexplore.ieee.org/abstract/document/10499867/) </span>
4. <span style="color:#002FA7;">**[ICML 2025]**</span>  Lego Sketch: A Scalable Memory-augmented Neural Network for Sketching Data Streams. <span> [link](https://openreview.net/forum?id=GPSmbdTZBm) </span>

------

## Selected Publications

For full publications, please refer to my  [google scholar](https://scholar.google.com/citations?user=d2ESOiIAAAAJ&hl=en).

1. <span style="color:#002FA7;">**[Tech Report]**</span> Qwen Team (**Yuan Feng** <sup>Core Contributor</sup>). "Qwen-3.8-Omni-Flash: Towards Native Omni-Modal Agents." ([paper](https://arxiv.org/abs/2609.25611)).

2. <span style="color:#BEBEBE;">**[arXiv]**</span> **Yuan Feng**, Qize Yang, Ruizhe Chen, Sibo Song, Haolin He, Muzhi Zhu, Zihan Liu, Yunfei Chu, Xize Cheng, Yuxuan Wang, Jin Xu, and Xike Xie. "VisionWeave: Weaving Elastic Visual Representations as a Native Capability of MLLMs." ([paper](https://arxiv.org/abs/2610.07987)).

3. <span style="color:#002FA7;">**[Project Report]**</span> FrontierVideo Team (**Yuan Feng** <sup>Co-First</sup>). "FrontierVideo: Benchmarking Coding Agents for Professional Video Production." ([paper](https://arxiv.org/abs/2611.39988)).

4. <span style="color:#002FA7;">**[ICLR 2026]**</span> **Yuan Feng**, Haoyu Guo, Junlin Lv,  S. Kevin Zhou, and Xike Xie. "DefensiveKV: Taming the Fragility of KV Cache Eviction in LLM Inference."  ([paper](https://openreview.net/forum?id=nJgS06sX3O), [code](https://github.com/FFY0/DefensiveKV)).

5. <span style="color:#002FA7;">**[NeurIPS 2025]**</span> **Yuan Feng**, Junlin Lv, Yukun Cao, Xike Xie, and S. Kevin Zhou. "Ada-kv: Optimizing kv cache eviction by adaptive budget allocation for efficient llm inference."  ([paper](https://arxiv.org/abs/2407.11550), [code](https://github.com/FFY0/AdaKV)).

6. <span style="color:#002FA7;">**[ICML 2026]**</span> **Yuan Feng**, Junlin Lv, Yukun Cao, Xike Xie, and S. Kevin Zhou. "Identify Critical KV Cache in LLM Inference from an Output Perturbation Perspective." ([paper](https://arxiv.org/abs/2502.03805v1), [code](https://github.com/FFY0/AdaKV-in-NVIDIA-kvpress/tree/criticalkv)).

7. <span style="color:#002FA7;">**[EMNLP 2025 findings]**</span> Wang Hairu, **Yuan Feng** <sup>Co-First</sup>, Yukun Cao, Xike Xie, and S. Kevin Zhou. "SkewRoute: Training-Free LLM Routing for Knowledge Graph Retrieval-Augmented Generation via Score Skewness" ( [paper](https://arxiv.org/pdf/2505.23841?), [code](https://github.com/hrwang00/SkewRoute).)

8. <span style="color:#002FA7;">**[ICML 2025]**</span> **Yuan Feng**, Yukun Cao, Wang Hairu, Xike Xie, and S. Kevin Zhou. "Lego Sketch: A Scalable Memory-augmented Neural Network for Sketching Data Streams. ([paper](https://openreview.net/forum?id=GPSmbdTZBm), [code](https://github.com/FFY0/LegoSketch_ICML))

9.  <span style="color:#002FA7;">**[ICLR 2024 Spotlight]**</span> **Yuan Feng**, Yukun Cao, Wang Hairu, Xike Xie, and S. Kevin Zhou. "Mayfly: a Neural Data Structure for Graph Stream Summarization." ([paper](https://openreview.net/pdf?id=n7Sr8SW4bn), [code](https://openreview.net/attachment?id=n7Sr8SW4bn&name=supplementary_material))

10.  <span style="color:#002FA7;">**[TPAMI 2024]**</span>  Yukun Cao, **Yuan Feng** <sup>Co-First</sup>, Hairu Wang, Xike Xie, and S. Kevin Zhou. "Learning to Sketch: A Neural Approach to Item Frequency Estimation in Streaming Data." ([paper](https://ieeexplore.ieee.org/abstract/document/10499867/), [code](https://github.com/FFY0/MetaSketch_TPAMI)).

------

## Selected Honors

* 2024 **PhD's First Prize Scholarship** in USTC

* 2022/2023 two times **Master’s First Prize Scholarship** in USTC

* 2021 **Outstanding Student Award** in HIT

* 2020/2021 two times **National Scholarship** in HIT

------

## Academic Service

Reviewer

* ICML, 2026
* NeurIPS, 2024 & 2025
* ICLR, 2024 & 2025 & 2026
* ICDE, 2024 & 2025

## Educations

* 2024.09 - , PhD candidate in Computer Science and Technology, University of Science and Technology of China (USTC).

* 2022.09 - 2024.06, Master in Computer Science and Technology, University of Science and Technology of China (USTC).

* 2018.09 - 2022.06, Bachelor in Software Engineering, Harbin Institute of Technology (HIT).
