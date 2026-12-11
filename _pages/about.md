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

I am Jiaming Xu (许珈铭), a third year Ph.D student supervised by [Prof. Guohao Dai (戴国浩)](https://dai.sjtu.edu.cn/pepledetail.html?id=218) in School of Computer Science, Shanghai Jiao Tong University ([上海交通大学计算机学院](https://www.cs.sjtu.edu.cn/)) and Shanghai Innovation Institute ([上海创智学院](https://www.sii.edu.cn/)). Previously, I obtained my Bachelor's degree in 2023 from School of Computer Science and Technology, Xidian University ([西安电子科技大学计算机科学与技术学院](https://cs.xidian.edu.cn/)) supervised by [Prof. Nannan Wang (王楠楠)](https://web.xidian.edu.cn/nnwang/).

My research focuses on efficient machine learning systems (MLSys), primarily the effcient AI (e.g., LLM, sparse computing, embodied AI, multimodal model) inference through algorithm (e.g., quantization, pruning, speculative decoding) and system (kernel design, memory management, dataflow design, heterogeneous computing) co-deisgn. I have published 10+ papers <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a> at the top international conferences and journals such as IEEE TCAD, ASPLOS, ISCA, AAAI, MLSys, DAC.




# 🔥 News
- *2026.11*: &nbsp;🎉🎉 We release [LEGOSpec](https://arxiv.org/pdf/2611.33004), a composable framework for speculative draft design and training. Based on this framework, we find the workload-aware draft model architecture, DFlux. The [model weights](https://huggingface.co/collections/SJTU-DAI-Sys/legospec) and [framwork](https://github.com/SJTU-DAI-Sys/LEGOSpec) have been opensourced. 
- *2026.10*: &nbsp;🎤🎤 A invited talk (投机策略助力大模型高效推理) was given in Shenzhen, China. Thanks for the invitation of CCF-HPC 2026. This is my third talk in CCF-HPC.
- *2026.10*: &nbsp;🎉🎉 We release [DLite](https://arxiv.org/pdf/2610.23787), a new draft model architecture in speculative decoding tailored for Agentic AI. We opensource the [models weight](https://huggingface.co/collections/SJTU-DAI-Sys/dlite), [inference code](https://github.com/SJTU-DAI-Sys/DLite) and training framework [LiteSpec](https://github.com/SJTU-DAI-Sys/LiteSpec).
- *2026.09*: &nbsp;🎉🎉 MTPMoE was accepted by ASP-DAC 2027! Congrats to 永康. Look forward to meetingy you next January in Tokyo, Japan.
- *2026.05*: &nbsp;🎉🎉 Be recognized as a Gold Reviewer in ICML 2026.
- *2025.11*: &nbsp;🎉🎉 [SpecPrune-VLA](https://arxiv.org/abs/2509.05614) and [DistFlow](https://arxiv.org/abs/2507.13833) was accepted by ICML 2026! Congrats to 翰楨 and 治鑫. Look forward to meeting you in July in Seoul, South Korea!
- *2025.11*: &nbsp;🎉🎉 [SpeContext](https://arxiv.org/abs/2512.00722) was accepted by ASPLOS 2026! <span style="color: red;">The accepted rate is only 10%!</span> Look forward to meeting you next March in Pittsburgh, USA!
- *2025.11*: &nbsp;🎉🎉 [SpecDiff](https://www.arxiv.org/abs/2509.13848) and [MoSs](https://ojs.aaai.org/index.php/AAAI/article/view/37611) was accepted by AAAI! <span style="color: red;">SpecDiff is accepted as Oral presentation!</span> Look forward to meeting you next January in Singapore!
- *2025.10*: &nbsp;🎉🎉 [MARCA-v2](https://ieeexplore.ieee.org/document/11214419) was accepted by IEEE TCAD!
- *2025.10*: &nbsp;🎉🎉 Congratulation! I was awarded the National Scholarship (Ph.D Students). This is my fourth National Scholarship.
- *2025.09*: &nbsp;🎉🎉 We release [SpecDiff](https://www.arxiv.org/abs/2509.13848) and [SpecPrune-VLA](https://arxiv.org/abs/2509.05614) for diffusion and VLA model acceleration.
<!-- - *2025.09*: &nbsp;🎉🎉 Two papers were accepted by ASP-DAC 2026. Look forward to meeting you next January in Hong Kong! -->
<!-- - *2025.08*: &nbsp;🎤🎤 A invited talk (大模型推理软硬件协同优化) was given in Ordos, China. Thanks for the invitation of CCF-HPC 2025.  -->
<!-- - *2025.06*: &nbsp;🎤🎤 Oral presentation in ISCA 2025 in Tokyo, Japan. -->
<!-- - *2025.03*: &nbsp;🎉🎉 A paper was accpeted by ISCA 2025. Look forward to meeting you in June in Tokyo! -->


# 👥 Collaboration
 <span style="color: red;"> **I have always believed that good ideas are born through discussion and exchange.** So I warmly welcome everyone to reach out for collaboration and discussion. If you are excited to tackle efficiency problems in AI from an algorithm, modeling, system/hardware perspectives, we can conduct interesting researches together. </span> You can contact me via email (<span style="color: red;">jiamingxu@sjtu.edu.cn</span>) with your bio. You also contact me through searching 'MathsCode' in social medias(e.g., RedNote（小红书）, Zhihu（知乎）). We welcome friends from all over the world and both support online and offline cooperation. I am very happy to collaborate with these friends.

<!-- **Now**
- Jiaming Xu (许珈铭): Ph.D student in Shanghai Jiao Tong University and Shanghai Innovation Institude
- Yaoxiu Lian (廉瑶秀): Ph.D student in Shanghai Jiao Tong University
- Yongkang Zhou (周永康): Ph.D student in Shanghai Jiao Tong University and Shanghai Innovation Institude
- Tianlang Zhao (赵天朗): Ph.D student in Shanghai Jiao Tong University
- Longsheng Zhou (周龙升): Ph.D student in University of Science and Technology of China and Shanghai Innovation Institude
- Jiayi Pan (潘佳一): master student in Shanghai Jiao Tong University
- Hanzhen Wang (王翰楨): undergraduate in Shanghai Jiao Tong University
- Yifan Jiao (焦一帆): undergraduate in Shanghai Jiao Tong University
- Mingyi Xu (徐铭怿): undergraduate in Shanghai Jiao Tong University
- Chengze Yuan (袁诚泽): undergraduate in Shanghai Jiao Tong University
- Qiming Chen (程淇铭): undergraduate in East China Normal University
- Jiewen Xiao (肖杰文): undergraduate in Shanghai Jiao Tong University
- Ziying Wu (吴梓莹): undergraduate in Shanghai Jiao Tong University
- Shuhuan Li (李姝浣): undergraduate in Shanghai Jiao Tong University -->


<!-- **Previous**
- Siming Chen (陈思铭, 2024.10~2025.6): Ph.D in Shanghai Jiao Tong University -->

**Collaboration**
- [Ke Hong (洪可)](https://nicsefc.ee.tsinghua.edu.cn/people/KeHong): Ph.D student supervised by [Prof. Yu Wang (汪玉)](https://nicsefc.ee.tsinghua.edu.cn/people/YuWang) in Tsinghua University
<!-- - [Zhixin Wang (王治鑫)](https://scholar.google.com/citations?user=uoyGVBAAAAAJ&hl=zh-CN): second year Ph.D student supervised by [Prof. Siyuan Feng (冯思远)](https://syfeng.net/) in Zhejiang University and Shanghai Innovation Institude -->
<!-- - [Yushun Xiang (项裕顺)](https://yushunxiang.github.io/): second year master student supervised by [Prof. Yonglu Li (李永露)](https://scholar.google.com.hk/citations?user=UExAaVgAAAAJ&hl=en) in Shanghai Jiao Tong University -->


# 📝 Publications 

## Survey
{:.publication-category .publication-survey}

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv</div><img src='images/hardware_survey.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Large Language Model Inference Acceleration: A Comprehensive Hardware Perspective](https://arxiv.org/abs/2410.04466)

Jinhao Li, **Jiaming Xu**, Shan Huang, Yonghua Chen, Wen Li, Jun Liu, Yaoxiu Lian, Jiayi Pan, Li Ding, Hao Zhou, Yu Wang, Guohao Dai

[**Paper**](https://arxiv.org/abs/2410.04466) <strong>|</strong> [**Code**](https://github.com/Kimho666/LLM_Hardware_Survey) <strong>|</strong> [**推广**](https://mp.weixin.qq.com/s/_rvKIZB1IzsX7Z6oe1a2rw) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:UeHWp8X0CEIC'></span></strong> 
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv</div><img src='images/tsinghua_survey.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Survey on Efficient Inference for Large Language Models](https://arxiv.org/abs/2404.14294)

Zixuan Zhou, Xuefei Ning, Ke Hong, Tianyu Fu, **Jiaming Xu**, Shiyao Li, Yuming Lou, Luning Wang, Zhihang Yuan, Xiuhong Li, Shengen Yan, Guohao Dai, Xiao-Ping Zhang, Yuhan Dong, Yu Wang

[**Paper**](https://arxiv.org/abs/2404.14294) <strong>|</strong> [**机器之心**](https://mp.weixin.qq.com/s/7LKfamTnCyFih6_grf9m3A) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:2osOgNQ5qMEC'></span></strong> 
</div>
</div>


## Inference and Training System (GPU Kernel, Scheduling, RL Training and etc.)
{:.publication-category}

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TCAD 2025</div><img src='images/TCAD25.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Enabling Efficient Sparse Multiplications on GPUs with Heuristic Adaptability](https://ieeexplore.ieee.org/document/10802949)

**Jiaming Xu\***, Shan Huang\*, Jinhao Li, Guyue Huang, Yuan Xie, Yu Wang, Guohao Dai

<span style="color: red;">IEEE TCAD 2025 (CCF-A)</span>

[**Paper**](https://ieeexplore.ieee.org/document/10802949) <strong>|</strong> [**Project**](https://dgsparse.github.io/) <strong>|</strong> [**Code**](https://github.com/dgSPARSE) ![](https://img.shields.io/github/stars/dgSPARSE/dgSPARSE-Lib) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:Tyk-4Ss8FVUC'></span></strong> 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MLSys 2024</div><img src='images/MLSys24.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[FlashDecoding++: Faster Large Language Model Inference with Asynchronization, Flat GEMM Optimization, and Heuristics](https://proceedings.mlsys.org/paper_files/paper/2024/file/5321b1dabcd2be188d796c21b733e8c7-Paper-Conference.pdf)

Ke Hong\*, Guohao Dai\*, **Jiaming Xu\***, Qiuli Mao, Xiuhong Li, Jun Liu, Kangdi Chen, Yuhan Dong and Yu Wang

MLSys 2024 (non-CCF)

[**HuggingFace Daily #1 Paper**](https://huggingface.co/papers/2311.01282) <strong>|</strong> [**Paper**](https://proceedings.mlsys.org/paper_files/paper/2024/file/5321b1dabcd2be188d796c21b733e8c7-Paper-Conference.pdf) <strong>|</strong> [**Code**](https://github.com/hkeee21/FlashDecodingPlusAE) ![](https://img.shields.io/github/stars/hkeee21/FlashDecodingPlusAE) <strong>|</strong> [**机器之心**](https://mp.weixin.qq.com/s/e9OHATqk88Q9zM3Y5czFQA)  <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:qjMakFHDy7sC'></span></strong> 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ASP-DAC 2026</div><img src='images/MTPMoE.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

MTPMoE: Exploiting Activation Skewness in Single-GPU MoE Multi-Token Prediction via Parallel Dense-Sparse Computing

Yongkang Zhou\*, Jiaming Xu\*, Jiayi Pan, Hanzhen Wang, Tianlang Zhao and Guohao Dai

ASP-DAC 2026 (CCF-C)

</div>
</div>


- `ICML 2026` <span style="color: red;">(CCF-A)</span>, [DistFlow: A Fully Distributed RL Framework for Scalable and Efficient LLM Post-Training](https://arxiv.org/abs/2507.13833), Zhixin Wang, **Jiaming Xu**, Tianyi Zhou, Mingjun Zhang, Liming Liu, JiaruiHu, Dian Yang, TongYu Wang, Ping Zhang, Jinlong Hou, Siyuan Feng, Yuan Cheng, Yuan Qi

- `IEEE TC 2025` <span style="color: red;">(CCF-A)</span>, [FlashDecoding++Next: High Throughput LLM Inference with Latency and Memory Optimization](https://ieeexplore.ieee.org/document/11062854/), Guohao Dai, Ke Hong, Qiuli Mao, Xiuhong Li, **Jiaming Xu**, Haofeng Huang, Hongtu Xia, Xuefei Ning, ShengenYan, Yun Liang, Yu Wang

- `DAC 2025` <span style="color: red;">(CCF-A)</span>, [A Cross-model Fusion-aware Framework for Optimizing (gather-matmul-scatter)s Workload](https://dai.sjtu.edu.cn/my_file/pdf/a5764a0c-bde6-46df-b884-92e89c8e9cbf.pdf), Yaoxiu Lian, Zhihong Gou, Yibo Han, Zhongming Yu, **Jiaming Xu**, Sheng Yuan, Zhilin Pei, Xingcheng Zhang, Ningyi Xu and Guohao Dai

- `ASP-DAC 2026`(CCF-C), [BalanceGS: Algorithm System Co-design for Efficient 3D Gaussian Splatting Training on GPU](https://ieeexplore.ieee.org/document/11420502/), Junyi Wu*, **Jiaming Xu\***, Jinhao Li, Yongkang Zhou, Jiayi Pan, Xingyang Li, Guohao Dai




## Algorithm ans System Codesign (Speculative Decoding, Pruning, Quantization, etc.)
{:.publication-category}


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv</div><img src='images/legospec_logo.svg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[LEGOSpec: A Composable and Efficient Framework for Speculative Draft Design and Training](https://arxiv.org/pdf/2611.33004)

Hanzhen Wang\*, **Jiaming Xu\***, Guohao Dai


[**Paper**](https://arxiv.org/pdf/2611.33004) <strong>|</strong> [**Code**](https://github.com/SJTU-DAI-Sys/LEGOSpec) ![](https://img.shields.io/github/stars/SJTU-DAI-Sys/LEGOSpec) <strong>|</strong> [**Model**](https://huggingface.co/collections/SJTU-DAI-Sys/legospec)  
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arxiv</div><video autoplay muted loop playsinline preload="metadata" aria-label="DLite demo" style="width:100%; height:auto; display:block;"><source src="{{ '/images/dlite-demo.mp4' | relative_url }}" type="video/mp4"></video></div></div>
<div class='paper-box-text' markdown="1">

[DLite: History-free Speculative Decoding for Agentic AI](https://arxiv.org/pdf/2610.23787)

**Jiaming Xu\***, Hanzhen Wang\*, Tianlang Zhao, Jiewen Xiao, Chengze Yuan, Jiayi Pan, Yongkang Zhou, Jiancai Ye, Yu Wang, Guohao Dai


[**Paper**](https://arxiv.org/pdf/2610.23787) <strong>|</strong> [**Inference**](https://github.com/SJTU-DAI-Sys/DLite) ![](https://img.shields.io/github/stars/SJTU-DAI-Sys/DLite) <strong>|</strong> [**Train**](https://github.com/SJTU-DAI-Sys/LiteSpec) ![](https://img.shields.io/github/stars/SJTU-DAI-Sys/LiteSpec) <strong>|</strong> [**Model**](https://huggingface.co/collections/SJTU-DAI-Sys/dlite)  <strong>|</strong> [**小红书**](xiaohongshu.com/discovery/item/6ad5aa93000000002f038703?app_platform=android&ignoreEngage=true&app_version=9.50.0&share_from_user_hidden=true&xsec_source=app_share&type=normal&xsec_token=CBy1VRjCNxWYWLFsjpDU99fGL8CE25oUgrA4FR1G0-xzc%3D&author_share=1&xhsshare=WeixinSession&shareRedId=N0o1OTM5PEs2NzUyOTgwNjc0OTg3Rz5N&apptime=1792638029&share_id=1140317cd2854d3ca58a29804d05a327&share_channel=wechat&track_code=AADxhWq0vQo) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:Wp0gIr-vW9MC'></span></strong> 
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ASPLOS 2026</div><img src='images/ASPLOS26.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SpeContext: Enabling Efficient Long-context Reasoning with Speculative Context Sparsity in LLMs](https://dl.acm.org/doi/epdf/10.1145/3779212.3790224)

**Jiaming Xu**, Jiayi Pan, Hanzhen Wang, Yongkang Zhou, Jiancai Ye, Yu Wang, Guohao Dai

<span style="color: red;">ASPLOS 2026 (CCF-A)</span>

[**Paper**](https://dl.acm.org/doi/epdf/10.1145/3779212.3790224) <strong>|</strong> [**公众号**](https://mp.weixin.qq.com/s/pQczIBwMIwa2Az1002sJxw) <strong>|</strong> [**小红书**](https://www.xiaohongshu.com/explore/6a855707000000002403e9bb?app_platform=ios&app_version=9.43&share_from_user_hidden=true&xsec_source=app_share&type=normal&xsec_token=CBVoUGQJXelMbGOosm_-BvObJHOT-wXX_baKBeSTxz9eI=&author_share=1&xhsshare=WeixinSession&shareRedId=N0w3Q0g8RT42NzUyOTgwNjY0OTc8Ojo6&apptime=1787125742&share_id=2c8b695e49c946fbad19017d5dcc8689&wechatWid=f8a73d2f485c8bf5c66465be633d4ddb&wechatOrigin=menu) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:ULOm3_A8WrAC'></span></strong> 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ISCA 2025</div><img src='images/ISCA25.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SpecEE: Accelerating Large Language Model Inference with Speculative Early Exiting](https://dl.acm.org/doi/full/10.1145/3695053.3730996)

**Jiaming Xu**, Jiayi Pan, Yongkang Zhou, Siming Chen, Jinhao Li, Yaoxiu Lian, Junyi Wu, Guohao Dai

<span style="color: red;">ISCA 2025 (CCF-A)</span>

[**Paper**](https://dl.acm.org/doi/full/10.1145/3695053.3730996) <strong>|</strong> [**Code**](https://github.com/infinigence/SpecEE) ![](https://img.shields.io/github/stars/infinigence/SpecEE) <strong>|</strong>  [**机器之心**](https://mp.weixin.qq.com/s/vecJX1J8sFoRK8ZudFfzaA) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:WF5omc3nYNoC'></span></strong> 
</div>
</div>





<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026</div><img src='images/SpecDiff.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SpecDiff: Accelerating Diffusion Model Inference with Self-Speculation](https://www.arxiv.org/abs/2509.13848)

Jiayi Pan*, **Jiaming Xu\***, Yongkang Zhou, Guohao Dai

<span style="color: red;">AAAI 2026 Oral (CCF-A)</span>

[**Paper**](https://www.arxiv.org/abs/2509.13848) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:qxL8FJ1GzNcC'></span></strong> 
</div>
</div>




<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/SpecVLA.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SpecPrune-VLA: Accelerating VisionLanguage-Action Models via Action-Aware Self-Speculative Pruning](https://arxiv.org/abs/2509.05614)

Hanzhen Wang\*, **Jiaming Xu\***, Jiayi Pan, Yongkang Zhou, Guohao Dai

<span style="color: red;">ICML 2026 (CCF-A)</span>

[**Paper**](https://arxiv.org/abs/2509.05614) <strong>|</strong> [**Code**](https://github.com/alexwhz-sjtu/SpecPrune-VLA) ![](https://img.shields.io/github/stars/alexwhz-sjtu/SpecPrune-VLA) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:0EnyYjriUFMC'></span></strong> 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCAD 2024</div><img src='images/iccad24.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Fast and Efficient 2-bit LLM Inference on GPU: 2/4/16-bit in a Weight Matrix with Asynchronous Dequantization](https://dai.sjtu.edu.cn/my_file/pdf/f1c6a4bb-4556-43e2-8e46-4ab38d8bfed4.pdf)

Jinhao Li\*, **Jiaming Xu\***, Shiyao Li, Shan Huang, Jun Liu, Yaoxiu Lian and Guohao Dai

ICCAD 2024 (CCF-B)

[**Paper**](https://dai.sjtu.edu.cn/my_file/pdf/f1c6a4bb-4556-43e2-8e46-4ab38d8bfed4.pdf) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:eQOLeE2rZwMC'></span></strong> 
</div>
</div>




- `AAAI 2026` <span style="color: red;">(CCF-A)</span>, [MoSs: Mixture of Scales for Efficient High-Resolution Autoregressive Image Generation](https://ojs.aaai.org/index.php/AAAI/article/view/37611), Yaoxiu Lian, Liang Hao, Gou Zhihong, Yijia Zhang, **Jiaming Xu**, Guohao Dai, Ningyi Xu 

- `CIKM 2025` (CCF-B), [SG-Filter: Enhancing Similar Text Retrieval via Hierarchical Summarized-Semantic Index and Adaptive Filtering](https://dl.acm.org/doi/10.1145/3746252.3761023), Jiancai Ye\*, Jun Liu\*, Haoyu Zhang, Maojia Sheng, Tao Yang, **Jiaming Xu**, Jinhao Li, Yu Wang, Guohao Dai

- `DATE 2025` (CCF-B), [DyLGNN: Efficient LM-GNN Fine-tuning with Dynamic Node Partitioning, Low-degree Sparsity, and Asynchronous Sub-batch](https://dai.sjtu.edu.cn/my_file/pdf/08856e49-c2eb-4421-b5cd-ebd4d436fb5c.pdf), Zhen Yu\*, Jinhao Li\*, **Jiaming Xu**, Shan Huang, Jiancai Ye, Ningyi Xu and Guohao Dai

## Alogrithm and Architecture Codesign (ASIC, DSA, EDA, PIM and etc.)
{:.publication-category}


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ASP-DAC 2026</div><img src='images/aspdac26.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SpAct-NDP: Efficient LLM Inference via Sparse Activation on NDP-GPU Heterogeneous Architecture](https://ieeexplore.ieee.org/abstract/document/11420624/)


**Jiaming Xu\***, Tongxin Xie\*, Yongkang Zhou, Jinhao Li, Yaoxiu Lian, Zhenhua Zhu, Yu Wang, Guohao Dai

ASP-DAC 2026 (CCF-C)

[**Paper**](https://ieeexplore.ieee.org/abstract/document/11420624)

</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ASP-DAC 2025</div><img src='images/aspdac25.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Accelerator for LLM-Enhanced GNN with Product Quantization and Unified Indexing](https://dai.sjtu.edu.cn/my_file/pdf/8543405a-e6d3-48de-89b9-f1a89e0a4ae9.pdf)

**Jiaming Xu\***, Jinhao Li\*, Jun Liu, Hao Zhou and Guohao Dai 

ASP-DAC 2025 (CCF-C)

[**Paper**](https://dai.sjtu.edu.cn/my_file/pdf/8543405a-e6d3-48de-89b9-f1a89e0a4ae9.pdf) <strong><span class='show_paper_citations' data='ovQFaicAAAAJ:YsMSGLbcyi4C'></span></strong> 
</div>
</div>



- `IEEE TCAD 2026` <span style="color: red;">(CCF-A)</span>, [MARCA-v2: Mamba Accelerator with Complementary State Space Model Sparsity and Reconfigurable Architecture](https://ieeexplore.ieee.org/document/11214419), Jinhao Li\*, Shan Huang\*, **Jiaming Xu**, Jun Liu, Ningyi Xu, Guohao Dai

- `ICCAD 2024` (CCF-B), [MARCA: Mamba Accelerator with Reconfigurable Architecture](https://dai.sjtu.edu.cn/my_file/pdf/010527f5-f0b2-4859-8c27-9052bd14da49.pdf), Jinhao Li\*, Shan Huang\*, **Jiaming Xu**, Jun Liu, Li Ding, Ningyi Xu and Guohao Dai

- `ICCAD 2023` (CCF-B), [TSTC: Two-level Sparsity Tensor Core Enabling both Algorithm Flexibility and Hardware Efficiency](https://dai.sjtu.edu.cn/my_file/pdf/9b9ce3a9-703e-48a7-88be-9b9330a34dfe.pdf), Jun Liu, Guohao Dai, Hao Xia, Lidong Guo, Xiangsheng Shi, **Jiaming Xu**, Huazhong Yang and Yu Wang

- `ASP-DAC 2025`(CCF-C), [LLSM: LLM-enhanced Logic Synthesis Model with EDA-guided CoT Prompting, Hybrid Embedding and* AIG-tailored Acceleration](https://dai.sjtu.edu.cn/my_file/pdf/739d9f50-3749-47e0-a40f-3c5a63c54b31.pdf), Shan Huang\*, Jinhao Li\*, Zhen Yu, Jiancai Ye, **Jiaming Xu**, Ningyi Xu and Guohao Dai



# 👨‍💻 Internship Experience

<!-- <div class='internship-box'><div class='internship-box-image'><div><img src='images/1.png' alt="Xiaohongshu (小红书)" width="100%"></div></div>
<div class='internship-box-text' markdown="1">

Research Intern @ Dots Infra

Date: September, 2026 - Now, 2026

Supervisor: Dr. Zheng Qu

Research Direction:
- Speculative Decoding Design and Traning in LLM
- Speculative Decoding Inference Framework Optimization in GPU Cluster

</div>
</div> -->



<div class='internship-box'><div class='internship-box-image'><div><img src='images/2.png' alt="Huawei (华为)" width="100%"></div></div>
<div class='internship-box-text' markdown="1">

Research Intern @ Department of Foundation Large Models, 2012 Labs

Date: February, 2026 - August, 2026

Supervisor: [Dr. Zhongzhe Hu](https://scholar.google.com/citations?user=-OugdboAAAAJ&hl=zh-CN)

Research Direction:
- Long Context Optimization in Large-scale LLM Inference
- Design and Optimization on Multi-token Prediction in Large-scale LLM Inference

</div>
</div>


<div class='internship-box'><div class='internship-box-image'><div><img src='images/3.png' alt="Infinigence AI (无问芯穹)" width="100%"></div></div>
<div class='internship-box-text' markdown="1">

Research Intern @ Department of AI Inference

Date: April, 2023 - April, 2024

Supervisor: [Dr. Xiuhong Li](https://scholar.google.com/citations?user=90eREm0AAAAJ&hl=en)

Research Direction:
- GPU Optimization on LLM Operator Kernels: [FlashDecoding++[MLSys 2024]](https://proceedings.mlsys.org/paper_files/paper/2024/file/5321b1dabcd2be188d796c21b733e8c7-Paper-Conference.pdf)
- Algorithm and System Co-design on LLM Edge-side Inference: [SpecEE[ISCA 2025]](https://dl.acm.org/doi/full/10.1145/3695053.3730996), [SpeContext[ASPLOS 2026]](https://arxiv.org/abs/2512.00722)
- Communication Optimization on Large-scale MoE LLM Inference
</div>
</div>





<!-- - [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

# 🎖 Honors and Awards
- *2025.10* <span style="color: red;">National Scholarship</span> (Top 1%), Ministry of Education of The People’s Republic of China.
- *2023.06* Outstanding Graduates, Shaanxi.
- *2023.06* Outstanding Graduates, Xidian University.
- *2023.06* Graduate Star (1/10), Xidian University.
- *2022.12* Thanks for the Modern Scientist Scholarship (感恩近现代科学家奖学金) (1/12), Xidian University.
- *2022.12* Principal’s Scholarship (校长奖学金) (1/5), Xidian University.
- *2022.12* <span style="color: red;">National Scholarship</span> (Top 1%), Ministry of Education of The People’s Republic of China.
- *2022.10* Top 1.3% of World, IEEEXtreme Programming Competition.
- *2022.10* Huawei Intelligent Base Scholarship (华为智能基座奖学金) (1/10), Xidian University.
- *2021.12* <span style="color: red;">National Scholarship</span> (Top 1%), Ministry of Education of The People’s Republic of China.
- *2021.11* Silver Medal, The ICPC International Collegiate Programming Contest of Shaanxi Province.
- *2021.10* Huawei Intelligent Base Scholarship (华为智能基座奖学金) (1/10), Xidian University.
- *2020.12* <span style="color: red;">National Scholarship</span> (Top 1%), Ministry of Education of The People’s Republic of China.
- *2020.11* Bronze Medal, The ICPC International Collegiate Programming Contest of Shaanxi Province.


# 📖 Educations
- *2023.06 - 2028.06 (expected)*, School of Computer Science, Shanghai Jiao Tong University 
- *2019.09 - 2023.06*, School of Computer Science and Technology, Xidian University

# 💬 Presentation
- *2026.10*, **\[Invited Talk\]** Speculation enables efficient LLM inference, CCF-HPC 2026 @Shenzhen, China
- *2026.01*, **\[Oral Presentation\]** SpAct-NDP: Efficient LLM Inference via Sparse Activation on NDP-GPU Heterogeneous Architecture, ASP-DAC 2026 @Hongkong, China
- *2025.08*, **\[Invited Talk\]** Efficient LLM inference via hardware-software codesign, CCF-HPC 2025 @Ordos, China
- *2025.06*, **\[Oral Presentation\]** Accelerating Large Language Model Inference with Speculative Early Exiting, ISCA 2025 @Tokyo, Japan
- *2024.12*, **\[Oral Presentation\]** Efficient LLM Inference on GPUs with Operator Optimization and Compilation, Chinasys 2024 @Tianjin, China
- *2024.11*, **\[Oral Presentation\]** MARCA: Mamba Accelerator with Reconfigurable Architecture, ICCAD 2024 @New York, USA
- *2024.11*, **\[Oral Presentation\]** Fast and Efficient 2-bit LLM Inference on GPU: 2/4/16-bit in a Weight Matrix with Asynchronous Dequantization, ICCAD 2024 @New York, USA
- *2024.11*, **\[Oral Presentation\]** Towards Floating Point-Based Attention-Free LLM: Hybrid PIM with Non-Uniform Data Format and Reduced Multiolications, ICCAD 2024 @New York, USA
- *2024.09*, **\[Invited Talk\]** Efficient GPU computation in Large Language Models, CCF-HPC 2024 @Wuhan, China
- *2024.05*, **\[Oral Presentation\]** FlashDecoding++: Faster Large Language Model Inference with Asynchronization, Flat GEMM Optimization, and Heuristics, MLSys 2024 @California, USA
- *2024.03*, **\[Invited Talk\]** NVIDIA GPU and LLM Exploration, Flat GEMM Optimization, SJTU @Shanghai, China

# 💻 Service
- *2026.12 - Now*, Reviewer, IEEE Transactions on Computer-Aided Design of Integrated Circuits and System (IEEE TCAD, <span style="color: red;">CCF-A, Top Journal</span>)
- *2026.01 - Now*, Reviewer, ICML 2026 <span style="color: red;">(Glod Reviewer)</span>, ICLR 2027 <span style="color: red;"> (CCF-A, Top Conference)</span>
- *2026.01 - Now*, Reviewer, IEEE Transactions on Parallel and Distributed Systems (IEEE TPDS, <span style="color: red;">CCF-A, Top Journal</span>)
- *2026.01 - Now*, Reviewer, IEEE Transactions on Image Processing (IEEE TIP, <span style="color: red;">CCF-A, Top Journal</span>)
- *2025.09 - Now*, Teaching Assistant, Thinking and Methodology in Programming (C++) (UG-CS1501-08) by [Prof. Weiguo Gu](https://me.sjtu.edu.cn/teacher_directory1/guweiguo.html)
- *2025.02 - 2025.06*, Teaching Assistant, Algorithms and Complexity (UG-CS2308-01) by [Prof. Qingshen Ren](https://www.cs.sjtu.edu.cn/PeopleDetail.aspx?id=85)
- *2025.02 - 2025.06*, Teaching Assistant, Algorithm Design and Analysis (PG-CS7310H-033-M01) by [Prof. Guohao Dai](https://dai.sjtu.edu.cn/pepledetail.html?id=218)
- *2024.09 - 2025.01*, Teaching Assistant, Thinking and Methodology in Programming (C++) (UG-CS1501-04) by [Prof. Weiguo Gu](https://me.sjtu.edu.cn/teacher_directory1/guweiguo.html)
- *2024.05 - Now*, IT Administrator of DAI-Lab, Shanghai Jiao Tong University
- *2025.02 - 2025.06*, Teaching Assistant, Algorithm Design and Analysis (PG-CS7310H-033-M01) by [Prof. Guohao Dai](https://dai.sjtu.edu.cn/pepledetail.html?id=218)
- *2022.09 - 2023.06*, Huawei Campus Ambassador, Xidian University
- *2021.09 - 2022.09*, Chairman of Huawei Innovation Club and Huawei Intelligent Base Club
