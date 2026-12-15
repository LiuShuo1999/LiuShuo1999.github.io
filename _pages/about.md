---
permalink: /
title: "Shuo Liu (刘硕)"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<p align="justify">
I am a Ph.D. candidate at the <b>School of Computer Science and Technology, Shandong University (SDU)</b>, Class of 2022. I am a member of the <a href="https://bc.sdu.edu.cn/">Blockchain and Distributed Security Lab</a>, where I am privileged to be advised by <a href="http://minghuixu.com/">Prof. Minghui Xu</a> and <a href="https://scholar.google.com/citations?user=O1yGhH0AAAAJ&hl=en&oi=ao">Prof. Xiuzhen Cheng</a>. Upon graduation, I will join <a href="https://peng-zhe.github.io/">Prof. Zhe Peng</a>'s research group at <b>The Hong Kong Polytechnic University (PolyU)</b> as a Postdoctoral Fellow.
</p>

<div style="margin-bottom: 20px;">
  <i class="fa fa-fw fa-map-marker"></i> Qingdao, China &nbsp;&nbsp;
  <i class="fa fa-fw fa-envelope"></i> <a href="mailto:202220766@mail.sdu.edu.cn">202220766 [AT] mail.sdu.edu.cn</a> &nbsp;&nbsp;
  <i class="fab fa-fw fa-github"></i> <a href="https://github.com/BDS-SDU">BDS-SDU</a>
</div>

<div style="background-color: #f9f9f9; padding: 15px; border-radius: 10px; border-left: 5px solid #0056b3;">
  <h4 style="margin-top:0;"><i class="fa fa-search"></i> Research Interests</h4>
  <ul style="margin-bottom:0;">
    <li><b>Distributed Systems:</b> Byzantine Fault-Tolerant (BFT) Consensus.</li>
    <li><b>Wireless Networking:</b> Secure Coordination of Unmanned Swarms & Satellite Networks.</li>
    <li><b>Robotics Systems:</b> Reliable, secure, and hardware-aware runtime support for ROS 2, physical AI, and networked robot swarms.</li>
  </ul>
</div>

---

# <i class="fa fa-microchip"></i> Current Direction

<p align="justify">
My long-term research goal is to develop trustworthy and high-performance systems infrastructure for embodied and networked robots. I focus on secure and dependable data planes for embodied AI systems, where learned policies, sensor streams, actuator commands, and coordination states are transferred efficiently and safely within a robot and across collaborating robots.
</p>

<p align="justify">
My current research addresses this problem through three interconnected layers. At the intra-robot layer, I investigate secure and high-performance data planes based on shared memory, with an emphasis on zero-copy communication and precise ownership tracking to ensure correct resource lifecycle management and isolation. At the inter-robot layer, I study communication planes built on middleware and networking substrates such as DDS and Zenoh, aiming to preserve performance and security semantics across robots. At the coordination layer, I explore dependable decision planes for multi-robot systems by developing Byzantine fault-tolerant consensus protocols that ensure distributed state consistency and enable the verification of safety-critical collective decisions.
</p>

<p align="justify">
ROS 2 currently serves as my primary experimental platform because it provides a realistic and widely adopted software stack for embodied AI systems. However, my research is not confined to ROS 2. My broader objective is to develop abstractions and mechanisms that generalize to DDS, iceoryx, zenoh, and other data-intensive publish/subscribe systems, while using ROS 2 as an integrated environment for implementation, experimentation, and evaluation.
</p>

## Shared-Memory Message Passing in Robotics Middleware and Runtimes

My research focuses on shared-memory message passing in robotics middleware and runtimes, including ROS 2, Dora-rs, HORUS, and Copper. I am particularly interested in four fundamental questions:

