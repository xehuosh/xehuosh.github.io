---
title: ""
permalink: /projects/
layout: single
author_profile: false
---

<div class="project-list">

  <!-- Project 1 -->
  <a href="#" class="project-row-link">
  <div class="project-row">
    <div class="project-image">
      <img src="/assets/images/project-placeholder.png" alt="Project 1">
    </div>
    <div class="project-text">
      <h2>Joint Modelling of Speech Separation and Enhancement</h2>
      <p>[Placeholder description] We jointly model source separation and speech enhancement in a single
      network for multi-microphone recordings, sharing representations across the two tasks to improve
      robustness in real, reverberant environments.</p>
    </div>
  </div>
  </a>

  <!-- Project 2 -->
  <a href="#" class="project-row-link">
  <div class="project-row reverse">
    <div class="project-image">
      <img src="/assets/images/project-placeholder.png" alt="Project 2">
    </div>
    <div class="project-text">
      <h2>Array-Geometry-Aware Neural Beamforming</h2>
      <p>[Placeholder description] We condition neural beamformers on array geometry and beam patterns so
      that a model trained on one microphone layout generalises to new, unseen arrays.</p>
    </div>
  </div>
  </a>

  <!-- Project 3 -->
  <a href="#" class="project-row-link">
  <div class="project-row">
    <div class="project-image">
      <img src="/assets/images/project-placeholder.png" alt="Project 3">
    </div>
    <div class="project-text">
      <h2>Near-Field Spherical Wavefront Modelling for Embodied AI</h2>
      <p>[Placeholder description] We model near-field spherical wavefronts for embodied-AI scenarios where
      the source distance is uncontrolled and varies across time and space.</p>
    </div>
  </div>
  </a>

  <!-- Project 4 -->
  <a href="#" class="project-row-link">
  <div class="project-row reverse">
    <div class="project-image">
      <img src="/assets/images/project-placeholder.png" alt="Project 4">
    </div>
    <div class="project-text">
      <h2>Distributed Microphone Array Speech Enhancement</h2>
      <p>[Placeholder description] Nodes upload compressed speech features to the cloud, where a fusion
      network combines coordinate information, confidence screening, and post-training neural beamforming.</p>
    </div>
  </div>
  </a>

</div>

<style>

.project-row-link {
  text-decoration: none;
  color: inherit;
  display: block;
  transition: background 0.2s, box-shadow 0.2s;
  border-radius: 8px;
}

.project-row-link:hover {
  background: #f9f9f9;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}

.project-row-link h2, .project-row-link p {
  color: black !important;
  text-decoration: none !important;
  border-bottom: 0px solid transparent;
  display: inline-block;
  transition: border-color 0.2s ease;
}

.project-row-link:hover .project-image img {
    transform: scale(1.05);
}

.project-list {
  display: flex;
  flex-direction: column;
  gap: 3rem;
  margin-top: 2rem;
}

.project-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 2rem;
}

.project-row.reverse {
  flex-direction: row-reverse;
}

.project-image {
  flex: 1 1 200px;
  max-width: 150px;
}

.project-image img {
  width: 100%;
  height: auto;
  border-radius: 8px;
  display: block;
}

.project-text {
  flex: 2 1 400px;
  text-align: justify;
}

.project-text h2 {
  margin-top: 0;
  font-size: 1rem;
}

.project-text p {
  font-size: 0.85rem;
  line-height: 1.5;
}
</style>
