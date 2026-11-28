---
layout: about
title: About
permalink: /
subtitle: <span lang="zh-Hans">郭奕辰</span> · <i>Efficient embodied AI and robot learning</i>

profile:
  align: left
  image: yichen-guo.webp
  image_circular: true
  more_info: >
    <p>NTU Singapore</p>

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: false
  limit: 4

latest_posts:
  enabled: false
---

I am a computer science undergraduate at [Nanyang Technological University](https://www.ntu.edu.sg/), Singapore, specializing in artificial intelligence. I work with [Prof. Yawei Li](https://ofsoundof.github.io/) in the [Deep Efficiency Lab](https://ofsoundof.github.io/group/) through NTU’s FYP-URECA program.

Previously, I worked on visual analytics with [Prof. Yong Wang](https://yong-wang.org/) in the NTU VIDA Lab and interned in software and data engineering at ST Engineering. I spent a semester at the University of Amsterdam as an exchange student.

## Research

I study how to reduce the compute and memory needed to run robot policies on the robot itself. My current work focuses on preserving the predictions that world action models use to choose actions and reducing the errors that accumulate when low-bit vision-language-action policies run in a closed loop.

- **World action models.** [LAQ](https://github.com/SunnyRaymond/LAQ) preserves predicted futures when quantizing weights, activations, and KV caches to 4 bits.
- **Vision-language-action policies.** [LoopQ](https://arxiv.org/abs/2611.30178) calibrates low-bit policies on their own rollouts to reduce drift during deployment.