1. **Performance Diversity:** Why do different robotics middleware systems excel in different benchmarks? How do workloads and architectural choices shape their performance?
2. **Application Requirements:** What are the performance requirements of different robotics applications, and to what extent do existing systems satisfy them?
3. **Performance Limits:** What are the theoretical and practical performance limits of shared-memory message passing under different workloads and system constraints?
4. **Shared-Memory Models:** How do shared-memory models in robotics systems differ from those in traditional computer systems, and what techniques can be transferred between them?

My goal is to understand the performance characteristics, fundamental limits, and design trade-offs of shared-memory communication, and to identify opportunities for systematic optimization.

---

# <i class="fa fa-bullhorn"></i> News

<div style="max-height: 280px; overflow-y: auto; padding: 10px; border: 1px solid #eee; border-radius: 8px;">

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #2f6f8f; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2026.11</span>
    <div style="flex: 1;">🎉 Paper <i>"Achieving Practical BFT Consensus in Communication-Constrained Wireless Networks"</i> published in <b>IEEE ToN 2026</b>.</div>
  </div>

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #3d7a6e; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2026.11</span>
    <div style="flex: 1;">🎉 Paper <i>"Toward Practical Asynchronous BFT Consensus in Communication-Constrained Wireless Networks"</i> published in <b>IEEE JSAC 2026</b>.</div>
  </div>

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #355c8a; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2026.04</span>
    <div style="flex: 1;">🎉 Paper <i>"OrbitBFT: Enabling Scalable and Robust BFT Consensus in LEO Constellations"</i> accepted by <b>ICDCS 2026</b>.</div>
  </div>

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #c65b4b; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2025.11</span>
    <div style="flex: 1;">🏆 Honored to receive the <b>President Scholarship of Shandong University</b> (The highest honor for SDU students)!</div>
  </div>

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #4b88c7; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2025.06</span>
    <div style="flex: 1;">🏛️ Selected as a <b>Shadow PC Member for EuroSys 2026</b>.</div>
  </div>

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #3e9b74; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2025.05</span>
    <div style="flex: 1;">🚀 Our <b>Satellite Consensus</b> system was successfully launched into space aboard the <b>Tiansuan Constellation</b> (BUPT-2/3).</div>
  </div>

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #486a94; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2025.03</span>
    <div style="flex: 1;">🎉 Paper <i>"Asynchronous BFT Consensus Made Wireless"</i> accepted by <b>ICDCS 2025</b>.</div>
  </div>

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #5b5fa8; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2024.12</span>
    <div style="flex: 1;">🎉 Paper <i>"Partially Synchronous BFT Consensus Made Practical in Wireless Networks"</i> accepted by <b>INFOCOM 2025</b>.</div>
  </div>

  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #9a6a3a; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2024.10</span>
    <div style="flex: 1;">📘 The book <strong>"Wireless Consensus: Theory and Applications"</strong> (contributed as a core member) is now available on <strong>Springer</strong></div>
  </div>
  
  <div style="display: flex; margin-bottom: 15px; align-items: flex-start;">
    <span style="background: #6d5aa8; color: white; padding: 2px 8px; border-radius: 4px; font-size: 0.8em; margin-right: 15px;">2024.12</span>
    <div style="flex: 1;">🎉 Paper <i>"CloudChain: A Cloud Blockchain Using Shared Memory Consensus and RDMA"</i> accepted by <b>IEEE TC 2025</b>.</div>
  </div>

</div>

---

# <i class="fa fa-graduation-cap"></i> Selected Publications

<div style="margin-bottom: 25px;">
  <h3 style="border-bottom: none;">Conference Papers</h3>

