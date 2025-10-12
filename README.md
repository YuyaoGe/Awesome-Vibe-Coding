# Awesome Vibe Coding

<div align="center">
  <img src="cover.png" alt="Awesome Vibe Coding Cover" width="800"/>
</div>


[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
<!-- [![Paper](https://img.shields.io/badge/Paper-Published-green.svg)]() -->


<!-- > 📄 **Our comprehensive survey paper on Vibe Coding is now published!** Check out our latest academic insights and theoretical foundations. -->


Our work provides the first comprehensive review of Vibe Coding with large language models. Through systematic analysis of 1000+ research papers, we survey the entire Vibe Coding ecosystem, examining critical infrastructure components including LLM architectures for code, coding agent capabilities, development environments, and feedback mechanisms. 

---

## 🎯 Abstract

The advancement of large language models (LLMs) has catalyzed a paradigm shift from code generation assistance to autonomous Coding Agents, enabling a novel development methodology termed "Vibe Coding" where developers validate AI-generated implementations through outcome observation rather than line-by-line code comprehension. 

**We introduce Vibe Coding as a formal discipline, formalizing it through a Constrained Markov Decision Process that captures the dynamic triadic relationship among human developers, software projects, and coding agents.**

Building upon this formalization, we synthesize existing practices into five distinct development models: **Unconstrained Automation, Iterative Conversational Collaboration, Planning-Driven, Test-Driven, and Context-Enhanced Models**, providing the first comprehensive taxonomy in this domain. 


---

## 📚 Table of Contents
- [Awesome Vibe Coding](#awesome-vibe-coding)
  - [🎯 Abstract](#-abstract)
  - [📚 Table of Contents](#-table-of-contents)
  - [🔗 Related Survey](#-related-survey)
  - [🏗️ Definition of Vibe Coding](#️-definition-of-vibe-coding)
  - [🤔 Why Vibe Coding?](#-why-vibe-coding)
  - [📋 Vibe Coding Development Models](#-vibe-coding-development-models)
  - [🧠 Large Language Models for Coding](#-large-language-models-for-coding)
  - [🤖 LLM-based Coding Agent](#-llm-based-coding-agent)
    - [🎯 Decomposition and Planning Capability](#-decomposition-and-planning-capability)
    - [💾 Memory Mechanism](#-memory-mechanism)
    - [⚡ Action Execution](#-action-execution)
    - [🔍 Reflection: Iteration, Validation, and Debugging](#-reflection-iteration-validation-and-debugging)
    - [🤝 Agent Collaboration](#-agent-collaboration)
  - [🛠️ Development Environment of Coding Agent](#️-development-environment-of-coding-agent)
    - [🔒 Isolated Execution Runtime Environment](#-isolated-execution-runtime-environment)
    - [💻 Interactive Development Interface Environment](#-interactive-development-interface-environment)
    - [🌐 Distributed Orchestration Platform Environment](#-distributed-orchestration-platform-environment)
  - [🔄 Feedback Mechanisms](#-feedback-mechanisms)
    - [⚙️ Compiler Feedback](#️-compiler-feedback)
    - [🏃 Execution Feedback](#-execution-feedback)
    - [👤 Human Feedback](#-human-feedback)
    - [🔁 Self-Refinement Feedback](#-self-refinement-feedback)

## 🔗 Related Survey

## 🏗️ Definition of Vibe Coding

## 🤔 Why Vibe Coding?
## 📋 Vibe Coding Development Models
## 🧠 Large Language Models for Coding
<!-- <b>Models</b> -->
<ul>
<li><i><b>Competition-level code generation with AlphaCode</b></i>, Yujia Li, David Choi, Junyoung Chung, Nate Kushman, Julian Schrittwieser, Rémi Leblond, Tom Eccles, James Keeling, Felix Gimeno, Agustin Dal Lago, Thomas Hubert, Peter Choy, Cyprien de Masson d'Autume, Igor Babuschkin, Xinyun Chen, Po-Sen Huang, Johannes Welbl, Sven Gowal, Alexey Cherepanov, James Molloy, Daniel J. Mankowitz, Esme Sutherland Robson, Pushmeet Kohli, Nando de Freitas, Koray Kavukcuoglu, Oriol Vinyals, <a href="https://arxiv.org/abs/2203.07814" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.02-red" alt="arXiv Badge"></a></li>
<li><i><b>CodeGen: An open large language model for code with multi-turn program synthesis</b></i>, Erik Nijkamp, Bo Pang, Hiroaki Hayashi, Lifu Tu, Huan Wang, Yingbo Zhou, Silvio Savarese, Caiming Xiong, <a href="https://arxiv.org/abs/2203.13474" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.03-red" alt="arXiv Badge"></a></li>
<li><i><b>SantaCoder: don't reach for the stars!</b></i>, Loubna Ben Allal, Raymond Li, Denis Kocetkov, Chenghao Mou, Christopher Akiki, Carlos Munoz Ferrandis, Niklas Muennighoff, Mayank Mishra, Alex Gu, Manan Dey, Logesh Kumar Umapathi, Carolyn Jane Anderson, Yangtian Zi, Joel Lamy Poirier, Hailey Schoelkopf, Sergey Troshin, Dmitry Abulkhanov, Manuel Romero, Michael Lappert, Francesco De Toni, Bernardo García del Río, Qian Liu, Shamik Bose, Urvashi Bhattacharyya, Terry Yue Zhuo, Ian Yu, Paulo Villegas, Marco Zocca, Sourab Mangrulkar, David Lansky, Huu Nguyen, Danish Contractor, Luis Villa, Jia Li, Dzmitry Bahdanau, Yacine Jernite, Sean Hughes, Daniel Fried, Arjun Guha, Harm de Vries, Leandro von Werra, <a href="https://arxiv.org/abs/2301.03988" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>StarCoder: may the source be with you!</b></i>, Raymond Li, Loubna Ben Allal, Yangtian Zi, Niklas Muennighoff, Denis Kocetkov, Chenghao Mou, Marc Marone, Christopher Akiki, Jia Li, Jenny Chim, Qian Liu, Evgenii Zheltonozhskii, Terry Yue Zhuo, Thomas Wang, Olivier Dehaene, Mishig Davaadorj, Joel Lamy-Poirier, João Monteiro, Oleh Shliazhko, Nicolas Gontier, Nicholas Meade, Armel Zebaze, Ming-Ho Yee, Logesh Kumar Umapathi, Jian Zhu, Benjamin Lipkin, Muhtasham Oblokulov, Zhiruo Wang, Rudra Murthy, Jason Stillerman, Siva Sankalp Patel, Dmitry Abulkhanov, Marco Zocca, Manan Dey, Zhihan Zhang, Nour Fahmy, Urvashi Bhattacharyya, Wenhao Yu, Swayam Singh, Sasha Luccioni, Paulo Villegas, Maxim Kunakov, Fedor Zhdanov, Manuel Romero, Tony Lee, Nadav Timor, Jennifer Ding, Claire Schlesinger, Hailey Schoelkopf, Jan Ebert, Tri Dao, Mayank Mishra, Alex Gu, Jennifer Robinson, Carolyn Jane Anderson, Brendan Dolan-Gavitt, Danish Contractor, Siva Reddy, Daniel Fried, Dzmitry Bahdanau, Yacine Jernite, Carlos Muñoz Ferrandis, Sean Hughes, Thomas Wolf, Arjun Guha, Leandro von Werra, Harm de Vries, <a href="https://arxiv.org/abs/2305.06161" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.05-red" alt="arXiv Badge"></a></li>
<li><i><b>CodeT5+: Open code large language models for code understanding and generation</b></i>, Yue Wang, Hung Le, Akhilesh Deepak Gotmare, Nghi D.Q. Bui, Junnan Li, Steven C.H. Hoi, <a href="https://arxiv.org/abs/2305.07922" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.05-red" alt="arXiv Badge"></a></li>
<li><i><b>WizardCoder: Empowering code large language models with evol-instruct</b></i>, Ziyang Luo, Can Xu, Pu Zhao, Qingfeng Sun, Xiubo Geng, Wenxiang Hu, Chongyang Tao, Jing Ma, Qingwei Lin, Daxin Jiang, <a href="https://arxiv.org/abs/2306.08568" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.06-red" alt="arXiv Badge"></a></li>
<li><i><b>CodeGemma: Open code models based on Gemma</b></i>, CodeGemma Team (Heri Zhao, Jeffrey Hui, Joshua Howland, Nam Nguyen, Siqi Zuo, Andrea Hu, Christopher A. Choquette-Choo, Jingyue Shen, Joe Kelley, Kshitij Bansal, Luke Vilnis, Mateo Wirth, Paul Michel, Peter Choy, Pratik Joshi, Ravin Kumar, Sarmad Hashmi, Shubham Agrawal, Zhitao Gong, Jane Fine, Tris Warkentin, Ale Jakse Hartman, Bin Ni, Kathy Korevec, Kelly Schaefer, Scott Huffman), <a href="https://arxiv.org/abs/2406.11409" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Code Llama: Open foundation models for code</b></i>, Baptiste Rozière, Jonas Gehring, Fabian Gloeckle, Sten Sootla, Itai Gat, Xiaoqing Ellen Tan, Yossi Adi, Jingyu Liu, Romain Sauvestre, Tal Remez, Jérémy Rapin, Artyom Kozhevnikov, Ivan Evtimov, Joanna Bitton, Manish Bhatt, Cristian Canton Ferrer, Aaron Grattafiori, Wenhan Xiong, Alexandre Défossez, Jade Copet, Faisal Azhar, Hugo Touvron, Louis Martin, Nicolas Usunier, Thomas Scialom, Gabriel Synnaeve, <a href="https://arxiv.org/abs/2308.12950" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.08-red" alt="arXiv Badge"></a></li>
<li><i><b>Magicoder: Empowering code generation with OSS-Instruct</b></i>, Yuxiang Wei, Zhe Wang, Jiawei Liu, Yifeng Ding, Lingming Zhang, <a href="https://arxiv.org/abs/2312.02120" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.12-red" alt="arXiv Badge"></a></li>
<li><i><b>DeepSeek-Coder: When the Large Language Model Meets Programming--The Rise of Code Intelligence</b></i>, Daya Guo, Qihao Zhu, Dejian Yang, Zhenda Xie, Kai Dong, Wentao Zhang, Guanting Chen, Xiao Bi, Y. Wu, Y.K. Li, Fuli Luo, Yingfei Xiong, Wenfeng Liang, <a href="https://arxiv.org/abs/2401.14196" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>StarCoder 2 and the Stack v2: The next generation</b></i>, Anton Lozhkov, Raymond Li, Loubna Ben Allal, Federico Cassano, Joel Lamy-Poirier, Nouamane Tazi, Ao Tang, Dmytro Pykhtar, Jiawei Liu, Yuxiang Wei, Tianyang Liu, Max Tian, Denis Kocetkov, Arthur Zucker, Younes Belkada, Zijian Wang, Qian Liu, Dmitry Abulkhanov, Indraneil Paul, Zhuang Li, Wen-Ding Li, Megan Risdal, Jia Li, Jian Zhu, Terry Yue Zhuo, Evgenii Zheltonozhskii, Nii Osae Osae Dade, Wenhao Yu, Lucas Krauß, Naman Jain, Yixuan Su, Xuanli He, Manan Dey, Edoardo Abati, Yekun Chai, Niklas Muennighoff, Xiangru Tang, Muhtasham Oblokulov, Christopher Akiki, Marc Marone, Chenghao Mou, Mayank Mishra, Alex Gu, Binyuan Hui, Tri Dao, Armel Zebaze, Olivier Dehaene, Nicolas Patry, Canwen Xu, Julian McAuley, Han Hu, Torsten Scholak, Sebastien Paquet, Jennifer Robinson, Carolyn Jane Anderson, Nicolas Chapados, Mostofa Patwary, Nima Tajbakhsh, Yacine Jernite, Carlos Muñoz Ferrandis, Lingming Zhang, Sean Hughes, Thomas Wolf, Arjun Guha, Leandro von Werra, Harm de Vries, <a href="https://arxiv.org/abs/2402.19173" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.02-red" alt="arXiv Badge"></a></li>
<li><i><b>DeepSeek-Coder-V2: Breaking the barrier of closed-source models in code intelligence</b></i>, DeepSeek-AI (Qihao Zhu, Daya Guo, Zhihong Shao, Dejian Yang, Peiyi Wang, Runxin Xu, Y. Wu, Yukun Li, Huazuo Gao, Shirong Ma, Wangding Zeng, Xiao Bi, Zihui Gu, Hanwei Xu, Damai Dai, Kai Dong, Liyue Zhang, Yishi Piao, Zhibin Gou, Zhenda Xie, Zhewen Hao, Bingxuan Wang, Junxiao Song, Deli Chen, Xin Xie, Kang Guan, Yuxiang You, Aixin Liu, Qiushi Du, Wenjun Gao, Xuan Lu, Qinyu Chen, Yaohui Wang, Chengqi Deng, Jiashi Li, Chenggang Zhao, Chong Ruan, Fuli Luo, Wenfeng Liang), <a href="https://arxiv.org/abs/2406.11931" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Qwen2.5-Coder Technical Report</b></i>, Binyuan Hui, Jian Yang, Zeyu Cui, Jiaxi Yang, Dayiheng Liu, Lei Zhang, Tianyu Liu, Jiajun Zhang, Bowen Yu, Kai Dang, Qiyao Peng, Yuqin Zhou, Zheng Zhao, Keming Lu, Xingzhang Ren, Yifu Chen, Junyang Lin, <a href="https://arxiv.org/abs/2409.12186" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.09-red" alt="arXiv Badge"></a></li>
<li><i><b>OpenCoder: The Open Cookbook for Top-Tier Code Large Language Models</b></i>, Siming Huang, Tianhao Cheng, Jason Klein Liu, Jiaran Hao, Liuyihan Song, Yang Xu, J. Yang, Jiaheng Liu, Chenchen Zhang, Linzheng Chai, Ruifeng Yuan, Zhaoxiang Zhang, Jie Fu, Qian Liu, Ge Zhang, Zili Wang, Yuan Qi, Yinghui Xu, Wei Chu, <a href="https://arxiv.org/abs/2411.04905" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.11-red" alt="arXiv Badge"></a></li>
<li><i><b>Codestral 25.01</b></i>, Mistral AI, <a href="https://mistral.ai/news/codestral/" target="_blank"><img src="https://img.shields.io/badge/Blog-2025.01-blue" alt="Blog Badge"></a></li>
<li><i><b>Code-R1: Reproducing R1 for Code with Reliable Rewards</b></i>, Jiawei Liu, Lingming Zhang, <a href="https://github.com/ganler/code-r1" target="_blank"><img src="https://img.shields.io/badge/GitHub-2025.05-green" alt="GitHub Badge"></a></li>
<li><i><b>Qwen3 Technical Report</b></i>, Qwen Team, <a href="https://arxiv.org/abs/2505.09388" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Kimi-Dev Technical Report</b></i>, Kimi Team, <a href="https://moonshotai.github.io/Kimi-Dev/" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
<li><i><b>CWM: An Open-Weights LLM for Research on Code Generation with World Models</b></i>, Meta FAIR CodeGen Team, <a href="https://arxiv.org/abs/2510.02387" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.09-red" alt="arXiv Badge"></a></li>
</ul>

---

## 🤖 LLM-based Coding Agent


### 🎯 Decomposition and Planning Capability
### 💾 Memory Mechanism
### ⚡ Action Execution
### 🔍 Reflection: Iteration, Validation, and Debugging
### 🤝 Agent Collaboration

---

## 🛠️ Development Environment of Coding Agent

### 🔒 Isolated Execution Runtime Environment
### 💻 Interactive Development Interface Environment
### 🌐 Distributed Orchestration Platform Environment


## 🔄 Feedback Mechanisms

### ⚙️ Compiler Feedback
### 🏃 Execution Feedback
### 👤 Human Feedback
### 🔁 Self-Refinement Feedback
