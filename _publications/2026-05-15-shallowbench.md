---
title: "ShallowBench: Benchmarking Generative Drug Design Models on Shallow-Pocket Targets"
collection: publications
category: preprints
permalink: /publication/2026-05-15-shallowbench
date: 2026-06-04
venue: 'arXiv preprint'
paperurl: 'https://arxiv.org/abs/2606.06717'
citation: '<b>Saket Reddy</b> and Shiwei Liu. (2026). &quot;ShallowBench: Benchmarking Generative Drug Design Models on Shallow-Pocket Targets.&quot; <i>arXiv preprint arXiv:2606.06717</i>.'
abstract: >-
  While generative AI models have demonstrated remarkable success in structure-based drug design, they predominantly rely on deep binding pockets and struggle to sample effective ligands for challenging low-pocketability targets, such as the historically "undruggable" oncology targets KRAS and MYC. To address this gap, we introduce ShallowBench, a strictly curated benchmark of 5,780 shallow-pocket targets extracted from CrossDocked2020. By computing the difference between an Alpha Shape "lid" volume and the underlying protein atom voxel volume, we successfully isolated targets with low concavity while ensuring sufficient surface area for binding. Evaluating various state-of-the-art generative models reveals weaker predicted binding affinity on these low-concavity interfaces. ShallowBench therefore provides a rigorous benchmark for generative biology models and highlights the necessity of new architectural innovations or loss functions capable of navigating these challenging targets.
bibtex: |
  @misc{reddy2026shallowbenchbenchmarkinggenerativedrug,
        title={ShallowBench: Benchmarking Generative Drug Design Models on Shallow-Pocket Targets},
        author={Saket Reddy and Shiwei Liu},
        year={2026},
        eprint={2606.06717},
        archivePrefix={arXiv},
        primaryClass={cs.LG},
        url={https://arxiv.org/abs/2606.06717},
  }
---

**Abstract:** {{ page.abstract }}
