---
title: "Follow the Gradient: Tracing Safety Degradation Back to Data"
collection: publications
category: workshops
permalink: /publication/2026-10-01-follow-the-gradient
excerpt: 'Popular SFT data that looks harmless can degrade safety. We introduce <b>SimpleLoRIF</b>, a scalable gradient-attribution method (91.5% faster; ~1M SFT examples embedded in 1 hour on 8 H100s), and <b>SafeTulu</b>, which removes the 20% of Tulu 3 most gradient-aligned with unsafe responses, cutting GCG attack success by up to 22% (relative) across Qwen, Llama, and Olmo while largely preserving capability. [Dataset](https://huggingface.co/datasets/DatologyAI/SafeTulu) &middot; [HF Space](https://huggingface.co/spaces/DatologyAI/SafeTulu-Space)'
date: 2026-10-01
venue: 'NeurIPS ATTRIB & Pre->Post Workshops; under review at ICLR'
paperurl: 'https://arxiv.org/abs/2610.37481'
citation: '<b>Saket Reddy</b>, Amro Abbas, Anshuman Suri, Ari Morcos, David Schwab, and Pratyush Maini. (2026). &quot;Follow the Gradient: Tracing Safety Degradation Back to Data.&quot; <i>NeurIPS ATTRIB, Pre->Post Workshops</i>.'
---

Work done during an AI research internship at DatologyAI, advised by Dr. Pratyush Maini.

* Developed **SimpleLoRIF**, a scalable gradient attribution method with minimal quality loss, achieving a **91.5% speedup** and embedding nearly **one million SFT examples in one hour** on 8 H100s.
* Built **SafeTulu** by removing the 20% of Tulu 3 examples most gradient-aligned with unsafe responses, **cutting GCG attack success rate by up to 22%** (relative) across Qwen, Llama, and Olmo. It outperforms a prior safety judge and a gradient filtering method while largely preserving capability.
* Open-sourced [SafeTulu](https://huggingface.co/datasets/DatologyAI/SafeTulu) and the [SafeTulu HF Space](https://huggingface.co/spaces/DatologyAI/SafeTulu-Space) with gradient embeddings for all Tulu 3 examples, so researchers can audit subsets, target specific harm categories, and run qualitative analysis at scale.
