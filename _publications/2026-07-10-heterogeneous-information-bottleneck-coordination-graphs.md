---
title: "Heterogeneous Information-Bottleneck Coordination Graphs for Multi-Agent Reinforcement Learning"
authors: "**Wei Duan**, Junyu Xuan, En Yu, Xiaoyu Yang, Jie Lu"
collection: publications
category: manuscripts
permalink: /publication/2026-07-10-heterogeneous-information-bottleneck-coordination-graphs
excerpt: 'We propose HIBCG, a group-aware information-bottleneck framework that jointly learns which coordination edges should exist and how much task-relevant information each edge should carry.'
date: 2026-07-10
venue: 'arXiv preprint'
venue_full: "arXiv preprint arXiv:2605.17393 (2026)"
paperurl: 'https://arxiv.org/abs/2605.17393'
code: 'https://github.com/Wei9711/HIBCG'
---

Coordination-graph methods typically learn sparse interaction structures using heuristic criteria, without a principled mechanism for determining both edge existence and communication capacity. We introduce **Heterogeneous Information-Bottleneck Coordination Graphs (HIBCG)**, a group-aware framework that applies the graph information bottleneck to both topology learning and message compression.

HIBCG constructs a group-aligned block-diagonal prior that provides a closed-form criterion for retaining edges at different densities across group blocks. It then controls per-agent feature bandwidth on the learned topology so that agents exchange only task-relevant information. The theoretical analysis shows that the group-aligned prior tightens the variational bound, enables block-wise edge control, and yields a water-filling interpretation of heterogeneous capacity allocation.
