---
layout: archive
title: "Software, Models & Datasets"
permalink: /software/
author_profile: true
---

{% include base_path %}

Open-source artifacts from my research. More on [Hugging Face](https://huggingface.co/SaketR1) and [GitHub](https://github.com/SaketR3).

* **[SafeTulu](https://huggingface.co/datasets/DatologyAI/SafeTulu)** (dataset): a safety-filtered version of the Tulu 3 SFT mix that removes the examples most gradient-aligned with unsafe responses. You can explore gradient embeddings for every Tulu 3 example in the **[SafeTulu HF Space](https://huggingface.co/spaces/DatologyAI/SafeTulu-Space)**. From *[Follow the Gradient]({{ base_path }}/publication/2026-10-01-follow-the-gradient)*.
* **[HumblePRM](https://huggingface.co/SaketR1/HumblePRM)** (model): a process reward model that grades perception and calibration separately to teach VLMs calibrated abstention. From *[HumblePRM]({{ base_path }}/publication/2026-09-01-humbleprm)*.
* **[Bias Reward Model](https://huggingface.co/SaketR1/bias-reward-model)** (model): a 0.1B-parameter social-bias reward model trained with Best-Worst Scaling and Iterative Luce Spectral Ranking. From *[BiasGRPO]({{ base_path }}/publication/2026-01-01-biasgrpo)*.
* **[ShallowBench](https://huggingface.co/datasets/SaketR1/shallowbench)** (dataset): 5,780 shallow-pocket protein targets for benchmarking generative structure-based drug design. From *[ShallowBench]({{ base_path }}/publication/2026-05-15-shallowbench)*.
