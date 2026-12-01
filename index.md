---
layout: default
title: CUI YI
description: Data science portfolio — reproducible analysis, careful evaluation, stated limitations.
---

<section class="hero" id="top">
  <div class="container hero-grid">
    <div class="hero-copy reveal">
      <p class="eyebrow">Machine learning · Evaluation · Reproducibility</p>
      <h1>Reproducible analysis, honestly reported.</h1>
      <p class="lede">I am a postgraduate data science student at the University of Macau. I start from a decision worth making and finish with code someone else can run — including the parts that did not work.</p>
      <div class="availability"><span class="dot"></span>Portfolio for CISC7204 · University of Macau</div>
      <div class="hero-actions">
        <a class="btn btn-primary" href="#work">View the project</a>
        <a class="btn" href="https://github.com/orientxr1" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
      </div>
    </div>
    <figure class="hero-visual reveal">
      <div class="figure-card">
        <img src="images/fig2_roc_scenarios.png" alt="ROC curves for three information cut-offs: enrolment only, after period 1, and after period 2" width="930" height="810" decoding="async">
      </div>
      <figcaption class="visual-note">AUC 0.84 → 0.97</figcaption>
    </figure>
  </div>
</section>

<section id="work">
  <div class="container">
    <div class="section-head reveal">
      <div>
        <p class="eyebrow">Selected work</p>
        <h2>One question, answered end to end.</h2>
      </div>
      <p>A single project carried from framing to publication rather than a gallery of screenshots. Every number on this page comes out of the notebook in the repository, from a licensed public dataset with fixed seeds.</p>
    </div>
    <div class="projects">
      <article class="project project-featured reveal">
        <figure class="project-visual">
          <img src="images/fig1_grade_distribution.png" alt="Histogram of final grades showing 15.4 percent of students below the pass mark of 10" width="1200" height="630" loading="lazy">
          <figcaption>Figure 1 · 15.4 % of 649 students finish below the pass mark</figcaption>
        </figure>
        <div class="project-body">
          <span class="status"><i></i>Completed · CISC7204</span>
          <span class="project-index">01 / EARLY-WARNING MODELLING</span>
          <h3>Can we flag at-risk students before the final exam?</h3>
          <p>Schools can only help a struggling student while there is still time to act. Using 649 records from two Portuguese secondary schools, I compared what a model knows at enrolment, after the first period grade, and after the second — then asked which of those moments is actually worth screening at.</p>
          <p>Adding one period grade lifts AUC from 0.84 to 0.94; the second period adds only 0.03. The first grade is the decision point, and the background survey variables contribute almost nothing once it exists.</p>
          <div class="metric">
            <strong>0.84 → 0.97</strong>
            <span>ROC AUC across the three information cut-offs</span>
          </div>
          <div class="note">
            <b>Limitation</b>
            Two schools only, and the failure rate differs fourfold between them — 7.6 % versus 30.1 %. The strongest enrolment-time signal is therefore a site effect rather than a student characteristic, so the model would need refitting, not reuse, anywhere else. The data is observational: none of this supports a causal claim.
          </div>
          <div class="tags">
            <span class="tag">Python</span><span class="tag">pandas</span><span class="tag">scikit-learn</span><span class="tag">matplotlib</span><span class="tag">Jupyter</span>
          </div>
          <a class="project-link" href="https://github.com/orientxr1/data-science-project" target="_blank" rel="noopener noreferrer">View repository ↗</a>
        </div>
      </article>
    </div>
  </div>
</section>

