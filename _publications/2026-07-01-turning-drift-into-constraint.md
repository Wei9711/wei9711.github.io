---
title: "Turning Drift into Constraint: Robust Reasoning Alignment in Non-Stationary Multi-Stream Environments"
authors: "Xiaoyu Yang, En Yu, **Wei Duan**, Jie Lu"
collection: publications
category: conferences
permalink: /publication/2026-07-01-turning-drift-into-constraint
excerpt: 'We propose Autonomous Preference Optimization (APO), which treats disagreement among evolving source-model reasoning streams as dynamic negative constraints for robust, label-free reasoning alignment.'
date: 2026-07-01
venue: 'ICML 2026'
venue_full: "Forty-Third International Conference on Machine Learning (ICML 2026)"
paperurl: 'https://icml.cc/virtual/2026/poster/62120'
code: 'https://github.com/XiaoyuYoung/APO'
---

Reasoning alignment from multiple multimodal large language models becomes difficult when the source models' reasoning distributions evolve and conflict. We formulate this multi-source alignment problem as constraint satisfaction under concept drift and introduce **Autonomous Preference Optimization (APO)**.

APO first uses supervised bootstrapping to project a target model into the combined capability space of its source models. It then treats consensus reasoning as preferred behaviour and repurposes drifting trajectories as negative constraints through a multi-negative Plackett–Luce objective. Experiments on chest X-ray interpretation demonstrate robust reasoning alignment, while the accompanying CXR-MAX benchmark provides 170,982 reasoning trajectories from seven multimodal large language models.
