---
permalink: /
title: "About" 
# excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
a {text-decoration: none;}
</style>

<!-- ## Hey there <img src="https://media.giphy.com/media/hvRJCLFzcasrR4ia7z/giphy.gif" width="25px"> -->

Hey, I am Ziming! I am a fourth-year PhD student at UC Berkeley, working with Prof. <a style="text-decoration:none" href="https://people.eecs.berkeley.edu/~istoica/" target="_blank">Ion Stoica</a> and Prof. <a style="text-decoration:none" href="https://www2.eecs.berkeley.edu/Faculty/Homepages/shenker.html" target="_blank">Scott Shenker</a>. I also work with Prof. <a style="text-decoration:none" href="https://yangzhou1997.github.io/" target="_blank">Yang Zhou</a> and Prof. <a style="text-decoration:none" href="https://rishabh246.github.io/" target="_blank">Rishabh Iyer</a>. I am affiliated with <a style="text-decoration:none" href="https://sky.cs.berkeley.edu" target="_blank">Sky Computing</a> and <a style="text-decoration:none" href="http://netsys.cs.berkeley.edu" target="_blank">NetSys</a> Lab. I completed my undergrad from Yale University, with double major in Computer Science and Philosophy.

I worked as a student researcher in Bytedance (seed) on multimodal pretrain infra (long context & memory efficiency). Earlier, I worked with <a style="text-decoration:none" href="https://scholar.google.com/citations?user=yYtLjp8AAAAJ&hl=en" target="_blank">Atul Adya</a> in Databricks on distributed systems and caching. During undergrad, I was advised by Prof. <a style="text-decoration:none" href="https://www.anuragkhandelwal.com/" target="_blank">Anurag Khandelwal</a>, Prof. <a style="text-decoration:none" href="http://www.cs.yale.edu/homes/radev/" target="_blank"> Dragomir Radev</a> at Yale, and Prof. <a style="text-decoration:none" href="http://www.cs.cmu.edu/~rvinayak/" target="_blank">Rashmi Vinayak</a> at CMU.

My research has been supported by the <a style="text-decoration:none" href="https://research.google/programs-and-events/phd-fellowship/recipients/" target="_blank">Google PhD Fellowship</a>. My research has also received paper awards at <span style="color:green; font-style:italic">MLSys</span>, <span style="color:green; font-style:italic">EuroSys</span>, and <span style="color:green; font-style:italic">NSDI</span>.

## Research

My research focuses on designing **networked systems for distributed training and inference**. My work spans GPU communication and computation, large model training and serving across heterogeneous resources, regions, and clouds, and efficient data processing, retrieval, and caching.
* <a style="text-decoration:none" href="https://arxiv.org/abs/2612.35240" target="_blank">StarInfer</a>, rack-scale inference for large scale-up domains (e.g. NVL72).
* <a style="text-decoration:none" href="https://arxiv.org/pdf/2609.13585" target="_blank">mKernel</a>, fast multi-node, multi-GPU fused comp/comm kernels.
* <a style="text-decoration:none" href="https://arxiv.org/pdf/2512.19849" target="_blank">UCCL-EP</a> (<span style="color:green; font-style:italic">OSDI 2026</span>), a portable and performant expert-parallel communication library. 
* <a style="text-decoration:none" href="https://arxiv.org/pdf/2504.17307" target="_blank">UCCL-Tran</a> (<span style="color:green; font-style:italic">OSDI 2026</span>), an extensible software transport layer for GPU networking.
* <a style="text-decoration:none" href="https://www.usenix.org/system/files/osdi26-mao-ziming-writeguards.pdf" target="_blank">WriteGuards</a> (<span style="color:green; font-style:italic">OSDI 2026</span>), a consistent distributed caching architecture for high-volume search and AI serving.
* <a style="text-decoration:none" href="https://arxiv.org/pdf/2411.01438" target="_blank">SkyServe</a> (<span style="color:green; font-style:italic">EuroSys 2025</span>), serving AI models across regions and clouds over Spot and On-Demand GPUs.
* <a style="text-decoration:none" href="https://arxiv.org/abs/2505.24095" target="_blank">SkyWalker</a> (<span style="color:green; font-style:italic">EuroSys 2026</span>), a locality-aware cross-region load balancer for LLM inference.
* <a style="text-decoration:none" href="https://www.arxiv.org/abs/2506.08276" target="_blank">LEANN</a> (<span style="color:green; font-style:italic">MLSys 2026</span>), a low-storage vector index for semantic search on personal devices.
* <a style="text-decoration:none" href="https://arxiv.org/abs/2501.12407" target="_blank">Ray Data</a> (<span style="color:green; font-style:italic">NSDI 2027</span>), a framework for efficient execution of ML training and inference pipelines over heterogeneous resources. 
* <a style="text-decoration:none" href="https://arxiv.org/pdf/2601.06520" target="_blank">SkyNomad</a> (<span style="color:green; font-style:italic">NSDI 2027</span>), a multi-region scheduling system for AI batch jobs. 
* <a style="text-decoration:none" href="https://www.usenix.org/system/files/nsdi24-wu-zhanghao.pdf" target="_blank">Can't Be Late</a> (<span style="color:green; font-style:italic">NSDI 2024</span>), optimizing spot GPU scheduling for batch / training workloads.

