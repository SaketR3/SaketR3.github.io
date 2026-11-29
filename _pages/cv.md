---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my full CV (PDF)]({{ base_path }}/files/Saket_Reddy_CV.pdf)

Education
======
* B.S. in Computer Science + Linguistics, University of Illinois Urbana-Champaign, 2027 (expected). GPA: 4.0/4.0

Research experience
======
* **May – Oct. 2026**: AI Research Intern, DatologyAI
  * *Follow the Gradient: Tracing Safety Degradation Back to Data*
  * Advisor: Dr. Pratyush Maini

* **Feb. – Sept. 2026**: Undergraduate Researcher, UIUC
  * *HumblePRM: Improving VLM Abstention in Safety Situations*
  * Advisor: Prof. ChengXiang Zhai

* **Feb. – May 2026**: Research Fellow, SPAR (Supervised Program for Alignment Research)
  * *A Geometric Perspective on Stabilizing Value Conflict Resolution*
  * Mentor: Andy Liu

* **Feb. – May 2026**: Undergraduate Researcher, UIUC
  * *ShallowBench: Benchmarking Generative Models on Shallow Targets*

* **May 2025 – Jan. 2026**: Undergraduate Researcher, UIUC
  * *BiasGRPO: Stabilizing Bias Mitigation with GRPO*
  * Advisor: Prof. ChengXiang Zhai

Relevant coursework
======
* CS 598 GAA: Generative + Agentic AI/NLP
* CS 598 GBL: Generative Modeling for Biomedicine
* CS 591 MLR: ML Reading Group
* CS 591 BAI: Biologically Plausible AI
* CS 444: Deep Learning
* CS 397: Independent Research Study

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
