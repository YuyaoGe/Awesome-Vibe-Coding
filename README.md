# Awesome Vibe Coding

<div align="center">
  <img src="cover.png" alt="Awesome Vibe Coding Cover" width="800"/>
</div>


[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
<!-- [![Paper](https://img.shields.io/badge/Paper-Published-green.svg)]() -->


<!-- > 📄 **Our comprehensive survey paper on Vibe Coding is now published!** Check out our latest academic insights and theoretical foundations. -->

A comprehensive survey and collection of resources on **Vibe Coding with Large Language Models** - the paradigm shift from code generation assistance to autonomous coding agents enabling outcome-oriented development.

---

## 🎯 Abstract

The advancement of large language models (LLMs) has catalyzed a paradigm shift from code generation assistance to autonomous Coding Agents, enabling a novel development methodology termed "Vibe Coding" where developers validate AI-generated implementations through outcome observation rather than line-by-line code comprehension. 

We introduce Vibe Coding as a formal discipline, formalizing it through a Constrained Markov Decision Process that captures the dynamic triadic relationship among human developers, software projects, and coding agents.
Building upon this formalization, we synthesize existing practices into five distinct development models: Unconstrained Automation, Iterative Conversational Collaboration, Planning-Driven, Test-Driven, and Context-Enhanced Models, providing the first comprehensive taxonomy in this domain. 

Our work provides the first comprehensive and systematic review of Vibe Coding with large language models, establishing both theoretical foundations and practical frameworks for this transformative development approach. Through systematic analysis of 1000+ research papers, we survey the entire Vibe Coding ecosystem, examining critical infrastructure components including LLM architectures for code, coding agent capabilities, development environments, and feedback mechanisms. 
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

<ul>
    <li><i><b>Competition-level code generation with AlphaCode</b></i>, Li et al., <a href="https://arxiv.org/abs/2203.07814" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.02-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>CodeGen: An open large language model for code with multi-turn program synthesis</b></i>, Nijkamp et al., <a href="https://arxiv.org/abs/2203.13474" target="_blank"><img src="https://img.shields.io/badge/arXiv-2022.03-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>SantaCoder: don't reach for the stars!</b></i>, Allal et al., <a href="https://arxiv.org/abs/2301.03988" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.01-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>StarCoder: may the source be with you!</b></i>, Li et al., <a href="https://arxiv.org/abs/2305.06161" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.05-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>CodeT5+: Open code large language models for code understanding and generation</b></i>, Wang et al., <a href="https://arxiv.org/abs/2305.07922" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.05-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>WizardCoder: Empowering code large language models with evol-instruct</b></i>, Luo et al., <a href="https://arxiv.org/abs/2306.08568" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.06-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>CodeGemma: Open code models based on Gemma</b></i>, CodeGemma Team et al., <a href="https://arxiv.org/abs/2406.11409" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.06-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>Code Llama: Open foundation models for code</b></i>, Roziere et al., <a href="https://arxiv.org/abs/2308.12950" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.08-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>Magicoder: Empowering code generation with OSS-Instruct</b></i>, Wei et al., <a href="https://arxiv.org/abs/2312.02120" target="_blank"><img src="https://img.shields.io/badge/arXiv-2023.12-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>DeepSeek-Coder: When the Large Language Model Meets Programming--The Rise of Code Intelligence</b></i>, Guo et al., <a href="https://arxiv.org/abs/2401.14196" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.01-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>StarCoder 2 and the Stack v2: The next generation</b></i>, Lozhkov et al., <a href="https://arxiv.org/abs/2402.19173" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.02-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>DeepSeek-Coder-V2: Breaking the barrier of closed-source models in code intelligence</b></i>, Zhu et al., <a href="https://arxiv.org/abs/2406.11931" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.06-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>Qwen2.5-Coder Technical Report</b></i>, Hui et al., <a href="https://arxiv.org/abs/2409.12186" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.09-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>OpenCoder: The Open Cookbook for Top-Tier Code Large Language Models</b></i>, Huang et al., <a href="https://arxiv.org/abs/2411.04905" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.11-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>Codestral 25.01</b></i>, Mistral AI, <a href="https://mistral.ai/news/codestral/" target="_blank"><img src="https://img.shields.io/badge/Blog-2025.01-blue" alt="Blog Badge"></a></li>
    
    <li><i><b>Code-R1: Reproducing R1 for Code with Reliable Rewards</b></i>, Liu and Zhang, <a href="https://github.com/ganler/code-r1" target="_blank"><img src="https://img.shields.io/badge/GitHub-2025.05-green" alt="GitHub Badge"></a></li>
    
    <li><i><b>Qwen3 Technical Report</b></i>, Qwen Team, <a href="https://arxiv.org/abs/2505.09388" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.05-red" alt="arXiv Badge"></a></li>
    
    <li><i><b>CWM: An Open-Weights LLM for Research on Code Generation with World Models</b></i>, Meta FAIR CodeGen Team, <a href="https://arxiv.org/abs/2510.02387" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.09-red" alt="arXiv Badge"></a></li>
</ul>

---

## 🤖 LLM-based Coding Agent

### 🎯 Decomposition and Planning Capability
### 💾 Memory Mechanism
### ⚡ Action Execution
### 🔍 Reflection: Iteration, Validation, and Debugging
### 🤝 Agent Collaboration
## 🛠️ Development Environment of Coding Agent
### 🔒 Isolated Execution Runtime Environment
### 💻 Interactive Development Interface Environment
### 🌐 Distributed Orchestration Platform Environment
## 🔄 Feedback Mechanisms
### ⚙️ Compiler Feedback
### 🏃 Execution Feedback
### 👤 Human Feedback
### 🔁 Self-Refinement Feedback