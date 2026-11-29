---
title: "HumblePRM: Improving VLM Abstention in Safety Situations via PRMs"
collection: publications
category: workshops
permalink: /publication/2026-09-01-humbleprm
excerpt: 'A process reward model that grades perception and calibration separately, teaching VLMs to abstain when visual evidence is ambiguous. It raises calibrated abstention on ambiguous images by 27% (relative) over a matched outcome reward model while cutting over-abstention by 59%. [Model](https://huggingface.co/SaketR1/HumblePRM)'
date: 2026-09-01
venue: 'NeurIPS Grounded & Faithful VLMs and Trustworthy AI for Good Workshops'
paperurl: 'https://arxiv.org/abs/2611.33452'
citation: '<b>Saket Reddy</b>, Ke Yang, and ChengXiang Zhai. (2026). &quot;HumblePRM: Improving VLM Abstention in Safety Situations via PRMs.&quot; <i>NeurIPS Grounded & Faithful VLMs, Trustworthy AI for Good Workshops</i>.'
---

* Designed [HumblePRM](https://huggingface.co/SaketR1/HumblePRM), a process reward model (PRM) that grades **perception** and **calibration** separately, trained on 3,000 step-labeled traces with independently corrupted steps and synthetic ambiguous images across 10 categories.
* Training Qwen 3.5 2B with HumblePRM **raised calibrated abstention on ambiguous images by 27%** (relative) over a matched outcome reward model (61.6% vs. 48.3%), while matching its clear-image accuracy and **cutting over-abstention by 59%** (4.8% vs. 11.7%).
* The abstention gain transferred to Gemma 4 E4B (+15%).
