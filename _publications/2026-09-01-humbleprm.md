---
title: "HumblePRM: Improving VLM Abstention in Ambiguous Situations through Process Reward Modeling"
collection: publications
category: workshops
permalink: /publication/2026-09-01-humbleprm
date: 2026-11-24
venue_label: 'Accepted to'
venue: 'NeurIPS 2026 Grounded & Faithful VLMs and Trustworthy AI for Good Workshops'
paperurl: 'https://arxiv.org/abs/2611.33452'
citation: '<b>Saket Reddy</b>, Ke Yang, and ChengXiang Zhai. (2026). &quot;HumblePRM: Improving VLM Abstention in Ambiguous Situations through Process Reward Modeling.&quot; <i>arXiv preprint arXiv:2611.33452</i>.'
abstract: >-
  Reliable deployment of Vision Language Models (VLMs) requires that a model's expressed confidence remain grounded in what it can actually see, and that it recognize when the visual evidence is too ambiguous to commit to a confident response. Standard post-training uses outcome reward models (ORMs) that supervise only the final decision, rewarding a confident answer regardless of whether the image supports one, while existing methods either tend to detect uncertainty post-hoc or assume an objective verdict always exists. We instead split multimodal reasoning into two stages: perception, where the model must factually describe the scene, and calibration, where it must judge whether that evidence is sufficient to commit to a conclusion. We introduce HumblePRM, a lightweight process reward model (PRM) that scores each stage independently, rewarding agreement between evidence and expressed confidence rather than outcome correctness alone. Training with HumblePRM increases abstention due to uncertainty on ambiguous inputs considerably while leaving accuracy on clear images roughly unchanged. We also find that the improvement transfers to Gemma 4 E4B, a larger, popular edge model. Our findings show that process reward supervision is a promising route to VLMs with better calibrated abstention, ensuring more reliability rather than unpredictable behavior.
bibtex: |
  @misc{reddy2026humbleprmimprovingvlmabstention,
        title={HumblePRM: Improving VLM Abstention in Ambiguous Situations through Process Reward Modeling},
        author={Saket Reddy and Ke Yang and ChengXiang Zhai},
        year={2026},
        eprint={2611.33452},
        archivePrefix={arXiv},
        primaryClass={cs.CV},
        url={https://arxiv.org/abs/2611.33452},
  }
---

**Abstract:** {{ page.abstract }}
