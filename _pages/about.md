---
layout: default
title: Home
permalink: /
---

<link rel="stylesheet" href="{{ '/assets/css/personal.css' | relative_url }}">

<div class="personal-home">
  <section class="profile-hero" aria-labelledby="profile-name">
    <div class="profile-intro">
      <p class="site-label">Computer Science · NTU Singapore</p>
      <h1 id="profile-name">Yichen Guo</h1>
      <p class="profile-native" lang="zh-Hans">郭奕辰</p>
      <p class="profile-lead">
        I study how to make robot learning models small enough to run onboard while preserving the predictions they use to act.
      </p>
      <p class="profile-bio">
        I’m a computer science undergraduate at Nanyang Technological University. At the NTU Deep Efficiency Lab, I work with Prof. Yawei Li on low-bit inference for world action models and vision-language-action policies.
      </p>
      <div class="profile-actions">
        <a class="site-button site-button-primary" href="#research">Explore research <span aria-hidden="true">↓</span></a>
        <a class="site-button site-button-outline" href="{{ '/cv/' | relative_url }}">View CV <span aria-hidden="true">→</span></a>
      </div>
      <ul class="profile-links" aria-label="Contact and profiles">
        <li><a href="mailto:{{ site.data.socials.email }}">Email</a></li>
        <li><a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a></li>
        <li><a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}/">LinkedIn</a></li>
      </ul>
    </div>
    <figure class="profile-photo">
      <img src="{{ '/assets/img/yichen-guo.webp' | relative_url }}" width="640" height="720" alt="Portrait of Yichen Guo" fetchpriority="high">
    </figure>
  </section>

  <section id="research" class="home-research" aria-labelledby="research-title">
    <div class="research-heading">
      <h2 id="research-title">Selected research</h2>
      <a class="site-text-link" href="{{ '/publications/' | relative_url }}">All publications <span aria-hidden="true">→</span></a>
    </div>

    <article class="featured-paper" aria-labelledby="featured-title">
      <figure class="featured-photo">
        <img src="{{ '/assets/img/laq-robot.webp' | relative_url }}" width="320" height="240" alt="AgileX PiPER robot arm stacking boxes during a LAQ experiment" loading="lazy">
        <figcaption>Box stacking with AgileX PiPER</figcaption>
      </figure>
      <div class="featured-copy">
        <p class="site-label">First author · arXiv 2026</p>
        <h3 id="featured-title">Don’t Lose the Future</h3>
        <p>LAQ preserves the predicted future when quantizing world action models to 4-bit weights, activations, and KV caches.</p>
        <dl class="paper-metrics">
          <div><dt>Model compression</dt><dd>3.8×</dd></div>
          <div><dt>Lower peak GPU memory</dt><dd>2.3×</dd></div>
          <div><dt>Inference speedup</dt><dd>1.66×</dd></div>
        </dl>
        <div class="paper-links">
          <a href="https://arxiv.org/abs/2611.25614">Read paper <span aria-hidden="true">↗</span></a>
          <a href="https://github.com/SunnyRaymond/LAQ">Code &amp; demos <span aria-hidden="true">↗</span></a>
        </div>
      </div>
    </article>

    <div class="other-research">
      <article>
        <p class="site-label">arXiv · 2026</p>
        <h3><a href="{{ '/publications/#chen2026loopq' | relative_url }}">Quantizing in the Loop <span aria-hidden="true">→</span></a></h3>
        <p>On-policy calibration for vision-language-action models at ultra-low precision.</p>
      </article>
      <article>
        <p class="site-label">IEEE TVCG · VIS 2025</p>
        <h3><a href="{{ '/publications/#wen2026envisage' | relative_url }}">Envisage <span aria-hidden="true">→</span></a></h3>
        <p>An interactive system for expressing and refining complex graph queries.</p>
      </article>
    </div>

  </section>
</div>
