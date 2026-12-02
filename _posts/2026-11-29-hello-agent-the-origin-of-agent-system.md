---
title: '1. Hello Agent: The origin of Agent System'
date: 2026-11-29
permalink: /posts/2026/11/hello-agent-the-origin-of-agent-system/
excerpt: 'The origin of Agent Systems: from classical AI agents to modern LLM-powered autonomous agents.'
tags:
  - agent-series
  - llm-agent
---

## Introduction

## Classical Concept of Agents

If we look at the more lingustic side of "agents", the word **Agent** from Latin, meaning that who acts. And this term also entered English in the 15th centry. In AI, the first index use of it is in this specific [IJCAI paper from 1973](https://eighty-twenty.org/2016/10/12/actor-formalism), where Hewitt and Bishop and Steiger talk about this architecture called the **ACTOR** algorithm, where each actor is an active agent that wait for a message and then does waht the message tells them to do. So the idea of software entities that act on their own is older than most people can think about. And then I think a few years after that, [the contract net protocol](https://doi.org/10.1109/TC.1980.1675516) actually talks about how agents diving tasks with each other and then negotiating tasks. This trend actually continues. In Marvin Misky's Society of Mind, it actually talks about how a group of subagents actually work together to get something done. And if you reflect on this, this is actually the earlier idea of multi-agent orchestration. I think the history continues. Around the 1990s, we actually see more and more emergence of software systems that serve as agents, from [Pattie's Designing autonomous agent](#references) to later people talk about agentized [autonomy, social ability, reactivity, proacctivity](https://doi.org/10.1017/S0269888900008122), trying to define agents in different ways. The most familiar definition to many of us ia actually from [Russell and Norvig](https://aima.cs.berkeley.edu/), which defines agents as anything that perceive through sensors and acts through actuatos here. We now enter a different stage, which we call reinforcemnet learning era here.

![Agent-environment loop (Sutton and Barto, 1998)](/images/posts/agent-01-rl-loop.jpg)

## From Language Models to LLM Agents

## Core Components of an Agent System

## Summary

## References

* Hewitt, C., Bishop, P., & Steiger, R. (1973). *A Universal Modular ACTOR Formalism for Artificial Intelligence*. Proceedings of the 3rd International Joint Conference on Artificial Intelligence (IJCAI 1973), pp. 235–245. [Paper](https://eighty-twenty.org/2016/10/12/actor-formalism)
* Smith, R. G. (1980). *The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver*. IEEE Transactions on Computers, C-29(12), pp. 1104–1113. [DOI](https://doi.org/10.1109/TC.1980.1675516)
* Maes, P. (Ed.) (1990). *Designing Autonomous Agents: Theory and Practice from Biology to Engineering and Back*. MIT Press. ISBN: 978-0-262-63135-8.
* Wooldridge, M., & Jennings, N. R. (1995). *Intelligent agents: theory and practice*. The Knowledge Engineering Review, 10(2), pp. 115–152. [DOI](https://doi.org/10.1017/S0269888900008122)
* Russell, S., & Norvig, P. (1995). *Artificial Intelligence: A Modern Approach*. Prentice Hall. [Book Site](https://aima.cs.berkeley.edu/)
