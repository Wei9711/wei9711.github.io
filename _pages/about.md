---
layout: home
permalink: /
title: "Wei Duan"
excerpt: "Postdoctoral researcher working on graph-based multi-agent reinforcement learning and graph neural networks."
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section class="profile-hero" aria-labelledby="profile-title">
  <div class="profile-hero__content">
    <p class="eyebrow">Postdoctoral Researcher · Artificial Intelligence</p>
    <h1 id="profile-title" itemprop="name">Wei Duan</h1>
    <p class="profile-hero__lead" itemprop="description">
      I develop graph-based learning methods that help intelligent agents decide
      <strong>who to coordinate with, what to communicate, and how to adapt</strong>
      in dynamic multi-agent systems.
    </p>
    <p class="profile-hero__affiliation">
      Australian Artificial Intelligence Institute (AAII)<br>
      University of Technology Sydney
    </p>
    <div class="profile-actions" aria-label="Profile links">
      <a class="profile-button profile-button--primary" href="mailto:wei.duan@uts.edu.au">Email me</a>
      <a class="profile-button" href="https://scholar.google.com/citations?user=Vtef9-gAAAAJ&amp;hl=en">Google Scholar</a>
      <a class="profile-button" href="https://github.com/Wei9711">GitHub</a>
      <a class="profile-button" href="{{ '/cv/' | relative_url }}">CV</a>
    </div>
  </div>
  <div class="profile-hero__portrait">
    <div class="portrait-frame">
      <img src="{{ '/images/Wei Duan_Photo_Sqr.jpg' | relative_url }}" alt="Portrait of Wei Duan" width="360" height="360" itemprop="image">
    </div>
    <div class="focus-note">
      <span class="focus-note__label">Current focus</span>
      <span>Structured intelligence for scalable, communication-efficient MARL</span>
    </div>
  </div>
</section>

<section class="home-section" id="research" aria-labelledby="research-title">
  <div class="section-heading">
    <div>
      <p class="eyebrow">Research</p>
      <h2 id="research-title">Learning the structure of cooperation</h2>
    </div>
    <p>My research sits at the intersection of multi-agent reinforcement learning, graph representation learning, and uncertainty-aware communication.</p>
  </div>

  <div class="research-grid">
    <article class="research-card">
      <span class="research-card__number">01</span>
      <h3>Adaptive coordination graphs</h3>
      <p>Learning sparse, temporal, and group-aware interaction structures rather than assuming a fixed communication graph.</p>
      <p class="research-card__tags">Dynamic graphs · Temporal dependencies · Group structure</p>
    </article>
    <article class="research-card">
      <span class="research-card__number">02</span>
      <h3>Efficient multi-agent communication</h3>
      <p>Controlling both communication topology and message content under realistic bandwidth and decentralization constraints.</p>
      <p class="research-card__tags">Information bottlenecks · Networked MARL · Scalability</p>
    </article>
    <article class="research-card">
      <span class="research-card__number">03</span>
      <h3>Expressive graph learning</h3>
      <p>Using diverse negative information to improve message-passing GNNs and mitigate over-smoothing and over-squashing.</p>
      <p class="research-card__tags">GNNs · DPP sampling · Graph topology</p>
    </article>
  </div>
</section>

<section class="home-section" id="selected-work" aria-labelledby="selected-work-title">
  <div class="section-heading section-heading--compact">
    <div>
      <p class="eyebrow">Selected work</p>
      <h2 id="selected-work-title">Recent publications</h2>
    </div>
    <a class="section-link" href="{{ '/publications/' | relative_url }}">View all publications <span aria-hidden="true">→</span></a>
  </div>

  <div class="selected-work-list">
    <article class="selected-work">
      <div class="selected-work__venue"><span>AAMAS</span><strong>2026</strong></div>
      <div>
        <h3><a href="{{ '/publication/2026-05-01-bandwidth-constrained-variational-message-encoding' | relative_url }}">Bandwidth-constrained Variational Message Encoding for Cooperative MARL</a></h3>
        <p>Principled message compression that preserves coordination performance while using substantially fewer message dimensions.</p>
      </div>
    </article>
    <article class="selected-work">
      <div class="selected-work__venue"><span>NeurIPS</span><strong>2025</strong></div>
      <div>
        <h3><a href="{{ '/publication/2025-12-01-bayesian-ego-graph-inference' | relative_url }}">Bayesian Ego-graph Inference for Networked MARL</a></h3>
        <p>Decentralized, uncertainty-aware graph inference for scalable coordination over physical networks.</p>
      </div>
    </article>
    <article class="selected-work">
      <div class="selected-work__venue"><span>TNNLS</span><strong>2025</strong></div>
      <div>
        <h3><a href="{{ '/publication/2025-08-01-latent-temporal-sparse-coordination-graph' | relative_url }}">Inferring Latent Temporal Sparse Coordination Graph</a></h3>
        <p>Temporal graph inference from agents’ historical observations with sparse, end-to-end coordination.</p>
      </div>
    </article>
    <article class="selected-work">
      <div class="selected-work__venue"><span>IJCAI</span><strong>2024</strong></div>
      <div>
        <h3><a href="{{ '/publication/2024-12-02-group-aware-coordination-graph' | relative_url }}">Group-Aware Coordination Graph for MARL</a></h3>
        <p>Jointly models agent-pair relations and higher-order behavioural groups for cooperative decision-making.</p>
      </div>
    </article>
  </div>
</section>

<section class="home-section home-section--split" aria-label="Background and service">
  <div class="profile-panel">
    <p class="eyebrow">Background</p>
    <h2>Education</h2>
    <ol class="timeline">
      <li><span>2022–2026</span><strong>Ph.D. in Computer Science</strong><small>University of Technology Sydney</small></li>
      <li><span>2020–2022</span><strong>M.S. in Computer Science</strong><small>University of Technology Sydney</small></li>
      <li><span>2016–2020</span><strong>B.S. in Computer Science</strong><small>Tongji University</small></li>
    </ol>
  </div>
  <div class="profile-panel profile-panel--accent">
    <p class="eyebrow">Academic service</p>
    <h2>Community</h2>
    <p>I contribute as a reviewer across leading machine-learning conferences and journals, including NeurIPS, AAAI, IJCAI, IEEE TPAMI, IEEE TNNLS, IEEE TCYB, and TMLR.</p>
    <a class="section-link" href="{{ '/cv/' | relative_url }}">See full academic profile <span aria-hidden="true">→</span></a>
  </div>
</section>
