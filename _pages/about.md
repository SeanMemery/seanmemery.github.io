---
permalink: /
title: "About"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a PhD student in the [NLP CDT](https://web.inf.ed.ac.uk/cdt/natural-language-processing) at the [University of Edinburgh](https://www.ed.ac.uk/). My supervisors are [Professor Kartic Subr](https://homepages.inf.ed.ac.uk/ksubr/) and [Professor Mirella Lapata](https://homepages.inf.ed.ac.uk/mlap/). 

Within the NLP CDT of the University of Edinburgh I work on integrating generative AI, particularly large language models, into computer graphics systems to generate content, interact with users, and perform reasoning/actions in 3D space.

# Current Projects
I am currently working on extending my previous paper ([SimLM](https://arxiv.org/abs/2312.14215)) to enable LLMs to reason about and perform tasks in 3D space, and in particular to play the game of [pool through simulation](https://github.com/SeanMemery/pooltool-text). Pool is an ideal task that involves deterministic physics events, high level reasoning, and low level quasi intuition based ability. I am developing an evaluation suite in order to rank LLM performance at simple (and eventually more complex) pool tasks and have begun gathering results for a future leaderboard and paper using this metric.

The first ever LLM pool break!
![](images/pool.gif)

# Highlighted Publications
{% for post in site.publications reversed %}
  {% if post.highlighted == true %} 
    {% include archive-single.html %}
  {% endif %}
{% endfor %}

# Talks
{% for post in site.talks reversed %}
  **{{ post.title }}**\n
  *{{ post.date | date: "%B %d, %Y" }}*\n
  {{ post.location }}\n
  {{ post.venue }}
{% endfor %}