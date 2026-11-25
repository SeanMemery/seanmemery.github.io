---
permalink: /
title: "About"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a final year PhD student in the [NLP CDT](https://web.inf.ed.ac.uk/cdt/natural-language-processing) at the [University of Edinburgh](https://www.ed.ac.uk/). My supervisors are [Professor Kartic Subr](https://homepages.inf.ed.ac.uk/ksubr/) and [Professor Mirella Lapata](https://homepages.inf.ed.ac.uk/mlap/). I work with the post-doc [Kevin Denamganai](https://kevindenamganai.netlify.app/) with funding from ELAI (The Edinburgh Laboratory for Integrated Artificial Intelligence).

> ### Research
> I work on improving language models' understanding of complex physical systems, with a particular focus on explainability and causal reasoning in 3D simulation environments. My recent work studies how human-interpretable patterns can be learned from simulation traces and used as structured representations of physical behaviour, enabling language models to reason more effectively about dynamics, outcomes, and interventions. My broader research interests include language models, physics simulation, explainable AI, causal modelling, physical reasoning, and neuro-symbolic methods.
{: .notice--info}

# Latest Work

## [Discovering High Level Patterns from Simulation Traces](https://arxiv.org/abs/2602.10009)
### [Project page](https://seanmemery.github.io/physics-pattern-learning)
### Venue: SIGGRAPH Asia 2026
This work investigates how high-level, human-interpretable patterns can be automatically discovered from simulation traces using LLM-based evolutionary programming. Rather than relying only on low-level state trajectories, the method learns structured descriptions of meaningful physical behaviours, providing a semantic interface between simulation data and language models. This improves the ability of language models to understand complex environments and supports more explainable and causally informative reasoning about physical systems.

## [CueTip: An Interactive and Explainable Physics-aware Pool Assistant](https://dl.acm.org/doi/10.1145/3721238.3730742)
### [Project page](https://seanmemery.github.io/cuetip)
### Venue: SIGGRAPH 2025
CueTip integrates a language model directly into a pool simulation. Our method allows the language model to act as a facilitator between a user and the system, allowing for the user to ask questions and receive explanations about the game and suggested shots. We train a neural surrogate of traditional pool agents in order to optimize the shot parameters so that the events given by the shot match the events requested by the language model. The events given by the simulator are in natural language, allowing the LM to generate explanations of the physics system that are grounded in real simulation events.

## [xInv: Explainable Optimization of Inverse Problems](https://arxiv.org/abs/2505.64677)
xInv aims to generate grounded explanations of inverse problems. We focus on two example problems: optimization of a differentiable physics simulation, and the training of a small language model. Our method utilises natural language descriptions of Events (the output of the system during rollouts), Rewards (the optimization objective), and Updates (the changes to the parameters of the system during an optimization step). These are then used to generate explanations of the optimization process.

# Highlighted Publications
{% for post in site.publications reversed %}
  {% if post.highlighted == true %} 
    {% include archive-single.html %}
  {% endif %}
{% endfor %}

# Talks
{% for post in site.talks reversed %}
  **{{ post.title }}**

  *{{ post.date | date: "%B %d, %Y" }}*, {{ post.venue }}
{% endfor %}
