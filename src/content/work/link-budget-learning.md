---
title: A Link Budget for Learning
subtitle: What multi-datacenter AI training needs from long-haul fiber
badges: [arXiv preprint, Sole author, '2026', Open source]
slug: link-budget-learning
summary: Frontier AI is outgrowing single datacenters. I asked what the fiber between sites actually has to deliver when the traffic is model updates, and found it doesn't need to be perfect. It needs to protect the right bits.
category: Research
order: 0
featuredOrder: 1
highlights:
  - Simulated DiLoCo-style training of Pythia language models over a realistic long-haul optical link model (loss, noise, bit errors).
  - Most bits in an update can arrive noisy without hurting training; a few critical bits cannot. Exposing every bit to a one-in-a-million error rate made every run diverge.
  - In small-scale tests, sending 5 bits per value instead of 16 let the same fiber carry about 3x the updates at 1000 km.
  - Framed the result as a "link budget for learning", bridging optical network design and distributed ML.
skills: [PyTorch, distributed training (DiLoCo), optical link modeling, Slurm/HPC, experiment design, technical writing]
links:
  - label: Paper
    url: https://arxiv.org/abs/2611.39038
  - label: Code
    url: https://github.com/pkarakala/fiber-xdc
cover:
  src: /assets/images/link-budget-learning.webp
  alt: 'One round of distributed training: four datacenters connected by 1000 km of fiber, training one model.'
  width: 1720
  height: 576
---

Card copy supplied verbatim by Pranav on 2026-12-01. Cover is his fig1-linkedin.png with the white margins trimmed.
