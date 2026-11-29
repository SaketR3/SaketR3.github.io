---
title: "A Geometric Perspective on Stabilizing Value Conflict Resolution"
collection: publications
category: conferences
permalink: /publication/2026-05-01-geometric-value-conflict
excerpt: 'Why does chain-of-thought help LLMs resolve value conflicts that scalar RLHF rewards handle poorly? Using top Hessian eigenvalues, we show scalar-reward RLHF lands in sharp, cliff-like minima, while SFT and CoT flatten the sharpest direction by ~66%. An annealing-inspired CoT lowers the top eigenvalue by 70% vs. RLHF and improves moral-reasoning accuracy by up to +15%.'
date: 2026-05-01
venue: 'AACL 2026 (Main)'
paperurl: 'https://aclanthology.org/2026.aacl-long.260/'
citation: '<b>Saket Reddy</b> and Andy Liu. (2026). &quot;A Geometric Perspective on Stabilizing Value Conflict Resolution.&quot; <i>Proceedings of AACL (Main)</i>.'
---

Work done through SPAR (Supervised Program for Alignment Research), mentored by Andy Liu.

* Characterized RLHF-, SFT-, and CoT-trained models via their top Hessian eigenvalues, showing that scalar-reward RLHF lands in **sharp, cliff-like minima**, and that SFT and CoT correlate with **flattening the sharpest direction by ~66%**.
* Designed an **annealing-inspired CoT** that lowers the top Hessian eigenvalue by **70% vs. RLHF** and 10% vs. standard CoT, and raises moral-reasoning accuracy by **up to +15%** over standard CoT across Qwen 3.5 and Llama 3.2 1B.