<section id="coursework">
  <div class="container">
    <div class="section-head reveal">
      <div>
        <p class="eyebrow">Coursework</p>
        <h2>Two shorter studies, the same standard.</h2>
      </div>
      <p>Smaller pieces from the same semester, kept to show range: a 50-year demographic time series and a 125-observation district panel. Both ship with the data, the licence note, and a limitation that names what the design cannot support.</p>
    </div>
    <div class="course-grid">
      <article class="course-card reveal">
        <figure class="course-visual">
          <img src="images/hk_aging_simple.png" alt="Dual-axis line chart: Hong Kong 65+ share rising from 5.2 percent to 22.7 percent while the total fertility rate falls from 2.67 to 0.84, 1975 to 2024" width="1354" height="893" loading="lazy">
        </figure>
        <div class="course-body">
          <span class="status"><i></i>Completed · Assignment 01</span>
          <span class="project-index">02 / DEMOGRAPHIC TIME SERIES</span>
          <h3>The graying of Hong Kong, 1975–2024</h3>
          <p>How fast did Hong Kong actually age, and how does that trajectory relate to the collapse of fertility? Three World Bank indicators over 50 years, with the international ageing thresholds drawn as fixed lines rather than judged by eye.</p>
          <div class="metric">
            <strong>×4.3</strong>
            <span>rise in the 65+ share, 5.2 % → 22.7 %, crossing “super-aged” in 2022</span>
          </div>
          <div class="tags">
            <span class="tag">pandas</span><span class="tag">matplotlib</span><span class="tag">Time series</span>
          </div>
          <a class="project-link" href="https://github.com/orientxr1/assignment-01-hk-ageing" target="_blank" rel="noopener noreferrer">View repository ↗</a>
        </div>
      </article>
      <article class="course-card reveal">
        <figure class="course-visual">
          <img src="images/seoul_aging_price.png" alt="Scatter of Seoul districts 2020-2024: as the aging ratio rises, median apartment price per square metre falls, Spearman rho -0.44 pooled and -0.67 after removing year effects" width="1260" height="899" loading="lazy">
        </figure>
        <div class="course-body">
          <span class="status"><i></i>Completed · Assignment 02</span>
          <span class="project-index">03 / DISTRICT PANEL</span>
          <h3>Do demographics track Seoul apartment markets?</h3>
          <p>125 district-years across Seoul's 25 districts, asking how population change, ageing, and youth migration line up with price per m² and transaction volume — reported through three views of the same correlation, with no p-values, because the districts repeat.</p>
          <div class="metric">
            <strong>−0.67</strong>
            <span>ageing ratio vs price per m², once city-wide annual shocks are removed</span>
          </div>
          <div class="tags">
            <span class="tag">pandas</span><span class="tag">seaborn</span><span class="tag">geopandas</span><span class="tag">SciPy</span>
          </div>
          <a class="project-link" href="https://github.com/orientxr1/assignment-02-seoul-housing" target="_blank" rel="noopener noreferrer">View repository ↗</a>
        </div>
      </article>
    </div>
  </div>
</section>

<section id="about">
  <div class="container about-grid">
    <div class="about-copy reveal">
      <p class="eyebrow">About</p>
      <h2>I care about the decisions behind the numbers.</h2>
      <p>I work across the full data science lifecycle: framing the question, auditing the data, choosing an evaluation metric that matches the decision, and reporting uncertainty instead of hiding it behind a single figure.</p>
      <p>My strongest work sits where careful evaluation matters more than model choice — leakage control, class imbalance, and the gap between a result that is statistically tidy and one a stakeholder can act on.</p>
      <p>All datasets here are openly licensed and attributed in the repository. No personal records, credentials, or restricted data are published on this site.</p>
    </div>
    <div class="skills reveal">
      <div class="skill"><strong>Modelling</strong><span>Classification, cross-validation, class imbalance</span></div>
      <div class="skill"><strong>Analysis</strong><span>pandas, NumPy, scikit-learn, SciPy</span></div>
      <div class="skill"><strong>Visualisation</strong><span>matplotlib, seaborn</span></div>
      <div class="skill"><strong>Practice</strong><span>Git, Jupyter, reproducible pipelines</span></div>
    </div>
  </div>
</section>

<section class="process" aria-labelledby="process-title">
  <div class="container process-grid reveal">
    <div>
      <p class="eyebrow">How I work</p>
      <h2 id="process-title">A decision-first practice.</h2>
    </div>
    <div class="steps">
      <div class="step"><b>01</b><h3>Frame</h3><p>Turn the question into a decision, a baseline, and a metric that would actually change behaviour.</p></div>
      <div class="step"><b>02</b><h3>Test</h3><p>Build the simplest credible analysis, control for leakage, and quantify how wrong it could be.</p></div>
      <div class="step"><b>03</b><h3>Report</h3><p>Publish the number, the limitation, and the code — in that order of prominence.</p></div>
    </div>
  </div>
</section>

<section id="contact" class="contact">
  <div class="container reveal">
    <p class="eyebrow">Start a conversation</p>
    <h2>Have a data question worth answering?</h2>
    <p>I am interested in applied machine learning, careful evaluation, and public-interest analytics. The repository holds the notebook, the licensed dataset with its citation, and the README that reproduces every figure on this page.</p>
    <div class="contact-row">
      <a class="btn btn-primary" href="mailto:mc65225@um.edu.mo">Email me</a>
      <a class="btn" href="https://github.com/orientxr1" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
      <a class="btn" href="https://github.com/orientxr1/data-science-project" target="_blank" rel="noopener noreferrer">Project repository ↗</a>
    </div>
  </div>
</section>
