---
permalink: /
title: "About"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am second year PhD student in the [NLP CDT](https://web.inf.ed.ac.uk/cdt/natural-language-processing) at the [University of Edinburgh](https://www.ed.ac.uk/). My supervisors are [Professor Kartic Subr](https://homepages.inf.ed.ac.uk/ksubr/) and [Professor Mirella Lapata](https://homepages.inf.ed.ac.uk/mlap/). I work with the post-doc [Kevin Denamganai](https://kevindenamganai.netlify.app/) with funding from the [NLP Centre for Doctoral Training](https://testgow.epsrc.ukri.org/NGBOViewGrant.aspx?GrantRef=EP/S022481/1) and ELAI (The Edinburgh Laboratory for Integrated Artificial Intelligence).

> **Note:**  
> This page is under construction. More information will be added soon.
{: .notice--info}

I work on improving language models understanding of physical processes by improving their planning and reasoning capabilities in 3D physics environments. My research interests are: language models, physics simulation, intuitive physics, causal reasoning, and evolutionary processes.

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