Some earlier projects:
* <a style="text-decoration:none" href="https://dl.acm.org/doi/pdf/10.1145/3731569.3764805" target="_blank">Spirit</a> (<span style="color:green; font-style:italic">SOSP 2025</span>), ensuring fair allocation of cache and bandwidth resources.
* <a style="text-decoration:none" href="https://dl.acm.org/doi/10.1145/3627703.3650072" target="_blank">Trinity</a> (<span style="color:green; font-style:italic">EuroSys 2024</span>), a distributed data store that achieves both fast multi-attribute queries and storage efficiency.
* <a style="text-decoration:none" href="https://aclanthology.org/2022.acl-long.118/" target="_blank">DYLE</a> (<span style="color:green; font-style:italic">ACL 2022</span>), jointly learning extraction and generation for long-input summarization.
* <a style="text-decoration:none" href="https://aclanthology.org/2022.acl-long.112/" target="_blank">Summ<sup>N</sup></a> (<span style="color:green; font-style:italic">ACL 2022</span>), a multi-stage summarization framework for long dialogues and documents.
* <a style="text-decoration:none" href="https://aclanthology.org/2022.tacl-1.3/" target="_blank">FeTaQA</a> (<span style="color:green; font-style:italic">TACL 2022</span>), a dataset for free-form question answering over tables.

<!-- I am broadly interested in <span style="color:green; font-style:italic">Computer Systems</span>.  -->

<!--## Research

I am broadly interested in computer systems and networks. -->
  
<!-- ## News

\[2022.12\] Awarded 2023 <a style="text-decoration:none" href="https://cra.org/2023-outstanding-undergraduate-researcher-award-recipients/" target="_blank"> Outstanding Undergraduate Researcher Award</a> Runner-Up!\
\[2022.12\] *GL-Cache* accepted at FAST 2023!\
\[2022.4\] One paper accepted at NAACL 2022!\
\[2022.2\] _DYLE_ and _Summ<sup>N</sup>_ accepted at ACL 2022!\
\[2021.5\] _FetaQA_ accepted at TACL 2022!\
\[2019.9\] Started undergraduate study at Yale!\
\[2019.5\] Graduated from Hwa Chong Institution, Singapore!\
\[2019.4\] Two papers accepted at Separation and Purification Technology -->

## Education

* **Ph.D. in Computer Science**, UC Berkeley, 2023 - Present
* **B.S. in Computer Science and Philosophy**, Yale University, 2019 - 2023

## Awards

* <a style="text-decoration:none" href="https://research.google/programs-and-events/phd-fellowship/recipients/" target="_blank">Google PhD Fellowship</a>, 2026
* <a style="text-decoration:none" href="https://arxiv.org/abs/2506.08276" target="_blank">Best Paper Award</a>, MLSys 2026
* <a style="text-decoration:none" href="https://dl.acm.org/doi/10.1145/3627703.3650072" target="_blank">Best Student Paper Award</a>, EuroSys 2024
* <a style="text-decoration:none" href="https://www.usenix.org/conference/nsdi24/presentation/wu-zhanghao" target="_blank">Outstanding Paper Award</a>, NSDI 2024
* <a style="text-decoration:none" href="https://grad.berkeley.edu/financial/options-for-financial-support/fellowships/" target="_blank">Berkeley College of Engineering Fellowship</a>, 2023
* <a style="text-decoration:none" href="https://cra.org/2023-outstanding-undergraduate-researcher-award-recipients/" target="_blank">Outstanding Undergraduate Researcher Award</a>, Runner-Up, 2023
* <a style="text-decoration:none" href="https://seas.yale.edu/news-events/news/congratulations-seas-class-2023" target="_blank">Computer Science Prize</a>, 2023
* <a style="text-decoration:none" href="https://science.yalecollege.yale.edu/yale-undergraduate-research/fellowship-grants/yale-college-deans-research-fellowship" target="_blank">Rosenfeld Science Scholars Fellowship</a>, 2021

## Publications

{% include publication-list.html %}

## Services
* **Reviewer**: MLSys ’26, ICML ’26, ACL/ARR ’26, NeurIPS ’26, AAAI ’27
* **Artifact Evaluation Committee**: EuroSys ’25, FAST ’25
* **Organizer**: Sky Systems Seminar, UC Berkeley

## Miscellaneous
* I grew up in Ningbo, China and studied in Singapore at Hwa Chong Institution.
<!-- * For philosophy, I am mostly interested in logics and philosophy of language. -->
* I play badminton every week! 🏸
* I will be down for any <a style="text-decoration:none" href="https://maoziming.github.io/astrophotography/"> stargazing</a> trips 🔭 :）