<div style="padding: 15px; border: 1px solid #efefef; border-radius: 8px; margin-bottom: 15px; transition: 0.3s;" onmouseover="this.style.boxShadow='0 4px 8px rgba(0,0,0,0.1)'" onmouseout="this.style.boxShadow='none'">
    <div style="font-weight: bold; font-size: 1.1em;">OrbitBFT: Enabling Scalable and Robust BFT Consensus in LEO Constellations</div>
    <div style="margin: 5px 0;">Tianyi Sun*, <b>Shuo Liu*</b>, Minghui Xu, Xiuzhen Cheng</div>
    <i>IEEE ICDCS 2026</i> <br>
    <div style="margin-top: 8px;">
      <span style="background: #003366; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em;">CCF B</span>
      <a href="https://arxiv.org/pdf/2605.08132" style="text-decoration:none;"><span style="background: #b31b1b; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fa fa-file-pdf"></i> PDF</span></a>
      <a href="https://github.com/BDS-SDU/WirelessConsensus-Satellite" style="text-decoration:none;"><span style="background: #333; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fab fa-github"></i> Code</span></a>
    </div>
  </div>

  <div style="padding: 15px; border: 1px solid #efefef; border-radius: 8px; margin-bottom: 15px; transition: 0.3s;" onmouseover="this.style.boxShadow='0 4px 8px rgba(0,0,0,0.1)'" onmouseout="this.style.boxShadow='none'">
    <div style="font-weight: bold; font-size: 1.1em;">Asynchronous BFT Consensus Made Wireless</div>
    <div style="margin: 5px 0;"><b>Shuo Liu</b>, Minghui Xu, Tianyi Sun, Xiuzhen Cheng</div>
    <i>IEEE ICDCS 2025</i> <br>
    <div style="margin-top: 8px;">
      <span style="background: #003366; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em;">CCF B</span>
      <a href="https://arxiv.org/pdf/2503.21279" style="text-decoration:none;"><span style="background: #b31b1b; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fa fa-file-pdf"></i> PDF</span></a>
      <a href="https://github.com/BDS-SDU/WirelessConsensus-Async" style="text-decoration:none;"><span style="background: #333; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fab fa-github"></i> Code</span></a>
    </div>
  </div>

  <div style="padding: 15px; border: 1px solid #efefef; border-radius: 8px; margin-bottom: 15px; transition: 0.3s;" onmouseover="this.style.boxShadow='0 4px 8px rgba(0,0,0,0.1)'" onmouseout="this.style.boxShadow='none'">
    <div style="font-weight: bold; font-size: 1.1em;">Partially Synchronous BFT Consensus Made Practical in Wireless Networks</div>
    <div style="margin: 5px 0;"><b>Shuo Liu</b>, Minghui Xu, Yifei Zou, Xiuzhen Cheng, Wangjie Qiu, Gang Qu</div>
    <i>IEEE INFOCOM 2025</i> <br>
    <div style="margin-top: 8px;">
      <span style="background: #cc0000; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em;">CCF A</span>
      <a href="https://arxiv.org/pdf/2412.05512" style="text-decoration:none;"><span style="background: #b31b1b; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fa fa-file-pdf"></i> PDF</span></a>
      <a href="https://github.com/BDS-SDU/WirelessConsensus-Sync" style="text-decoration:none;"><span style="background: #333; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fab fa-github"></i> Code</span></a>
    </div>
  </div>
</div>

<h3 style="border-bottom: none;">Journal Articles</h3>
<div style="padding: 15px; border: 1px solid #efefef; border-radius: 8px; margin-bottom: 15px; transition: 0.3s;" onmouseover="this.style.boxShadow='0 4px 8px rgba(0,0,0,0.1)'" onmouseout="this.style.boxShadow='none'">
  <div style="font-weight: bold; font-size: 1.1em;">Achieving Practical BFT Consensus in Communication-Constrained Wireless Networks</div>
  <div style="margin: 5px 0;"><b>Shuo Liu</b>, Hechuan Guo, Guangyong Shang, Zhen Ma, Jiezhi Chen, Yuezhou Zheng, Yifei Zou, Wangjie Qiu, Gang Qu, Xiuzhen Cheng, Minghui Xu</div>
  <i>IEEE Transactions on Networking, 2026</i> <br>
  <div style="margin-top: 8px;">
    <span style="background: #cc0000; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em;">CCF A</span>
    <a href="https://ieeexplore.ieee.org/abstract/document/11793867/" style="text-decoration:none;"><span style="background: #b31b1b; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fa fa-file-pdf"></i> PDF</span></a>
  </div>
