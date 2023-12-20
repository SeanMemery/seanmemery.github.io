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

My research interests are applying Natural Language Processing techniques to Computer Graphics. I'm currently working on the use of Large Language Models to perform tasks in 3D scenes.

# Highlighted Publications
{% for post in site.publications reversed %}
  {% if post.highlighted == true %} 
    {% include archive-single.html %}
  {% endif %}
{% endfor %}