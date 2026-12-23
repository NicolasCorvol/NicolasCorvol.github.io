---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p><a href="{{ base_path }}/files/Nicolas_Resume.pdf" class="btn btn--primary"><i class="fas fa-file-pdf" aria-hidden="true"></i> Download CV as PDF</a></p>

<div class="cv-page-container">
  <nav class="cv-left-column" aria-label="CV sections">
    <a class="cv-section-link active" href="#education">Education</a>
    <a class="cv-section-link" href="#experience">Experience</a>
    <a class="cv-section-link" href="#awards">Awards</a>
    <a class="cv-section-link" href="#skills">Skills</a>
  </nav>

  <div class="cv-right-column">
    <section class="cv-section" id="education">
      <h2>Education</h2>
      <div class="cv-item">
        <span class="cv-item-date">2025 – Present</span>
        <div>
          <div class="cv-item-title">PhD in Operations Research and Machine Learning</div>
          <div class="cv-item-place">École des Ponts, CERMICS &amp; Renault Group (CIFRE)</div>
        </div>
      </div>
      <div class="cv-item">
        <span class="cv-item-date">2024 – 2025</span>
        <div>
          <div class="cv-item-title">Master Parisien de Recherche Opérationnelle (MPRO)</div>
          <div class="cv-item-place">Conservatoire National des Arts et Métiers</div>
        </div>
      </div>
      <div class="cv-item">
        <span class="cv-item-date">2021 – 2025</span>
        <div>
          <div class="cv-item-title">Engineering degree in Mathematics and Computer Science</div>
          <div class="cv-item-place">École Nationale des Ponts et Chaussées</div>
        </div>
      </div>
      <div class="cv-item">
        <span class="cv-item-date">2019 – 2021</span>
        <div>
          <div class="cv-item-title">Scientific preparatory classes (MPSI-MP*)</div>
          <div class="cv-item-place">Lycée Charlemagne</div>
        </div>
      </div>
    </section>

    <section class="cv-section" id="experience">
      <h2>Experience</h2>
      <div class="cv-item">
        <span class="cv-item-date">Nov. 2025 – Present</span>
        <div>
          <div class="cv-item-title">PhD student</div>
          <div class="cv-item-place">Renault Group &amp; CERMICS</div>
          <div class="cv-item-people">Supervised by Axel Parmentier and Louis Bouvier</div>
          <div class="cv-item-text">Integrating revenue management into Renault's supply chain.</div>
        </div>
      </div>
      <div class="cv-item">
        <span class="cv-item-date">Apr. – Oct. 2025</span>
        <div>
          <div class="cv-item-title">Research intern (pre-doctoral)</div>
          <div class="cv-item-place">Renault Group</div>
          <div class="cv-item-text">Combinatorial optimization augmented machine learning policy for the dealer replenishment problem.</div>
        </div>
      </div>
      <div class="cv-item">
        <span class="cv-item-date">Feb. – Aug. 2024</span>
        <div>
          <div class="cv-item-title">Operations Research intern</div>
          <div class="cv-item-place">Padam Mobility, Paris</div>
          <div class="cv-item-text">MILP models and decision algorithms for on-demand transportation.</div>
        </div>
      </div>
      <div class="cv-item">
        <span class="cv-item-date">Jul. – Dec. 2023</span>
        <div>
          <div class="cv-item-title">Research assistant</div>
          <div class="cv-item-place">Polytechnique Montréal, SCALE AI</div>
          <div class="cv-item-people">Thibaut Vidal's team</div>
          <div class="cv-item-text">Hybrid NLP and optimization methods for portfolio optimization.</div>
        </div>
      </div>
    </section>

    <section class="cv-section" id="awards">
      <h2>Awards</h2>
      <div class="cv-item">
        <span class="cv-item-date">Feb. 2026</span>
        <div>
          <div class="cv-item-title">Best Master's internship report in Operations Research</div>
          <div class="cv-item-place">ROADEF</div>
          <div class="cv-item-text">Prize for the best contribution to an industrial application. <a href="https://roadef.org/app/pages/prix-du-memoire-de-master-road">More details</a></div>
        </div>
      </div>
    </section>

    <section class="cv-section" id="skills">
      <h2>Skills</h2>
      <div class="cv-item">
        <span class="cv-item-date">Programming</span>
        <div class="cv-item-text">Julia, Python, C++, SQL, R</div>
      </div>
      <div class="cv-item">
        <span class="cv-item-date">Tools</span>
        <div class="cv-item-text">Gurobi, SCIP, PyTorch, NumPy, Django, GitHub, LaTeX</div>
      </div>
      <div class="cv-item">
        <span class="cv-item-date">Languages</span>
        <div class="cv-item-text">French (native), English (fluent), Spanish (intermediate)</div>
      </div>
    </section>
  </div>
</div>

<script>
  // Highlight the menu entry of the section being read
  document.addEventListener("DOMContentLoaded", function () {
    var links = document.querySelectorAll(".cv-section-link");
    var observer = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (!entry.isIntersecting) return;
        links.forEach(function (link) {
          link.classList.toggle("active", link.getAttribute("href") === "#" + entry.target.id);
        });
      });
    }, { rootMargin: "-20% 0px -70% 0px" });
    document.querySelectorAll(".cv-section").forEach(function (section) { observer.observe(section); });
  });
</script>