</div>

<div style="padding: 15px; border: 1px solid #efefef; border-radius: 8px; margin-bottom: 15px; transition: 0.3s;" onmouseover="this.style.boxShadow='0 4px 8px rgba(0,0,0,0.1)'" onmouseout="this.style.boxShadow='none'">
  <div style="font-weight: bold; font-size: 1.1em;">Toward Practical Asynchronous BFT Consensus in Communication-Constrained Wireless Networks</div>
  <div style="margin: 5px 0;"><b>Shuo Liu</b>, Hechuan Guo, Jiezhi Chen, Minghui Xu, Xiuzhen Cheng, Zhen Ma, Guangyong Shang</div>
  <i>IEEE Journal on Selected Areas in Communications, 2026</i> <br>
  <div style="margin-top: 8px;">
    <span style="background: #cc0000; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em;">CCF A</span>
    <a href="https://ieeexplore.ieee.org/abstract/document/11770269" style="text-decoration:none;"><span style="background: #b31b1b; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fa fa-file-pdf"></i> PDF</span></a>
  </div>
</div>

<div style="padding: 15px; border: 1px solid #efefef; border-radius: 8px; margin-bottom: 15px; transition: 0.3s;" onmouseover="this.style.boxShadow='0 4px 8px rgba(0,0,0,0.1)'" onmouseout="this.style.boxShadow='none'">
  <div style="font-weight: bold; font-size: 1.1em;">CloudChain: A Cloud Blockchain Using Shared Memory Consensus and RDMA</div>
  <div style="margin: 5px 0;">Minghui Xu, <b>Shuo Liu</b>, Dongxiao Yu, Xiuzhen Cheng, et al.</div>
  <i>IEEE Transactions on Computers, 2022</i> <br>
  <div style="margin-top: 8px;">
    <span style="background: #cc0000; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em;">CCF A</span>
    <a href="https://ieeexplore.ieee.org/abstract/document/9699048" style="text-decoration:none;"><span style="background: #b31b1b; color: white; padding: 2px 6px; border-radius: 3px; font-size: 0.8em; margin-left: 5px;"><i class="fa fa-file-pdf"></i> PDF</span></a>
  </div>
</div>

---

# <i class="fa fa-briefcase"></i> Academic Services

### <i class="fa fa-check-square"></i> Program Committee
* **EuroSys '26** (Shadow PC)

### <i class="fa fa-pencil-alt"></i> Journal Reviewer
* IEEE TIFS, TMC, TC, TWC

---

# <i class="fa fa-book"></i> Teaching at SDU
<table style="width:100%; border-collapse: collapse;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 10px; border-bottom: 2px solid #ddd;">Course</th>
    <th style="padding: 10px; border-bottom: 2px solid #ddd;">Role</th>
    <th style="padding: 10px; border-bottom: 2px solid #ddd;">Period</th>
  </tr>
  <tr>
    <td style="padding: 10px; border-bottom: 1px solid #eee;">Introduction to Cryptography</td>
    <td style="padding: 10px; border-bottom: 1px solid #eee;">Teaching Assistant</td>
    <td style="padding: 10px; border-bottom: 1px solid #eee;">Fall 2021–2026</td>
  </tr>
  <tr>
    <td style="padding: 10px; border-bottom: 1px solid #eee;">Introduction to Blockchain</td>
    <td style="padding: 10px; border-bottom: 1px solid #eee;">Teaching Assistant</td>
    <td style="padding: 10px; border-bottom: 1px solid #eee;">Fall 2023–2025</td>
  </tr>
</table>

<br>
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=LiuShuo1999&label=Profile%20views&color=0e75b6&style=flat" alt="Views" />
</p>
