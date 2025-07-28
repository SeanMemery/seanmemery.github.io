---
permalink: /
title: "About"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a third year PhD student in the [NLP CDT](https://web.inf.ed.ac.uk/cdt/natural-language-processing) at the [University of Edinburgh](https://www.ed.ac.uk/). My supervisors are [Professor Kartic Subr](https://homepages.inf.ed.ac.uk/ksubr/) and [Professor Mirella Lapata](https://homepages.inf.ed.ac.uk/mlap/). I work with the post-doc [Kevin Denamganai](https://kevindenamganai.netlify.app/) with funding from ELAI (The Edinburgh Laboratory for Integrated Artificial Intelligence).

Checkout [the project page](https://seanmemery.github.io/cuetip) for my paper CueTip: An Interactive and Explainable Physics-aware Pool Assistant, soon to be at SIGGRAPH 2025!

> ### **Research**
> <span style="font-size:1.25em;">
> I work on improving language models' understanding of physical processes by enhancing their planning and reasoning capabilities in 3D physics environments. My research interests include language models, physics simulation, explainable AI, intuitive physics, causal reasoning, and evolutionary processes.
> </span>
{: .notice--info}

# Latest Work

## [xInv: Explainable Optimization of Inverse Problems](https://arxiv.org/abs/2505.64677)
xInv aims to generate grounded explanations of inverse problems. We focus on two example problems: optimization of a differentiable physics simulation, and the training of a small language model. Our method utilises natural language descriptions of Events (the output of the system during rollouts), Rewards (the optimization objective), and Updates (the changes to the parameters of the system during an optimization step). These are then used to generate explanations of the optimization process.

## [CueTip: An Interactive and Explainable Physics-aware Pool Assistant](https://dl.acm.org/doi/10.1145/3721238.3730742)
CueTip integrates a language model directly into a pool simulation. Our method allows the language model to act as a facilitator between a user and the system, allowing for the user to ask questions and receive explanations about the game and suggested shots. We train a neural surrogate of traditional pool agents in order to optimize the shot parameters so that the events given by the shot match the events requested by the language model. The events given by the simulator are in natural language, allowing the LM to generate explanations of the physics system that are grounded in real simulation events.


<!-- # Current Projects
I am currently working on extending my previous paper ([SimLM](https://arxiv.org/abs/2312.14215)) to enable LLMs to reason about and perform tasks in 3D space, and in particular to play the game of [pool through simulation](https://github.com/SeanMemery/pooltool-text). Pool is an ideal task that involves deterministic physics events, high level reasoning, and low level quasi intuition based ability. I am developing an evaluation suite in order to rank LLM performance at simple (and eventually more complex) pool tasks and have begun gathering results for a future leaderboard and paper using this metric.

The first ever LLM pool break!
![](images/pool.gif) -->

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