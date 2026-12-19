---
layout: splash
title: "Bridging Physics and Artificial Intelligence"
description: "Nida Ahsan — scientific AI researcher and computational engineer working across artificial intelligence, computational science, and nonlinear dynamics."
permalink: /index.html
author_profile: false
---

{% include base_path %}
{% assign author = site.author %}

<div class="modern-home">
  <header class="modern-home__hero">
    <p class="modern-home__eyebrow">Artificial Intelligence · Computational Science</p>
    <h1 class="modern-home__name">{{ author.name }}</h1>
    <h2 class="modern-home__headline">Bridging Physics and Artificial Intelligence.</h2>
    <p class="modern-home__lead">Developing learning-based computational methods for complex physical systems.</p>
    <a class="modern-home__cta" href="{{ base_path }}/contact/">Let's Connect <span aria-hidden="true">→</span></a>
  </header>

  <aside class="modern-home__profile" aria-label="Professional profile">

    <img class="modern-home__portrait" src="{{ base_path }}/images/{{ author.avatar }}" alt="Portrait of {{ author.name }}" width="1996" height="2111" fetchpriority="high">

    <nav class="modern-home__icons" aria-label="Academic and professional profiles">

      {% if author.email %}
      <a href="mailto:{{ author.email }}" aria-label="Email" title="Email" style="--icon-color: var(--accent-projects)">
        <i class="fas fa-envelope" aria-hidden="true"></i>
      </a>
      {% endif %}

      {% if author.googlescholar %}
      <a href="{{ author.googlescholar }}" aria-label="Google Scholar" title="Google Scholar" style="--icon-color: var(--accent-publications)" target="_blank" rel="noopener noreferrer">
        <i class="ai ai-google-scholar" aria-hidden="true"></i>
      </a>
      {% endif %}

      {% if author.googlescholar_stevens %}
      <a href="{{ author.googlescholar_stevens }}" aria-label="Google Scholar (Stevens)" title="Google Scholar (Stevens)" style="--icon-color: var(--accent-teaching)" target="_blank" rel="noopener noreferrer">
        <i class="ai ai-google-scholar" aria-hidden="true"></i>
      </a>
      {% endif %}

      {% if author.orcid %}
      <a href="{{ author.orcid }}" aria-label="ORCID" title="ORCID" style="--icon-color: var(--accent-highlights)" target="_blank" rel="noopener noreferrer">
        <i class="ai ai-orcid" aria-hidden="true"></i>
      </a>
      {% endif %}

      {% if author.researchgate %}
      <a href="{{ author.researchgate }}" aria-label="ResearchGate" title="ResearchGate" style="--icon-color: var(--accent-engagement)" target="_blank" rel="noopener noreferrer">
        <i class="fab fa-researchgate" aria-hidden="true"></i>
      </a>
      {% endif %}

      {% if author.github %}
      <a href="https://github.com/{{ author.github }}" aria-label="GitHub" title="GitHub" style="--icon-color: var(--accent-contact)" target="_blank" rel="noopener noreferrer">
        <i class="fab fa-github" aria-hidden="true"></i>
      </a>
      {% endif %}

      {% if author.linkedin %}
      <a href="https://www.linkedin.com/in/{{ author.linkedin }}" aria-label="LinkedIn" title="LinkedIn" style="--icon-color: var(--accent-research)" target="_blank" rel="noopener noreferrer">
        <i class="fab fa-linkedin" aria-hidden="true"></i>
      </a>
      {% endif %}

      {% if author.youtube %}
      <a href="https://www.youtube.com/@{{ author.youtube }}" aria-label="YouTube" title="YouTube" style="--icon-color: var(--accent-research)" target="_blank" rel="noopener noreferrer">
        <i class="fab fa-youtube" aria-hidden="true"></i>
      </a>
      {% endif %}

    </nav>

    {% if author.location %}
    <p class="modern-home__location">
      <i class="fas fa-location-dot" aria-hidden="true"></i>
      {{ author.location }}
    </p>
    {% endif %}

    <section class="modern-home__spectrum" aria-labelledby="home-spectrum-title">

      <h2 id="home-spectrum-title">Interdisciplinary Spectrum</h2>

      <ul>
        <li style="--spectrum-color: var(--accent-research)">Artificial Intelligence</li>
        <li style="--spectrum-color: var(--accent-projects)">Reinforcement Learning</li>
        <li style="--spectrum-color: var(--accent-publications)">Computational Science</li>
        <li style="--spectrum-color: var(--accent-teaching)">Nonlinear Dynamics</li>
        <li style="--spectrum-color: var(--accent-highlights)">Fluid Dynamics</li>
        <li style="--spectrum-color: var(--accent-engagement)">Ocean Engineering</li>
        <li style="--spectrum-color: var(--accent-contact)">Aerospace Engineering</li>
      </ul>

    </section>
  </aside>

  <div class="modern-home__details">

    <section class="modern-home__section" aria-labelledby="home-about-title">

      <h2 id="home-about-title">About Me</h2>

      <p>I am a computational scientist and AI researcher with interdisciplinary expertise in scientific machine learning, computational physics, nonlinear dynamics, and physics-based modeling.</p>

      <p>My research experience spans aerospace engineering, ocean engineering, renewable energy, fluid–structure interaction, and cardiovascular flow modeling.</p>

    </section>

    <section class="modern-home__section" aria-labelledby="home-education-title">

      <h2 id="home-education-title">Academic Background</h2>

      <ul class="modern-home__education">

        <li>
          <strong>Ph.D. in Ocean Engineering (2026)</strong>
          <span>Stevens Institute of Technology, Hoboken, NJ, USA</span>
        </li>

        <li>
          <strong>M.S. in Computational Science and Engineering (2013)</strong>
          <span>National University of Sciences and Technology (NUST), Islamabad, Pakistan</span>
        </li>

        <li>
          <strong>B.Sc. (Hons.) in Computational Physics (2009)</strong>
          <span>University of the Punjab, Lahore, Pakistan</span>
        </li>

      </ul>

    </section>
  </div>
</div>
