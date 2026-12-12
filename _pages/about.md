---
permalink: /
title: ""
excerpt: ""
author_profile: True
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign citationVersion = site.time | date: "%s" %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json?v=" | append: citationVersion %}

<span class='anchor' id='about-me'></span>

Hi! Welcome to my homepage. I’m Binglin Wu (吴秉霖), a Master's student at Dalian University of Technology. My research focuses on auto-bidding algorithms for online advertising and the application of LLM, and I am supervised by Prof. Xianneng Li. I previously worked as a research intern in the advertising department of Alibaba International Digital Commerce Group, focusing primarily on generative auto-bidding algorithms. I have published 3 papers <a href='https://scholar.google.com/citations?user=uOkhiSwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations&cacheSeconds=300"></a> at the top international AI conferences such as WWW and CIKM. I have won awards in several competitions, including the WWW competition and CCL-Eval, etc. I serve as a reviewer for WWW 2027 and as a program committee member for AAAI 2026 and AAAI 2027.

# 🔥 News
- *2026.08*: &nbsp;📑 Our paper [PRO-Bid: Pareto-Prioritized Regret Optimization for Constraint-Aware Generative Auto-Bidding](https://dl.acm.org/doi/abs/10.1145/3799682.3841113) was accepted by CIKM 2026 Full Research Track (Oral), with the first author Binglin Wu. This work was completed during his internship at Alibaba.
- *2025.09*：&nbsp;💼 I started as a research intern at Alibaba, focusing on generative auto-bidding algorithms.
- *2025.07*: &nbsp;📑 Our paper [Prompt-Driven Large Language Model Merge for Fine-Grained Chinese Hate Speech Detection](https://aclanthology.org/2025.ccl-2.48/) was accepted by CCL 25 Competition Track, with the co-first author Binglin Wu and Jiaxiu Zou.
- *2025.05*: &nbsp;🏅 Our BMI@DLUT win the third prize at CCL-Eval Task 10: Fine-grained Chinese Hate Recognition Evaluation, with Jiaxiu Zou, and supervised by Prof. Xianneng Li [[Link]](https://tianchi.aliyun.com/competition/entrance/532298)
- *2025.03*: &nbsp;📑 Our paper [CuSMer: Multimodal Intent Recognition in Customer Service via Data Augment and LLM Merge](https://dl.acm.org/doi/abs/10.1145/3701716.3718373) was accepted by WWW 25 Competition Track, with the co-first author Zhipeng Li, Binglin Wu and Yingyi Zhang.
- *2025.01*: &nbsp;🏅 Our scale@DLUT win the bronze medal at WWW competition: Multimodal Dialogue System Intent Recognition Challenge, with Zhipeng Li and Yingyi Zhang, and supervised by Prof. Xianneng Li [[Link]](https://tianchi.aliyun.com/competition/entrance/532277)

# 📝 Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CIKM 2026</div><img src='images/pro-bid.png' alt="Auto-bidding" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title">[PRO-Bid: Pareto-Prioritized Regret Optimization for Constraint-Aware Generative Auto-Bidding](https://dl.acm.org/doi/abs/10.1145/3799682.3841113)</span>

**Binglin Wu**, Yingyi Zhang, Xianneng Li, Ruyue Deng, Chuan Yue, Weiru Zhang, and Xiaoyi Zeng

*The 35th ACM International Conference on Information and Knowledge Management **(CIKM'26)**, CCF-B, **Oral***
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">WWW 2025</div><img src='images/www.png' alt="CuSMer" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title">[CuSMer: Multimodal Intent Recognition in Customer Service via Data Augment and LLM Merge](https://dl.acm.org/doi/abs/10.1145/3701716.3718373)</span>

Zhipeng Li<sup>✦</sup>, **Binglin Wu**<sup>✦</sup>, Yingyi Zhang<sup>✦</sup>, Xianneng Li, Kai Li, and Weizhi Chen

*The ACM Web Conference 2025 **(WWW'25)**, CCF-A*
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CCL 2025</div><img src='images/ccl.png' alt="CCL Hate Speech" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title">[Prompt-Driven Large Language Model Merge for Fine-Grained Chinese Hate Speech Detection](https://aclanthology.org/2025.ccl-2.48/)</span>

**Binglin Wu**<sup>✦</sup>, Jiaxiu Zou<sup>✦</sup>, and Xianneng Li

*The 24th China National Conference on Computational Linguistics **(CCL'25)***
</div>
</div>

# 📝 Works on Arxiv

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv</div><img src='images/swag-bid.png' alt="Auto-bidding" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title">[Beyond Single-Episode Optimization: Sliding-Window Aware Generative Auto-Bidding for Long-Term Advertising Effectiveness](https://arxiv.org/abs/2607.25233)</span>

**Binglin Wu**, Chuan Yue, Yingyi Zhang, Xianneng Li, Ruyue Deng, Weiru Zhang, and Xiaoyi Zeng

*Preprint (Arxiv), 2026.*
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv</div><img src='images/justice.png' alt="JUSTICE" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title">[JUSTICE: Judicial Unified Synthesis Through Intermediate Conclusion Emulation for Automated Judgment Document Generation](https://arxiv.org/abs/2602.08305)</span>

**Binglin Wu**, Yingyi Zhang, and Xianneng Li

*Preprint (Arxiv), 2025.*
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv</div><img src='images/kahre.png' alt="Hypergraph NER" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title">[Knowledge Augmented Entity and Relation Extraction for Legal Documents with Hypergraph Neural Network](https://arxiv.org/abs/2602.08289)</span>

**Binglin Wu** and Xianneng Li

*Preprint (Arxiv), 2025.*
</div>
</div>


# 🎖 Honors and Awards
- *2025.05* Third prize at CCL-Eval Task 10: Fine-grained Chinese Hate Recognition Evaluation
- *2025.01* Bronze medal at WWW competition: Multimodal Dialogue System Intent Recognition Challenge
- *2023.08* Third Prize in the National Procuratorial Organs Big Data Legal Supervision Model Competition
- *2022.09* Dalian University of Technology's Outstanding Students


# 📖 Educations
- *2024.09 - 2027.06 (now)*, <a href="https://www.dlut.edu.cn/"><img class="svg" src="/images/DUT-logo.svg" width="20pt"></a> Master of Management Science and Engineering, Dalian University of Technology, Dalian. 
- *2020.09 - 2024.06*, <a href="https://www.dlut.edu.cn/"><img class="svg" src="/images/DUT-logo.svg" width="20pt"></a> Bachelor of Information Management and Information Systems, Dalian University of Technology, Dalian. 
- *2017.09 - 2020.07*, Zhuanghe Senior High School, Dalian. 


# 💻 Internships
- *2025.09 - 2026.09*, [Alibaba International Digital Commerce Group](https://alibaba.com/) <a><img class="svg" src="/images/Alibaba.svg" width="20pt"></a>, Hangzhou.
- *2022.10 - 2023.08*, [Dalian Municipal People's Procuratorate](http://www.dalian.jcy.gov.cn/), Dalian.

# 🤝 Service
- *2027*, Reviewer, WWW 2027.
- *2027*, Program Committee, AAAI 2027.
- *2026*, Program Committee, AAAI 2026.
