---
layout: page
title: projects
permalink: /projects/
nav: true
nav_order: 3
_styles: |
  .project-item {
    margin-bottom: 2rem;
  }
  .project-title {
    margin-top: 1.5rem;
    margin-bottom: 0.4rem;
    font-size: 1.75rem;
    font-weight: 500;
  }
  .project-title a {
    color: var(--global-text-color) !important;
    text-decoration: none;
  }
  .project-title a:hover {
    color: var(--global-theme-color) !important;
    text-decoration: underline;
  }
  .project-divider {
    margin-top: 0.35rem;
    margin-bottom: 1rem;
    border-top: 1px solid var(--global-divider-color);
  }
  .project-description {
    line-height: 1.65;
    margin-bottom: 1rem;
  }
  .project-figure {
    margin-top: 1rem;
    margin-bottom: 1.5rem;
  }
---

<div class="project-item">
  <h2 class="project-title">
    <a href="https://zhenxing-dong.github.io/Motion-Hologram/" target="_blank" rel="external nofollow noopener">Motion Hologram</a>
  </h2>
  <hr class="project-divider">
  <p class="project-description">
    Motion Hologram is a holographic display technique that jointly optimizes a single hologram and a learnable motion trajectory within a deep reinforcement learning framework, producing photorealistic, speckle-free, full-color 3D displays with a commercial spatial light modulator.
  </p>
  <figure class="project-figure">
    <img
      src="{{ '/assets/img/publication_preview/motion.gif' | relative_url }}"
      class="img-fluid rounded z-depth-1"
      alt="Motion Hologram demo"
      loading="lazy"
    >
    <figcaption class="caption">Motion Hologram demo.</figcaption>
  </figure>
</div>
