---
permalink: /
title: "Wei Duan"
excerpt: "Wei Duan is a Postdoctoral Research Fellow at the University of Technology Sydney studying multi-agent reinforcement learning and graph neural networks."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a **Postdoctoral Research Fellow** at the [Australian Artificial Intelligence Institute](https://www.uts.edu.au/research/centres/australian-artificial-intelligence-institute), [University of Technology Sydney](https://www.uts.edu.au/) (UTS). I received my Ph.D. from UTS under [Prof. Jie Lu](https://profiles.uts.edu.au/Jie.Lu) and [A/Prof Junyu Xuan](https://profiles.uts.edu.au/Junyu.Xuan).

I work on **multi-agent reinforcement learning** and **graph neural networks**, with applications in traffic control and weather forecasting.

## Recent News {#news}

<ul class="profile-news">
  {% for item in site.data.news limit: 5 %}
    <li>
      <time datetime="{{ item.month }}">{{ item.month | append: '-01' | date: '%b %Y' }}</time>
      <div>{{ item.text | markdownify }}</div>
    </li>
  {% endfor %}
</ul>

<div class="research-heading">
  <h2 id="research-interests">Research Interests</h2>
  <a href="{{ '/publications/' | relative_url }}">All publications &rarr;</a>
</div>

{% assign piano = site.publications | where: "url", "/publication/piano" | first %}
<div class="research-areas">
  <section id="graph-based-marl">
    <img src="{{ '/images/research/coordination.webp' | relative_url }}" width="900" height="600" alt="Three traffic signals exchange messages while a fourth acts independently.">
    <h3>Multi-agent coordination</h3>
    <p>Which agents should communicate, and what should they share?</p>
    <div class="research-links">
      <a href="{% link _publications/2025-12-01-bayesian-ego-graph-inference.md %}">BayesG</a>
      <a href="{% link _publications/2026-05-01-bandwidth-constrained-variational-message-encoding.md %}">BVME</a>
      <a href="{% link _publications/2026-07-10-heterogeneous-information-bottleneck-coordination-graphs.md %}">HIBCG</a>
    </div>
  </section>
  <section id="diverse-negative-sampling-in-gnns">
    <img src="{{ '/images/research/sampling.webp' | relative_url }}" width="900" height="600" alt="A central node samples three distant nodes, one from each branch of the graph.">
    <h3>Diverse negative sampling</h3>
    <p>How can sampling distant nodes help a GNN preserve local differences?</p>
    <div class="research-links">
      <a href="{% link _publications/2022-02-22-learning-from-the-dark.md %}">D2GCN</a>
      <a href="{% link _publications/2023-12-01-gcn-diverse-negative-samples.md %}">SDGCN</a>
      <a href="{% link _publications/2024-08-01-layer-diverse-negative-sampling.md %}">LDGCN</a>
    </div>
  </section>
  <section id="graph-neural-odes">
    <img src="{{ '/images/research/forecasting.webp' | relative_url }}" width="900" height="600" alt="A graph connects weather observations near and far from the eye of a storm.">
    <h3>Graph neural ODEs</h3>
    <p>How far should information travel across a graph as a storm develops?</p>
    <div class="research-links">
      <a href="{{ piano.url | relative_url }}">PIANO</a>
      <a href="{{ piano.paperurl }}">Paper</a>
      <a href="{{ piano.code }}">Code</a>
    </div>
  </section>
</div>

## Education

* **Ph.D. in Computer Science**, University of Technology Sydney, 2022–2026
* **M.S. in Computer Science**, University of Technology Sydney, 2020–2022
* **B.S. in Computer Science**, Tongji University, 2016–2020
