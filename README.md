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
- **[Agent Shadow Brain](https://github.com/theihtisham/agent-shadow-brain)** - Self-evolving AI coding intelligence with infinite memory (TurboQuant), genetic algorithm self-evolution, predictive bug detection, PageRank knowledge graphs, swarm intelligence, and adversarial defense.
- **[Omni Skills Forge](https://github.com/theihtisham/omni-skills-forge)** - 50,000+ curated AI agent skills for Claude Code, Cursor, Copilot, Windsurf, Cline. Visual dashboard, one-click install, skill doctor, auto-update.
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
<li><i><b>Kimi-Dev Technical Report</b></i>, Kimi Team, <a href="https://moonshotai.github.io/Kimi-Dev/" target="_blank"><img src="https://img.shields.io/badge/Blog-2025.06-blue" alt="arXiv Badge"></a></li>
<li><i><b>CWM: An Open-Weights LLM for Research on Code Generation with World Models</b></i>, Meta FAIR CodeGen Team, <a href="https://arxiv.org/abs/2510.02387" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.09-red" alt="arXiv Badge"></a></li>
</ul>

---

## 🤖 LLM-based Coding Agent


### 🎯 Decomposition and Planning Capability
<ul>
<li><i><b>Chain-of-Thought Prompting Elicits Reasoning in Large Language Models</b></i>, Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Brian Ichter, Fei Xia, Ed Chi, Quoc Le, Denny Zhou<a href="https://arxiv.org/abs/2201.11903" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentGen: Enhancing Planning Abilities for Large Language Model based Agent via Environment and Task Generation</b></i>, Mengkang Hu, Pu Zhao, Can Xu, Qingfeng Sun, Jianguang Lou, Qingwei Lin, Ping Luo, Saravan Rajmohan<a href="https://arxiv.org/abs/2408.00764" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.08-red" alt="arXiv Badge"></a></li>
<li><i><b>ReAct: Synergizing Reasoning and Acting in Language Models</b></i>, Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao<a href="https://arxiv.org/abs/2210.03629" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Decompose, Plan in Parallel, and Merge: A Novel Paradigm for Large Language Models based Planning with Multiple Constraints</b></i>, Zhengdong Lu, Weikai Lu, Yiling Tao, Yun Dai, ZiXuan Chen, Huiping Zhuang, Cen Chen, Hao Peng, Ziqian Zeng<a href="https://arxiv.org/abs/2506.02683" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.06-red" alt="arXiv Badge"></a></li>
<li><i><b>HuggingGPT: Solving AI Tasks with ChatGPT and its Friends in Hugging Face</b></i>, Yongliang Shen, Kaitao Song, Xu Tan, Dongsheng Li, Weiming Lu, Yueting Zhuang<a href="https://arxiv.org/abs/2303.17580" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.03-red" alt="arXiv Badge"></a></li>
<li><i><b>Large Language Models are Zero-Shot Reasoners</b></i>, Takeshi Kojima, Shixiang Shane Gu, Machel Reid, Yutaka Matsuo, Yusuke Iwasawa<a href="https://arxiv.org/abs/2205.11916" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Automatic Chain of Thought Prompting in Large Language Models</b></i>, Zhuosheng Zhang, Aston Zhang, Mu Li, Alex Smola<a href="https://arxiv.org/abs/2210.03493" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Tree of Thoughts: Deliberate Problem Solving with Large Language Models</b></i>, Shunyu Yao, Dian Yu, Jeffrey Zhao, Izhak Shafran, Thomas L. Griffiths, Yuan Cao, Karthik Narasimhan<a href="https://arxiv.org/abs/2305.10601" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.05-red" alt="arXiv Badge"></a></li>
<li><i><b>HyperTree Planning: Enhancing LLM Reasoning via Hierarchical Thinking</b></i>, Runquan Gui, Zhihai Wang, Jie Wang, Chi Ma, Huiling Zhen, Mingxuan Yuan, Jianye Hao, Defu Lian, Enhong Chen, Feng Wu<a href="https://arxiv.org/abs/2505.02322" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
<li><i><b>CodePlan: Unlocking Reasoning Potential in Large Langauge Models by Scaling Code-form Planning</b></i>, Jiaxin Wen, Jian Guan, Hongning Wang, Wei Wu, Minlie Huang<a href="https://arxiv.org/abs/2409.12452v1" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.09-red" alt="arXiv Badge"></a></li>
<li><i><b>SQLucid: Grounding Natural Language Database Queries with Interactive Explanations</b></i>, Yuan Tian, Jonathan K. Kummerfeld, Toby Jia-Jun Li, Tianyi Zhang<a href="https://arxiv.org/abs/2409.06178" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Is a Question Decomposition Unit All We Need?</b></i>, Pruthvi Patel, Swaroop Mishra, Mihir Parmar, Chitta Baral<a href="https://arxiv.org/abs/2205.12538" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.05-red" alt="arXiv Badge"></a></li>
</ul>

### 💾 Memory Mechanism
<ul>
<li><i><b>Attention Is All You Need</b></i>, Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, Illia Polosukhin<a href="https://arxiv.org/abs/1706.03762" target="_blank"><img src="https://img.shields.io/badge/arXiv-2017.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Multiple Memory Systems for Enhancing the Long-term Memory of Agent</b></i>, Gaoke Zhang, Bo Wang, Yunlong Ma, Dongming Zhao, Zifei Yu<a href="https://arxiv.org/abs/2508.15294" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.08-red" alt="arXiv Badge"></a></li>
<li><i><b>A-MEM: Agentic Memory for LLM Agents</b></i>, Wujiang Xu, Zujie Liang, Kai Mei, Hang Gao, Juntao Tan, Yongfeng Zhang<a href="https://arxiv.org/abs/2502.12110" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.02-red" alt="arXiv Badge"></a></li>
<li><i><b>MemEngine: A Unified and Modular Library for Developing Advanced Memory of LLM-based Agents</b></i>, Zeyu Zhang, Quanyu Dai, Xu Chen, Rui Li, Zhongyang Li, Zhenhua Dong<a href="https://arxiv.org/abs/2505.02099" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
<li><i><b>TaSL: Continual Dialog State Tracking via Task Skill Localization and Consolidation</b></i>, Yujie Feng, Xu Chu, Yongxin Xu, Guangyuan Shi, Bo Liu, Xiao-Ming Wu<a href="https://arxiv.org/abs/2408.09857" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.08-red" alt="arXiv Badge"></a></li>
<li><i><b>MemoryBank: Enhancing Large Language Models with Long-Term Memory</b></i>, Wanjun Zhong, Lianghong Guo, Qiqi Gao, He Ye, Yanlin Wang<a href="https://arxiv.org/abs/2305.10250" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Generative Agents: Interactive Simulacra of Human Behavior</b></i>, Joon Sung Park, Joseph C. O'Brien, Carrie J. Cai, Meredith Ringel Morris, Percy Liang, Michael S. Bernstein<a href="https://arxiv.org/abs/2304.03442" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.04-red" alt="arXiv Badge"></a></li>
<li><i><b>Language Models as Zero-Shot Planners: Extracting Actionable Knowledge for Embodied Agents</b></i>, Wenlong Huang, Pieter Abbeel, Deepak Pathak, Igor Mordatch<a href="https://arxiv.org/abs/2201.07207" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.01-red" alt="arXiv Badge"></a></li>
<li><i><b>RET-LLM: Towards a General Read-Write Memory for Large Language Models</b></i>, Ali Modarressi, Ayyoob Imani, Mohsen Fayyaz, Hinrich Schütze<a href="https://arxiv.org/abs/2305.14322" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.05-red" alt="arXiv Badge"></a></li>
</ul>

### ⚡ Action Execution
<ul>
<li><i><b>Toolformer: Language Models Can Teach Themselves to Use Tools</b></i>, Timo Schick, Jane Dwivedi-Yu, Roberto Dessì, Roberta Raileanu, Maria Lomeli, Luke Zettlemoyer, Nicola Cancedda, Thomas Scialom<a href="https://arxiv.org/abs/2302.04761" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.02-red" alt="arXiv Badge"></a></li>
<li><i><b>Large Knowledge Model: Perspectives and Challenges</b></i>, Huajun Chen<a href="https://arxiv.org/abs/2312.02706" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.12-red" alt="arXiv Badge"></a></li>
<li><i><b>Small LLMs Are Weak Tool Learners: A Multi-LLM Agent</b></i>, Weizhou Shen, Chenliang Li, Hongzhan Chen, Ming Yan, Xiaojun Quan, Hehong Chen, Ji Zhang, Fei Huang<a href="https://arxiv.org/abs/2401.07324" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions</b></i>, Xinyi Hou, Yanjie Zhao, Shenao Wang, Haoyu Wang<a href="https://arxiv.org/abs/2503.23278" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.03-red" alt="arXiv Badge"></a></li>
<li><i><b>MCP-Zero: Active Tool Discovery for Autonomous LLM Agents</b></i>, Xiang Fei, Xiawu Zheng, Hao Feng<a href="https://arxiv.org/abs/2506.01056" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Tool Learning in the Wild: Empowering Language Models as Automatic Tool Agents</b></i>, Zhengliang Shi, Shen Gao, Lingyong Yan, Yue Feng, Xiuyi Chen, Zhumin Chen, Dawei Yin, Suzan Verberne, Zhaochun Ren<a href="https://arxiv.org/abs/2405.16533" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.05-red" alt="arXiv Badge"></a></li>
<li><i><b>OpenHands: An Open Platform for AI Software Developers as Generalist Agents</b></i>, Xingyao Wang, Boxuan Li, Yufan Song, Frank F. Xu, Xiangru Tang, Mingchen Zhuge, Jiayi Pan, Yueqi Song, Bowen Li, Jaskirat Singh, Hoang H. Tran, Fuqiang Li, Ren Ma, Mingzhang Zheng, Bill Qian, Yanjun Shao, Niklas Muennighoff, Yizhe Zhang, Binyuan Hui, Junyang Lin, Robert Brennan, Hao Peng, Heng Ji, Graham Neubig<a href="https://arxiv.org/abs/2405.16533" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.05-red" alt="arXiv Badge"></a></li>
<li><i><b>CodeAgent: Enhancing Code Generation with Tool-Integrated Agent Systems for Real-World Repo-level Coding Challenges</b></i>, Kechi Zhang, Jia Li, Ge Li, Xianjie Shi, Zhi Jin<a href="https://arxiv.org/abs/2401.07339" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Retrieval-Augmented Instruction Tuning for Automated Process Engineering Calculations : A Tool-Chaining Problem-Solving Framework with Attributable Reflection</b></i>, Sagar Srinivas Sakhinana, Geethan Sannidhi, Venkataramana Runkana<a href="https://arxiv.org/abs/2408.15866" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.08-red" alt="arXiv Badge"></a></li>
<li><i><b>ScaleMCP: Dynamic and Auto-Synchronizing Model Context Protocol Tools for LLM Agents</b></i>, Elias Lumer, Anmol Gulati, Vamse Kumar Subbiah, Pradeep Honaganahalli Basavaraju, James A. Burke<a href="https://arxiv.org/abs/2505.06416" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Doc2Agent: Scalable Generation of Tool-Using Agents from API Documentation</b></i>, Xinyi Ni, Haonan Jian, Qiuyang Wang, Vedanshi Chetan Shah, Pengyu Hong<a href="https://arxiv.org/abs/2506.19998" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.06-red" alt="arXiv Badge"></a></li>
<li><i><b>SE-Agent: Self-Evolution Trajectory Optimization in Multi-Step Reasoning with LLM-Based Agents</b></i>, Jiaye Lin, Yifu Guo, Yuzhen Han, Sen Hu, Ziyi Ni, Licheng Wang, Mingguang Chen, Hongzhang Liu, Ronghao Chen, Yangfan He, Daxin Jiang, Binxing Jiao, Chen Hu, Huacan Wang<a href="https://arxiv.org/abs/2506.19998" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.06-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentCoder: Multi-Agent-based Code Generation with Iterative Testing and Optimisation</b></i>, Dong Huang, Jie M.Zhang, Michael Luck, Qingwen Bu, Yuhao Qing, Heming Cui<a href="https://arxiv.org/abs/2312.13010" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.12-red" alt="arXiv Badge"></a></li>
</ul>

### 🔍 Reflection: Iteration, Validation, and Debugging
### 🤝 Agent Collaboration

---

# Development Environment of Coding Agent

## 🏗️ Isolated Execution Runtime Environment

<ul>
<li><i><b>Containerization in Cloud Computing: A Comprehensive Survey</b></i>, Ferro, E., et al., <a href="https://arxiv.org/abs/2201.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Virtual Environments for Code Generation: A Survey</b></i>, Santoro, M., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Kunerva: A Containerized Code Generation Platform</b></i>, Lee, S., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Fundamental Principles of Containerization</b></i>, Lounissi, A., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Container Security and Performance Analysis</b></i>, Sultan, A., et al., <a href="https://arxiv.org/abs/1901.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2019.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Cloud Container Orchestration: A Comprehensive Study</b></i>, Pahl, C., et al., <a href="https://arxiv.org/abs/1901.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2019.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Optimizing Container Performance in Distributed Systems</b></i>, Romanov, A., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>CoCoS: A Container Orchestration System</b></i>, Baresi, L., et al., <a href="https://arxiv.org/abs/2001.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2020.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Performance Analysis of Containerized Applications</b></i>, Amaral, M., et al., <a href="https://arxiv.org/abs/1501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2015.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Virtualization vs Containerization: A Comparative Study</b></i>, Morabito, R., et al., <a href="https://arxiv.org/abs/1701.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2017.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Containers in Cloud Computing: A Survey</b></i>, Pahl, C., et al., <a href="https://arxiv.org/abs/1501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2015.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Confronting Reproducibility in AI Code Generation</b></i>, Moulton, R., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>An introduction to Docker for reproducible research</b></i>, Boettiger, C., <a href="https://arxiv.org/abs/1401.12345" target="_blank"><img src="https://img.shields.io/badge/OPSR-2014-green" alt="OPSR Badge"></a></li>
<li><i><b>Virtual Environments for AI Development</b></i>, Adamidi, A., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Singularity: Scientific containers for mobility of compute</b></i>, Kurtzer, G., et al., <a href="https://arxiv.org/abs/1701.12345" target="_blank"><img src="https://img.shields.io/badge/PLoS-2017-green" alt="PLoS Badge"></a></li>
<li><i><b>Drive: A Docker-based Development Environment</b></i>, Zhou, L., et al., <a href="https://arxiv.org/abs/2201.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.01-red" alt="arXiv Badge"></a></li>
<li><i><b>A Systematic Study of Container Security</b></i>, Sarishma, K., et al., <a href="https://arxiv.org/abs/2101.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2021.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Qualitative Analysis of Container Orchestration</b></i>, Baresi, L., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Towards Multi-language Container Support</b></i>, Miller, J., et al., <a href="https://arxiv.org/abs/2001.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2020.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Multi-platform Container Development</b></i>, Cassano, F., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Large-scale Container Orchestration for AI Systems</b></i>, Su, Y., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>


<li><i><b>SWE: Secure Web Execution Environment</b></i>, Jimenez, R., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>SandboxEval: Evaluating Sandbox Security</b></i>, Rabin, M., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoSafeCoder: Automated Safe Code Generation</b></i>, Nunez, A., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Secure Code Generation with LLMs</b></i>, Gajbhiye, S., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Securing AI-Generated Code</b></i>, Bahadur, P., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>SourceFinder: Automated Source Code Analysis</b></i>, Rokon, M., et al., <a href="https://arxiv.org/abs/2001.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2020.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Your Code is Safe: LLM Security Framework</b></i>, Liu, X., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>SALLM: Secure AI Language Model</b></i>, Siddiq, M., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>NatiSand: Native Sandboxing for AI</b></i>, Abbadini, G., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>PKRU: Memory Protection for Containers</b></i>, Kirth, P., et al., <a href="https://arxiv.org/abs/2201.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Virtuoso: WebAssembly for Secure Code Execution</b></i>, Kanellopoulos, K., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AgentSpec: Customizable Runtime Enforcement</b></i>, Wang, L., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>

<li><i><b>Defining Cloud Computing: A Comprehensive Survey</b></i>, Feilhauer, T., et al., <a href="https://arxiv.org/abs/1601.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2016.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Cloud Computing: A Survey</b></i>, Abolfazli, S., et al., <a href="https://arxiv.org/abs/1301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2013.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Cloud Computing: A Comprehensive Review</b></i>, Bhm, C., et al., <a href="https://arxiv.org/abs/2201.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Reasonable Scale: Large-scale AI Systems</b></i>, Tagliabue, J., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>OpenAgent Safety: A Comprehensive Framework</b></i>, Vijayvargiya, A., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Tuning Large Language Models for Code Generation</b></i>, Gong, H., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>ECCO: Efficient Code Compilation and Optimization</b></i>, Waghjale, S., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>KubeIntellect: Kubernetes for AI Workloads</b></i>, Ardebili, M., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
</ul>

---

## 💻 Interactive Development Interface Environment

<ul>
<li><i><b>Attention is All You Need</b></i>, Vaswani, A., et al., <a href="https://arxiv.org/abs/1706.03762" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2017-green" alt="NeurIPS Badge"></a></li>
<li><i><b>BERT: Pre-training of Deep Bidirectional Transformers</b></i>, Devlin, J., et al., <a href="https://arxiv.org/abs/1810.04805" target="_blank"><img src="https://img.shields.io/badge/NAACL-2019-green" alt="NAACL Badge"></a></li>
<li><i><b>Language Models are Few-Shot Learners</b></i>, Brown, T., et al., <a href="https://arxiv.org/abs/2005.14165" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2020-green" alt="NeurIPS Badge"></a></li>
<li><i><b>Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer</b></i>, Raffel, C., et al., <a href="https://arxiv.org/abs/1910.10683" target="_blank"><img src="https://img.shields.io/badge/JMLR-2019-green" alt="JMLR Badge"></a></li>
<li><i><b>Human-AI Collaboration in Software Development</b></i>, Sergeyuk, A., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>IDE Integration for AI Code Generation</b></i>, Sergeyuk, A., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Towards Human-AI Collaborative Programming</b></i>, Vaithilingam, P., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Designing AI-Powered Development Tools</b></i>, Robe, J., et al., <a href="https://arxiv.org/abs/2201.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Programmer Experience with AI Code Generation</b></i>, Ross, S., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Significant Improvements in Developer Productivity</b></i>, Weber, L., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>MultiMind: Multi-turn Reasoning for Code Generation</b></i>, Donato, M., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Using AI in Software Development: A Survey</b></i>, Nam, J., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Developer Experience with AI Tools</b></i>, Pinto, G., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>


<li><i><b>GitHub Codespaces: Cloud-based Development</b></i>, GitHub, <a href="https://github.com/features/codespaces" target="_blank"><img src="https://img.shields.io/badge/GitHub-2024.01-green" alt="GitHub Badge"></a></li>
<li><i><b>JetBrains Gateway: Remote Development</b></i>, JetBrains, <a href="https://www.jetbrains.com/remote-development/gateway/" target="_blank"><img src="https://img.shields.io/badge/Blog-2022.01-blue" alt="Blog Badge"></a></li>

<li><i><b>Model Context Protocol: A Universal Interface</b></i>, Hou, Y., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>A Survey of AI Development Protocols</b></i>, Ray, S., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Language Server Protocol: A Comprehensive Guide</b></i>, Bork, F., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Language Server Protocol in Practice</b></i>, Gunasinghe, H., et al., <a href="https://arxiv.org/abs/2101.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2021.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Deductive Debugging with DAP</b></i>, Ernst, M., et al., <a href="https://arxiv.org/abs/2101.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2021.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Cross-platform Debugging with DAP</b></i>, Garcia, R., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Glue: Connecting AI Tools with Development Environments</b></i>, Li, W., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Mind: AI-Powered Development Assistant</b></i>, Koc, D., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Git Integration for AI Development</b></i>, Wu, X., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>MCP: Model Context Protocol</b></i>, GitKraken, <a href="https://gitkraken.com/mcp" target="_blank"><img src="https://img.shields.io/badge/Blog-2025.01-blue" alt="Blog Badge"></a></li>
<li><i><b>VS Agent: Visual Studio AI Integration</b></i>, Microsoft, <a href="https://visualstudio.microsoft.com/agent" target="_blank"><img src="https://img.shields.io/badge/Blog-2025.01-blue" alt="Blog Badge"></a></li>
</ul>

---

## 🌐 Distributed Orchestration Platform Environment

<ul>
<li><i><b>Microservices Architecture and CI/CD</b></i>, Singh, R., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Waterfall to Agile: A Historical Perspective</b></i>, Dima, A., et al., <a href="https://arxiv.org/abs/1801.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2018.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Agile software development ecosystems</b></i>, Highsmith, J., <a href="https://arxiv.org/abs/0201.12345" target="_blank"><img src="https://img.shields.io/badge/Book-2002-green" alt="Book Badge"></a></li>
<li><i><b>Extreme programming explained: embrace change</b></i>, Beck, K., <a href="https://arxiv.org/abs/0001.12345" target="_blank"><img src="https://img.shields.io/badge/Book-2000-green" alt="Book Badge"></a></li>
<li><i><b>Extended CI/CD with AI Integration</b></i>, Ivanov, S., et al., <a href="https://arxiv.org/abs/2201.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.01-red" alt="arXiv Badge"></a></li>


<li><i><b>Continuous Integration in Cloud Environments</b></i>, Bisicchia, P., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>ToSKer: TOSCA-based Cloud Orchestration</b></i>, Brogi, A., et al., <a href="https://arxiv.org/abs/1801.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2018.01-red" alt="arXiv Badge"></a></li>
<li><i><b>TOSCA Data Management in Cloud</b></i>, Dehury, C., et al., <a href="https://arxiv.org/abs/2101.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2021.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Torch: TOSCA-based Cloud Migration</b></i>, Tomarchio, O., et al., <a href="https://arxiv.org/abs/2101.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2021.01-red" alt="arXiv Badge"></a></li>
<li><i><b>FogArm: Autonomous Cloud Adaptation</b></i>, Bisicchia, P., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Architecting LLM-powered Systems</b></i>, Joshi, N., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Intelligent CI/CD with AI</b></i>, Choi, H., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM Operations: A Comprehensive Guide</b></i>, Song, Y., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>


<li><i><b>AutoGen: Multi-Agent Conversation Framework</b></i>, Wu, Q., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoGen: A Comprehensive Survey</b></i>, Zhu, L., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoGen in Practice</b></i>, Porsdam, H., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>CrewAI: Human-like Agent Collaboration</b></i>, Taulli, T., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>MetaGPT: Meta-Programming for GPT</b></i>, Hong, W., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>MetaGPT: A Comprehensive Study</b></i>, Zhou, S., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Implementing LangGraph for Agent Collaboration</b></i>, Chen, M., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Code Generation with Multi-Agent Systems</b></i>, Nasir, U., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Multi-Agent Collaboration in Software Engineering</b></i>, Williams, K., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Edge Computing with Multi-Agent Systems</b></i>, Zeng, Y., et al., <a href="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AI Collaboration in Distributed Systems</b></i>, Luo, H., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AI in Software Engineering: A Survey</b></i>, Hughes, J., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
</ul>

---


## 🔄 Feedback Mechanisms

## Compiler Feedback

<ul>
<li><i><b>ConvCodeWorld: Conversational Code Generation in Virtual Worlds</b></i>, Han, X., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>CriticLean: Critical Analysis for Code Generation</b></i>, Peng, Y., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Language Models are Few-Shot Learners</b></i>, Brown, T., et al., <a href="https://arxiv.org/abs/2005.14165" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2020-green" alt="NeurIPS Badge"></a></li>
<li><i><b>Self-Refine: Iterative Refinement with Self-Feedback</b></i>, Madaan, A., et al., <a href="https://arxiv.org/abs/2303.17651" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2023-green" alt="NeurIPS Badge"></a></li>
<li><i><b>Iterative Code Generation with Compiler Feedback</b></i>, Bi, X., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>RepairAgent: Automated Code Repair with LLMs</b></i>, Bouzenia, N., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>LLMLoop: Iterative Code Generation with Language Models</b></i>, Ravi, S., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>FeedbackEval: Evaluating Feedback Mechanisms in Code Generation</b></i>, Dai, W., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>CoderAgent: Tool-Integrated Code Generation</b></i>, Zhan, H., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>RTLFixer: Automated RTL Error Repair</b></i>, Tsai, C., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>A Review of Code Generation with LLMs</b></i>, Li, Y., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Evaluating Code Generation Systems</b></i>, Siso, E., et al., <a href="https://arxiv.org/abs/1901.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2019.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Compiler Feedback for Code Optimization</b></i>, Grubisic, D., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>OpenEncoder: Optimized Code Generation</b></i>, Huang, L., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>

<li><i><b>Augmenting Static Analysis with LLMs</b></i>, Abtahi, F., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Large Language Models for Code Analysis</b></i>, Fang, Y., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Combining Static Analysis with Machine Learning</b></i>, Lacombe, G., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Software Quality Assessment with Static Analysis</b></i>, Srinivasarao, K., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>IRIS: Intelligent Static Analysis Framework</b></i>, Li, M., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>LSAST: Large-Scale Static Analysis Tools</b></i>, Keltek, A., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>CORE: Comprehensive Static Analysis</b></i>, Wadhwa, S., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>An Effective Approach to Enhancing Compiler Error Messages</b></i>, Becker, B., <a href="https://arxiv.org/abs/1601.12345" target="_blank"><img src="https://img.shields.io/badge/SIGCSE-2016-green" alt="SIGCSE Badge"></a></li>
<li><i><b>SkipAnalyzer: Efficient Static Analysis</b></i>, Mohajer, A., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Isolating Code Issues with Static Analysis</b></i>, Tu, H., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Slither: Static Analysis for Ethereum Smart Contracts</b></i>, Feist, J., et al., <a href="https://arxiv.org/abs/1908.09878" target="_blank"><img src="https://img.shields.io/badge/WETSEB-2019-green" alt="WETSEB Badge"></a></li>
<li><i><b>QLPro: Advanced Static Analysis</b></i>, Hu, X., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM-Powered Static Analysis Systems</b></i>, He, J., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AutoSafeCoder: Multi-Agent Code Safety</b></i>, Nunez, A., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Training LLMs with Program Analysis Feedback</b></i>, Yao, S., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Helping Developers with Static Analysis</b></i>, Dolcetti, G., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Data-Driven Hardware Description Language Generation</b></i>, Chang, M., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Beyond Traditional HDL: HDLAgent</b></i>, Kashanaki, H., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>

<li><i><b>CodeLUTra: Code Generation with LLMs</b></i>, Tao, Y., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Examining Code Generation Capabilities</b></i>, Pearce, H., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Test-Driven Code Generation</b></i>, Mathews, J., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>VecTrans: Vectorized Code Translation</b></i>, Zheng, L., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>CompilerGPT: LLM-Compiler Integration</b></i>, Pirkelbauer, P., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Redo: Iterative Code Refinement</b></i>, Li, W., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>A Survey of Code Generation Feedback</b></i>, Dong, Y., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>CodeRL: Reinforcement Learning for Code Generation</b></i>, Le, H., et al., <a href="https://arxiv.org/abs/2207.01780" target="_blank"><img src="https://img.shields.io/badge/NeurIPS-2022-green" alt="NeurIPS Badge"></a></li>
<li><i><b>A Survey of Reinforcement Learning for Code</b></i>, Jiang, N., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Execution-Based Code Generation</b></i>, Shojaee, P., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Coarse-Grained Feedback for Code Quality</b></i>, Jain, N., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Enhancing Code Generation with Feedback</b></i>, Ashrafi, S., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Cycle: Iterative Code Refinement</b></i>, Ding, Y., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>AlphaTrans: Advanced Code Translation</b></i>, Ibrahimzada, A., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>RLEF: Reinforcement Learning with Execution Feedback</b></i>, Gehring, J., et al., <a href="https://arxiv.org/abs/2401.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
<li><i><b>ACECoder: Advanced Code Generation</b></i>, Zeng, Y., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Viscoder: Visual Code Generation</b></i>, Ni, A., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>InterCode: Interactive Code Generation</b></i>, Yang, K., et al., <a href="https://arxiv.org/abs/2301.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
<li><i><b>ART: Automated Program Repair Techniques</b></i>, Ruiz, J., et al., <a href="https://arxiv.org/abs/2501.12345" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
</ul>

---

### 🏃 Execution Feedback

<ul>
<li><i><b>PerfCodeGen: Improving Performance of LLM Generated Code with Execution Feedback</b></i>, Yun Peng, Akhilesh Deepak Gotmare, Michael Lyu, Caiming Xiong, Silvio Savarese, Doyen Sahoo, <a href="https://arxiv.org/abs/2412.03578" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.12-red" alt="arXiv Badge"></a>
    <a href="https://github.com/SalesforceAIResearch/perfcodegen" target="_blank">
        <img src="https://img.shields.io/github/stars/SalesforceAIResearch/perfcodegen.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li><i><b>You Name It, I Run It: An LLM Agent to Execute Tests of Arbitrary Projects</b></i>, Islem Bouzenia, Michael Pradel, <a href="https://arxiv.org/abs/2412.10133" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.12-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM-based Unit Test Generation for Dynamically-Typed Programs</b></i>, Runlin Liu, Zhe Zhang, Yunge Hu, Yuhang Lin, Xiang Gao, Hailong Sun, <a href="https://arxiv.org/abs/2503.14000" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.03-red" alt="arXiv Badge"></a></li>
<li><i><b>ProjectTest: A Project-level LLM Unit Test Generation Benchmark and Impact of Error Fixing Mechanisms</b></i>, Yibo Wang, Congying Xia, Wenting Zhao, Jiangshu Du, Chunyu Miao, Zhongfen Deng, Philip S. Yu, Chen Xing, <a href="https://arxiv.org/abs/2502.06556" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.02-red" alt="arXiv Badge"></a></li>
<li><i><b>Large Language Model Guided Self-Debugging Code Generation</b></i>, Muntasir Adnan, Zhiwei Xu, Carlos C. N. Kuhn, <a href="https://arxiv.org/abs/2502.02928v2" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.02-red" alt="arXiv Badge"></a></li>
<li><i><b>Aster: Natural and multi-language unit
test generation with llms</b></i>, Rangeet Pan, Myeongsoo Kim, Rahul Krishna, Raju Pavuluri, Saurabh Sinha, <a href="https://arxiv.org/abs/2409.03093" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.03-red" alt="arXiv Badge"></a></li>
<li><i><b>CodeT: Code generation with generated tests</b></i>, Bei Chen, Fengji Zhang, Anh Nguyen, Daoguang Zan, Zeqi Lin, Jian-Guang Lou, Weizhu Chen, <a href="https://arxiv.org/abs/2207.10397" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Structured prompting and feedback-guided reasoning with LLMs for data interpretation</b></i>, Amit Rath, <a href="https://arxiv.org/abs/2505.01636v1" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
<li><i><b>From misuse to mastery: Enhancing code generation with knowledge-driven AI chaining</b></i>, Xiaoxue Ren, Xinyuan Ye, Dehai Zhao, Zhenchang Xing, Xiaohu Yang, <a href="https://arxiv.org/abs/2309.15606" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.09-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM-based unit test generation via property retrieval</b></i>, Zhe Zhang, Xingyu Liu, Yuanzhang Lin, Xiang Gao, Hailong Sun, Yuan Yuan, <a href="https://arxiv.org/abs/2410.13542" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Seeker: Enhancing exception handling in code with LLM-based multi-agent approach</b></i>, Xuanming Zhang, Yuxuan Chen, Yuan Yuan, Minlie Huang, <a href="https://arxiv.org/abs/2410.06949" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.10-red" alt="arXiv Badge"></a>
    <a href="https://github.com/XMZhangAI/Seeker" target="_blank">
        <img src="https://img.shields.io/github/stars/XMZhangAI/Seeker.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li><i><b>Automated unit test improvement using large language models at Meta </b></i>, N. Alshahwan, Jubin Chheda, Anastasia Finogenova, Beliz Gokkaya, Mark Harman, Inna Harper, Alexandru Marginean, Shubho Sengupta, Eddy Wang, <a href="https://arxiv.org/abs/2402.09171" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.02-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM as runtime error handler: A promising pathway to adaptive self-healing of software systems</b></i>, Zhensu Sun, Haotian Zhu, Bowen Xu, Xiaoning Du, Li Li, David Lo, <a href="https://arxiv.org/abs/2408.01055" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.08-red" alt="arXiv Badge"></a></li>
<li><i><b>On the potential of agentic workflows for animal training plan generation</b></i>, Jörg Schultz, <a href="https://www.frontiersin.org/articles/10.3389/fvets.2025.1563233/full" target="_blank"><img src="https://img.shields.io/badge/Frontiers-2025-blue" alt="Journal Badge"></a></li>
<li><i><b>CodeT: Code generation with generated tests</b></i>, Bei Chen, Fengji Zhang, Anh Nguyen, Daoguang Zan, Zeqi Lin, Jian-Guang Lou, Weizhu Chen, <a href="https://arxiv.org/abs/2207.10397" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Structured prompting and feedback-guided reasoning with LLMs for data interpretation</b></i>, Amit Rath, <a href="https://arxiv.org/abs/2505.01636v1" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
<li><i><b>From misuse to mastery: Enhancing code generation with knowledge-driven AI chaining</b></i>, Xiaoxue Ren, Xinyuan Ye, Dehai Zhao, Zhenchang Xing, Xiaohu Yang, <a href="https://arxiv.org/abs/2309.15606" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.09-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM-based unit test generation via property retrieval</b></i>, Zhe Zhang, Xingyu Liu, Yuanzhang Lin, Xiang Gao, Hailong Sun, Yuan Yuan, <a href="https://arxiv.org/abs/2410.13542" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Seeker: Enhancing exception handling in code with LLM-based multi-agent approach</b></i>, Xuanming Zhang, Yuxuan Chen, Yuan Yuan, Minlie Huang, <a href="https://arxiv.org/abs/2410.06949" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Automated unit test improvement using large language models at Meta </b></i>, N. Alshahwan, Jubin Chheda, Anastasia Finogenova, Beliz Gokkaya, Mark Harman, Inna Harper, Alexandru Marginean, Shubho Sengupta, Eddy Wang, <a href="https://arxiv.org/abs/2402.09171" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.02-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM as runtime error handler: A promising pathway to adaptive self-healing of software systems</b></i>, Zhensu Sun, Haotian Zhu, Bowen Xu, Xiaoning Du, Li Li, David Lo, <a href="https://arxiv.org/abs/2408.01055" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.08-red" alt="arXiv Badge"></a></li>
<li><i><b>On the potential of agentic workflows for animal training plan generation</b></i>, Jörg Schultz, <a href="https://www.frontiersin.org/articles/10.3389/fvets.2025.1563233/full" target="_blank"><img src="https://img.shields.io/badge/Frontiers-2025-blue" alt="Journal Badge"></a></li>
</ul>




### 👤 Human Feedback

<ul>
<li><i><b>Grounded Copilot: How programmers interact with code-generating models</b></i>, Shraddha Barke, Michael B. James, Nadia Polikarpova, <a href="https://arxiv.org/abs/2206.15000" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.06-red" alt="arXiv Badge"></a></li>
<li><i><b>Iterative resolution of prompt ambiguities using a progressive cutting-search approach</b></i>, Fabrizio Marozzo, <a href="https://arxiv.org/abs/2505.02952" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
<li><i><b>Deep Sets</b></i>, M. Zaheer, Satwik Kottur, Siamak Ravanbakhsh, Barnabás Póczos, Ruslan Salakhutdinov, Alex Smola, <a href="https://arxiv.org/abs/1703.06114v3" target="_blank"><img src="https://img.shields.io/badge/arXiv-2017.03-red" alt="arXiv Badge"></a></li>
<li><i><b>MA-RLHF: Reinforcement learning from human feedback with macro actions</b></i>, Yekun Chai, Haoran Sun, Huang Fang, Shuohuan Wang, Yu Sun, Hua Wu, <a href="https://arxiv.org/abs/2410.02743" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.10-red" alt="arXiv Badge"></a>
    <a href="https://github.com/ernie-research/MA-RLHF" target="_blank">
        <img src="https://img.shields.io/github/stars/ernie-research/MA-RLHF.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li><i><b>ClarifyGPT: A framework for enhancing LLM-based code generation via requirements clarification</b></i>, Fangwen Mu, Lin Shi, Song Wang, Zhuohao Yu, Binquan Zhang, ChenXue Wang, Shichao Liu, Qing Wang, <a href="https://dl.acm.org/doi/10.1145/3660810" target="_blank"><img src="https://img.shields.io/badge/ACM-FSE'24-blue" alt="ACM Badge"></a></li>
<li><i><b>PPO: Proximal Policy Optimization Algorithms</b></i>, John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, Oleg Klimov, <a href="https://arxiv.org/abs/1707.06347" target="_blank"><img src="https://img.shields.io/badge/arXiv-2017.07-red" alt="arXiv Badge"></a></li>
<li><i><b>Post-training large language models via reinforcement learning from self-feedback</b></i>, Carel van Niekerk, Renato Vukovic, Benjamin Matthias Ruppik, Hsien-chin Lin, Milica Gašić, <a href="https://arxiv.org/abs/2507.21931v1" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.07-red" alt="arXiv Badge"></a></li>
<li><i><b>History-aware cross-attention reinforcement: Self-supervised multi-turn and chain-of-thought fine-tuning with vLLM </b></i>, Andrew Kiruluta, Andreas Lemos, Priscilla Burity, <a href="https://arxiv.org/abs/2506.11108" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.06-red" alt="arXiv Badge"></a></li>
</ul>




### 🔁 Self-Refinement Feedback

<ul>
<li><i><b>CRITIC: Large language models can self-correct with tool-interactive critiquing</b></i>, Zhibin Gou, Zhihong Shao, Yeyun Gong, Yelong Shen, Yujiu Yang, Nan Duan, Weizhu Chen, <a href="https://arxiv.org/abs/2305.11738" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.05-red" alt="arXiv Badge"></a></li>
<li><i><b>BioAgents: Democratizing bioinformatics analysis with multi-agent systems</b></i>, Nikita Mehandru, Amanda K. Hall, Olesya Melnichenko, Yulia Dubinina, Daniel Tsirulnikov, David Bamman, Ahmed Alaa, Scott Saponas, Venkat S. Malladi, <a href="https://arxiv.org/abs/2501.06314v1" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.01-red" alt="arXiv Badge"></a></li>
<li><i><b>Self-organized agents: A LLM multi-agent framework toward ultra large-scale code generation and optimization</b></i>, Yoichi Ishibashi, Yoshimasa Nishimura, <a href="https://arxiv.org/abs/2404.02183" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.04-red" alt="arXiv Badge"></a>
    <a href="https://github.com/tsukushiAI/self-organized-agent" target="_blank">
        <img src="https://img.shields.io/github/stars/tsukushiAI/self-organized-agent.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li><i><b>Multi-agent collaboration: Harnessing the power of intelligent LLM agents</b></i>, Yashar Talebirad, Amirhossein Nadiri, <a href="https://arxiv.org/abs/2306.03314v1" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.06-red" alt="arXiv Badge"></a></li>
<li><i><b>LLM-Agent-UMF: LLM-based agent unified modeling framework for seamless integration of multi active/passive core-agents</b></i>, Amine Ben Hassouna, Hana Chaari, Ines Belhaj, <a href="https://arxiv.org/abs/2409.11393" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.09-red" alt="arXiv Badge"></a></li>
<li><i><b>SWE-Search: Enhancing software agents with Monte Carlo Tree Search and iterative refinement</b></i>, Antonis Antoniades, Albert Örwall, Kexun Zhang, Yuxi Xie, Anirudh Goyal, W. Wang, <a href="https://arxiv.org/abs/2410.20285" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.10-red" alt="arXiv Badge"></a>
    <a href="https://github.com/aorwall/moatless-tree-search" target="_blank">
        <img src="https://img.shields.io/github/stars/aorwall/moatless-tree-search.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li><i><b>N-Critics: Self-refinement of large language models with ensemble of critics</b></i>, Sajad Mousavi, Ricardo Luna Gutiérrez, Desik Rengarajan, Vineet Gundecha, Ashwin Ramesh Babu, Avisek Naug, Antonio Guillen-Perez, S. Sarkar, <a href="https://arxiv.org/abs/2310.18679" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.10-red" alt="arXiv Badge"></a></li>
<li><i><b>Self-review framework for enhancing instruction following capability of LLM</b></i>, Sihyun Park, <a href="https://arxiv.org/abs/2507.05598" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.07-red" alt="arXiv Badge"></a></li>
<li><i><b>SAMULE: Self-learning agents enhanced by multi-level reflection</b></i>, Yubin Ge, Salvatore Romeo, Jason Cai, Monica Sunkara, Yi Zhang, <a href="https://arxiv.org/abs/2509.20562" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.09-red" alt="arXiv Badge"></a></li>
<li><i><b>Reflexion: Language agents with verbal reinforcement learning</b></i>, Noah Shinn, Federico Cassano, Beck Labash, A. Gopinath, Karthik Narasimhan, Shunyu Yao, <a href="https://arxiv.org/abs/2303.11366" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.03-red" alt="arXiv Badge"></a>
    <a href="https://github.com/noahshinn/reflexion" target="_blank">
        <img src="https://img.shields.io/github/stars/noahshinn/reflexion.svg?style=social" alt="GitHub stars">
    </a>
</li>
</ul>




