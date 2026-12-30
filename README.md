# On the Design of the MPA Coding Assistant

## Introduction

This repository contains examples of the Code Analysis and the Code Synthesis agents that complement the paper: 

**" On the Design of the MPA Coding Assistant for Developing Control and Automation Applications for Industrial Processes"**

*Abstract*

MPA is a system for developing and running control and automation applications for industrial processes. MPA has been in use at several industrial installations of Petrobras, the Brazilian energy company, for some time. This paper covers the design of the MPA Coding Assistant, an umbrella term for a collection of LLM-based agents and tools that help users develop, deploy, and maintain MPA applications. It first discusses the MPA Coding Assistant's general architecture. Then, it focuses on the Code Analysis and the Code Synthesis agents. The main contribution of the paper is to show how to implement these agents using current LLM technology, particularly Agent frameworks and coding harnesses. The paper also describes experiments that demonstrate the capabilities of the Code
Analysis Agent and that assess the performance of the Code Synthesis Agent.

## Repository Structure

### Paper
The paper is available at: 

[`MPA-coding-assistant.pdf`](MPA-coding-assistant.pdf)

### Examples of the Code Analysis Agent
This folder contains examples of the capabilities of the Code Analysis Agent and a presentation explaining the examples, available at:

[`Examples-Code-Synthesis/Code-Synthesis.pdf`](Examples-Code-Analysis/Code-Analysis.pdf)

### Examples of the Code Synthesis Agent
This folder contains examples of the capabilities of the Code Synthesis Agent.

- MyHouse: folder with the complete MyHouse example used in the paper.
  
  - A presentation explaining the example:
    [`Examples-Code-Synthesis/MyHouse/Presentation.pdf`](Examples-Code-Synthesis/MyHouse/Presentation.pdf)
 
  - The task description (after optimization by Claude Code):
     [`Examples-Code-Synthesis/MyHouse/TASK.md`](Examples-Code-Synthesis/MyHouse/TASK.md)
     
  - The Claude Code execution log:
    [`Examples-Code-Synthesis/MyHouse/Claude-Code-Execution.pdf`](Examples-Code-Synthesis/MyHouse/Claude-Code-Execution.pdf)
 
  - The description of the code folder:
    [`Examples-Code-Synthesis/MyHouse/README.md`](Examples-Code-Synthesis/MyHouse/README.md)
 
  - The complete code folder:
     [`Examples-Code-Synthesis/MyHouse/MPA-Application.zip`](Examples-Code-Synthesis/MyHouse/MPA-Application.zip)  

