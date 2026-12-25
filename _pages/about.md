---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>
# About Me
I'm a fourth year Ph.D student from the College of Information Science & Electronic Engineering, Zhejiang University. My research interests include model compression (typically vector quantization) and edge accelerators. Currently, I'm investigating Robotic-Use Agents and Low-bit Training.

I'm fortunate to be advised by [Prof. Haibin Shen](https://person.zju.edu.cn/en/7fj86kj). Currently, I'm a research intern at Robbyant, mentored by [Prof. Yinghao Xu](https://justimyhxu.github.io/) and [Dr. Zifan Shi](https://vivianszf.github.io/). I'm also working closely with [Prof. Haotong Qin](https://htqin.github.io/) and [Prof. Chaojian Li](https://licj15.github.io/). I used to be a research intern at VIVO Mobile Communication. 

[Download CV (PDF)](/assets/resume_english.pdf)

# 🔥 News
- *2026.09*: 🎉 DSAQuant is accepted by NeurIPS 2026.
- *2026.07*: 🎉 Lingbot-VA2.0 is released!
- *2026.01*: 🎉 ResComp is accepted by ICLR 2026.
- *2025.06*: 🎉 SSVQ & ViM-VQ accepted by ICCV 2025.
- *2024.12*: 🎉 VQ4DiT is accepted by AAAI 2025.
- *2024.10*: 🎉 MVQ is accepted by ASPLOS 2025.

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026 </div><img src='images/dsaquant.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DSAQuant: Denoising-Stage-Aligned Quantization-Aware Training for Video Generation](https://arxiv.org/abs/2609.04031)

**Shuaiting Li**, Zelin Gao, Haibin Shen, Yujun Shen, Haotong Qin*, Yinghao Xu*
 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- A QAT framework aligned with the stage-wise nature of video diffusion. [website](https://robbyant-research.github.io/DSAQuant/)   [code](https://github.com/robbyant-research/DSAQuant)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TECH REPORT </div><img src='images/VA2.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Native Video-Action Pretraining for Generalizable Robot Control](https://arxiv.org/html/2607.08639v1)

Robbyant Team
 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- A video-action foundation model built from the ground up for embodiment. [website](https://technology.robbyant.com/lingbot-va-v2)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR2026 </div><img src='images/iclr.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Rethinking Residual Errors in Compensation-based LLM Quantization](https://arxiv.org/abs/2604.07955)

**Shuaiting Li**, Juncan Deng, Kedong Xu, Rongtao Deng, Hong Gu, Minghan Jiang, Haibin Shen, Kejie Huang
 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- A LLM PTQ algorithm, generalization to GPTAQ. [code](https://github.com/list0830/ResComp)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ASPLOS 2025</div><img src='images/ASPLOS.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MVQ: Towards Efficient DNN Compression and Acceleration with Masked Vector Quantization](https://dl.acm.org/doi/abs/10.1145/3669940.3707268)

**Shuaiting Li**, Chengxuan Wang, Juncan Deng, Zeyu Wang, Zewen Ye, Zongsheng Wang, Haibin Shen, Kejie Huang
 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- A highly efficient HW-SW co-designed system for Vector Quantization. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='images/SSVQ.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SSVQ: Unleashing the Potential of Vector Quantization with Sign-Splitting](https://arxiv.org/abs/2503.08668) 

**Shuaiting Li**, Juncan Deng, Chenxuan Wang, Kedong Xu, Rongtao Deng, Hong Gu, Haibin Shen, Kejie Huang
 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- A new Vector Quantization paradigm, simple but effective. [code](https://github.com/list0830/SSVQ)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='images/VIMVQ.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[ViM-VQ: Efficient Post-Training Vector Quantization for Visual Mamba](https://arxiv.org/pdf/2503.09509)

Juncan Deng, **Shuaiting Li**, Zeyu Wang, Kedong Xu, Hong Gu, Kejie Huang
 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- The first sub-2bit Vector Quantization solution for Visual Mambas. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2025</div><img src='images/VQ4DIT.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[VQ4DiT: Efficient Post-Training Vector Quantization for Diffusion Transformers](https://ojs.aaai.org/index.php/AAAI/article/view/33782) 

Juncan Deng, **Shuaiting Li**, Zeyu Wang, Hong Gu, Kedong Xu, Kejie Huang
 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- The first 2bit Vector Quantization solution for Diffusion in Transformers. [code](https://github.com/dengjuncan/VQ4DiT)
</div>
</div>

- ``Arxiv`` [Efficiency meets fidelity: A novel quantization framework for stable diffusion](https://arxiv.org/abs/2412.06661), **Shuaiting Li**, Juncan Deng, Zeyu Wang, Kedong Xu, Rongtao Deng, Hong Gu, Haibin Shen, Kejie Huang
- ``Arxiv`` [TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models](https://arxiv.org/abs/2612.35525), Yufeng Yuan*, **Shuaiting*** Li, Jiahao Wang, Jingye Chen, Qiuyu Wang, Hao Ouyang, Yujun Shen, Haibin Shen, Yao Yao
- ``ICLR 2027`` [WorldMemBench: A comprehensive benchmark for memory of video world models](https://arxiv.org/abs/2610.19063), Nan Zhou, Jianxiong Gao, Qiuyu Wang, Wen Wang, Jiahao Wang, Yufeng Yuan, Shuaiting Li, Hao Ouyang, Yujun Shen, Weiming Lu, Jun Xiao, Yueting Zhuang, Yongliang Shen
- ``TCAS-II`` [Ews: An energy-efficient cnn accelerator with enhanced weight stationary dataflow](https://ieeexplore.ieee.org/abstract/document/10415881), Chengxuan Wang, Zongsheng Wang, **Shuaiting Li**, Yuanming Zhang, Haibin Shen, Kejie Huang.
- ``GRSL`` [Cross-modal adaptation for object detection in thermal infrared remote sensing imagery](https://ieeexplore.ieee.org/abstract/document/10835167), Zeyu Wang, **Shuaiting Li**, Kejie Huang.
- ``ESSRC`` [A 28nm 105.4 TOPS/W Via-Programmed Digital Compute-in-ROM Accelerator With In-Cell Multiplication and Trimmed Adder Tree](https://ieeexplore.ieee.org/abstract/document/11781878), Minghan Jiang, Xinran Li, Jianan Pan, **Shuaiting Li**, Haibin Shen, Kejie Huang.
- ``ISCAS`` [A 1FeFET-1T-1C based Compute-in-Memory Macro with Capacitor Reused Pipeline SAR ADC](https://ieeexplore.ieee.org/abstract/document/11043876/), Minghan Jiang, Rui Xiao, Xinran Li, **Shuaiting Li**, Xiaolei Zhu, Yishu Zhang, Haibin Shen, Kejie Huang.
- ``TCASAI`` [RARPIM: A Robust and Adaptive 1FeFET-1T-1C based Compute-in-Memory Macro with Capacitor Reused Pipeline SAR ADC](https://ieeexplore.ieee.org/abstract/document/11402902/), Minghan Jiang, Rui Xiao, Xinran Li, **Shuaiting Li**, Xiaolei Zhu, Yishu Zhang, Haibin Shen, Kejie Huang.

# 📖 Educations
- *2023.09 - now*, PhD student, College of information science & electronic engineering, Zhejiang University
- *2019.09 - 2023.06*, Undergrad student, College of information science & electronic engineering, Zhejiang University

# 💻 Internships
- *2024.03 - 2025.9, Research intern at VIVO Mobile Communication, China.
- *2025.10 - now, Research intern at Robbyant.
