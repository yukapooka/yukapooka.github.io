---
layout: page
title: consulting
permalink: /consulting/
nav: true
nav_order: 3.5
---

<style>
  :root { --cx-accent: #2698ba; }
  .cx-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 0.75rem; margin: 1rem 0 0.5rem; counter-reset: step; }
  .cx-card { position: relative; border: 1px solid var(--global-divider-color, #ddd); border-top: 4px solid var(--cx-accent); border-radius: 6px; padding: 0.8rem 0.9rem; background: var(--global-card-bg-color, transparent); }
  .cx-card .cx-num { font-size: 0.8rem; font-weight: 700; color: var(--cx-accent); letter-spacing: 0.05em; }
  .cx-card h5 { font-size: 1rem; margin: 0.2rem 0 0.4rem; }
  .cx-card p { font-size: 0.88rem; margin: 0 0 0.5rem; }
  .cx-card .cx-start { font-size: 0.8rem; color: var(--global-text-color-light, #777); margin: 0; }
  .cx-loop { text-align: center; font-size: 0.85rem; color: var(--global-text-color-light, #777); margin: 0 0 1rem; }
  .cx-flow { display: flex; flex-wrap: wrap; align-items: center; gap: 0.4rem; margin: 1rem 0; }
  .cx-step { border: 1px solid var(--cx-accent); border-radius: 999px; padding: 0.35rem 0.85rem; font-size: 0.88rem; white-space: nowrap; }
  .cx-arrow { color: var(--cx-accent); font-weight: 700; }
  .cx-quote { border-left: 4px solid var(--cx-accent); padding: 0.6rem 1rem; margin: 1.2rem 0; font-style: italic; }
  .cx-quote footer { font-style: normal; font-size: 0.85rem; margin-top: 0.5rem; color: var(--global-text-color-light, #777); }
  .cx-tiles { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 0.75rem; margin: 1rem 0; }
  .cx-tile { text-align: center; border: 1px solid var(--global-divider-color, #ddd); border-radius: 6px; padding: 0.9rem 0.6rem; }
  .cx-tile i { font-size: 1.6rem; color: var(--cx-accent); margin-bottom: 0.5rem; display: block; }
  .cx-tile p { font-size: 0.88rem; margin: 0; line-height: 1.3; }
  .cx-item { display: flex; flex-direction: column; }
  .cx-item .cx-tile { flex: 1; }
  .cx-caption { text-align: center; font-size: 0.78rem; margin-top: 0.4rem; color: var(--global-text-color-light, #777); }
  .cx-card i { float: right; font-size: 1.3rem; color: var(--cx-accent); }
  .cx-pipe { display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 0.5rem; margin: 1rem 0; }
  .cx-node { text-align: center; padding: 0.7rem 1rem; border-radius: 6px; border: 1px solid var(--global-divider-color, #ddd); min-width: 140px; font-size: 0.88rem; }
  .cx-node i { display: block; font-size: 1.5rem; margin-bottom: 0.35rem; color: var(--global-text-color-light, #777); }
  .cx-node.cx-me { border: 2px solid var(--cx-accent); }
  .cx-node.cx-me i { color: var(--cx-accent); }
  .cx-btns { display: flex; flex-wrap: wrap; gap: 0.6rem; margin: 1rem 0; }
  .cx-btn { display: inline-flex; align-items: center; gap: 0.45rem; padding: 0.5rem 1.1rem; border-radius: 6px; border: 2px solid var(--cx-accent); color: var(--cx-accent) !important; font-weight: 500; text-decoration: none !important; transition: background 0.15s, color 0.15s; }
  .cx-btn:hover { background: var(--cx-accent); color: #fff !important; }
  .cx-banner { position: relative; border-radius: 8px; overflow: hidden; min-height: 240px; margin: 0 0 1.5rem; background: #f6f9fa; display: flex; align-items: center; }
  .cx-banner-art { position: absolute; top: 0; right: 0; bottom: 0; width: 55%; background: url("{{ '/assets/img/consulting-banner.jpg' | relative_url }}") right center / cover no-repeat; -webkit-mask-image: linear-gradient(90deg, transparent 0%, #000 12%); mask-image: linear-gradient(90deg, transparent 0%, #000 12%); }
  .cx-banner-text { position: relative; padding: 1.5rem 2rem; max-width: 50%; }
  .cx-banner-text h1 { color: #0f4a5c; font-size: 2.1rem; font-weight: 600; margin: 0 0 0.3rem; }
  .cx-banner-text p { color: var(--cx-accent); font-size: 1.05rem; margin: 0; }
  @media (max-width: 600px) { .cx-banner { min-height: 260px; align-items: flex-start; } .cx-banner-art { width: 100%; top: 40%; -webkit-mask-image: linear-gradient(180deg, transparent 0%, #000 30%); mask-image: linear-gradient(180deg, transparent 0%, #000 30%); } .cx-banner-text { max-width: 100%; padding: 1.2rem; } .cx-banner-text h1 { font-size: 1.6rem; } }
  .cx-btn-primary { background: var(--cx-accent); color: #fff !important; }
  .cx-btn-primary:hover { background: #1d7f9c; border-color: #1d7f9c; }
  .cx-banner-text .cx-btn { margin-top: 1rem; }
  .cx-note { font-size: 0.9rem; color: var(--global-text-color-light, #777); }
  .cx-note i { color: var(--cx-accent); margin-right: 0.35rem; }
  .cx-startline { font-size: 0.92rem; margin: 0.2rem 0 1rem; }
  .cx-startline b { color: var(--cx-accent); }
  .cx-tiles3 { grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); }
  .cx-sub { font-size: 1.05rem; font-weight: 600; margin: 1.4rem 0 0.4rem; color: var(--global-text-color, #222); }
</style>

<div class="cx-banner">
  <div class="cx-banner-art"></div>
  <div class="cx-banner-text">
    <h1>Yuka Suzuki, PhD</h1>
    <p>Bioinformatics consulting for research teams</p>
  </div>
</div>

<p>I help research teams in academic labs and biotech startups turn sequencing data into conclusions and decisions they can defend, and build the in-house capability to carry the work forward.</p>

<br />

---

<h4>For academic labs</h4>

<p>For PIs building computational capability alongside the bench, whether you're setting up a new lab or scaling up sequencing work.</p>

<h5 class="cx-sub">Sound familiar?</h5>

<div class="cx-tiles">
  <div class="cx-item"><div class="cx-tile"><i class="fa-solid fa-signs-post"></i><p>Promising results, no clear next step</p></div><div class="cx-caption">01 Design</div></div>
  <div class="cx-item"><div class="cx-tile"><i class="fa-solid fa-magnifying-glass"></i><p>A second opinion before publishing</p></div><div class="cx-caption">02 Analyse</div></div>
  <div class="cx-item"><div class="cx-tile"><i class="fa-solid fa-filter"></i><p>Too many hits, too little budget</p></div><div class="cx-caption">03 Prioritise</div></div>
  <div class="cx-item"><div class="cx-tile"><i class="fa-solid fa-person-walking-arrow-right"></i><p>Know-how leaves with the RA</p></div><div class="cx-caption">04 Sustain</div></div>
  <div class="cx-item"><div class="cx-tile"><i class="fa-solid fa-rotate"></i><p>Results hard to reproduce</p></div><div class="cx-caption">04 Sustain</div></div>
</div>



<h5 class="cx-sub">What I offer</h5>

<div class="cx-grid">
  <div class="cx-card">
    <i class="fa-solid fa-compass-drafting"></i><div class="cx-num">01 · DESIGN</div>
    <h5>Analysis strategy and systems design</h5>
    <p>Plan the analysis behind your study, and design how computation and wet-lab work feed each other in an iterative loop.</p>
  </div>
  <div class="cx-card">
    <i class="fa-solid fa-chart-line"></i><div class="cx-num">02 · ANALYSE</div>
    <h5>Analysis review and support</h5>
    <p>Independent review of your team's analyses, with hands-on support where it adds most.</p>
  </div>
  <div class="cx-card">
    <i class="fa-solid fa-ranking-star"></i><div class="cx-num">03 · PRIORITISE</div>
    <h5>Evidence for hit selection</h5>
    <p>Combine your own and public evidence, agree criteria upfront, and rank hits transparently.</p>
  </div>
  <div class="cx-card">
    <i class="fa-solid fa-seedling"></i><div class="cx-num">04 · SUSTAIN</div>
    <h5>Training and lab practice</h5>
    <p>Training, reproducible practices and playbooks, so your team runs the work.</p>
  </div>
</div>
<p class="cx-loop">Design → Analyse → Prioritise → Sustain: start at any stage.</p>


<blockquote class="cx-quote">
  As a newly established laboratory with limited manpower, we greatly benefited from Yuka's invaluable training and support, which accelerated the establishment of our bioinformatics workflows. Her rigorous approach to bioinformatics documentation and data management provided a robust framework for ensuring reproducibility, traceability, and long-term continuity. Under her guidance, we have gained greater confidence in the reliability and robustness of our bioinformatics pipelines.
  <footer>Assistant Professor Cheryl Lee, PhD, Department of Microbiology and Immunology, NUS</footer>
</blockquote>

<br />

---

<h4>For biotech and AI-for-biology companies</h4>

<p>Whether you're building an AI platform or your own discovery pipeline, I can act as your senior bioinformatics lead, helping your team turn data into results scientists trust.</p>

<div class="cx-pipe">
  <div class="cx-node"><i class="fa-solid fa-database"></i>Your data, pipeline or AI tool</div><span class="cx-arrow">→</span>
  <div class="cx-node cx-me"><i class="fa-solid fa-user-check"></i>Genomics expertise built in</div><span class="cx-arrow">→</span>
  <div class="cx-node"><i class="fa-solid fa-circle-check"></i>Results your team and users trust</div>
</div>

<div class="cx-tiles cx-tiles3">
  <div class="cx-tile"><i class="fa-solid fa-route"></i><p><b>Scientific / bioinformatics roadmap</b><br>Which workflows and data types to support, and in what order</p></div>
  <div class="cx-tile"><i class="fa-solid fa-clipboard-check"></i><p><b>Validation strategy</b><br>What "correct" looks like for each workflow, and how to demonstrate it</p></div>
  <div class="cx-tile"><i class="fa-solid fa-user-shield"></i><p><b>Expert review design</b><br>Where expert judgement matters most, and sensible defaults for non-experts</p></div>
  <div class="cx-tile"><i class="fa-solid fa-server"></i><p><b>Pipelines and infrastructure</b><br>Modular, reproducible pipelines that plug into internal analytics platforms, on cloud and on-prem compute (e.g. AWS, Nextflow, Jenkins)</p></div>
  <div class="cx-tile"><i class="fa-solid fa-dna"></i><p><b>Domain depth</b><br>High-throughput screens (CRISPR, RNAi), genomics and transcriptomics, oncology, drug discovery, privacy-preserving analytics, systems biology</p></div>
  <div class="cx-tile"><i class="fa-solid fa-people-arrows"></i><p><b>Human-in-the-loop AI</b><br>My particular interest: I prototype tools such as <a href="{{ '/projects/aifit/' | relative_url }}">AIFit</a> and <a href="https://github.com/yukapooka/target-evidence-agent">Target Evidence Agent</a> (in progress)</p></div>
</div>

<br />

---

<h4>Who you'd work with</h4>

<p><b>Yuka Suzuki, PhD</b>, independent consultant based in Singapore, working with teams worldwide.</p>

- PhD Computational Biology, Duke-NUS · MSc Cancer Biology, UCL · BSc Life Sciences (Biomedical Sciences), NUS
- 13 years in genomics and bioinformatics across academia, a biotech startup and a global genomics company
- **Illumina:** ML algorithm development for drug-target discovery; clinical genomics benchmarking; cloud, on-prem and privacy-preserving analytics platforms; bioinformatics software products at development, launch and support stages
- **Engine Biosciences:** scientific strategy, algorithm development and cloud infrastructure for an ML-powered combinatorial CRISPR screening platform; target-ranking frameworks
- 11 publications in cancer genomics · inventor on a patent for causal-gene variant detection

<p>For a 30-minute intro call, email me at <a href="mailto:yuka.w.suzuki@gmail.com?subject=Intro%20call">yuka.w.suzuki@gmail.com</a>.</p>

<div class="cx-btns">
  <a class="cx-btn cx-btn-primary" href="mailto:yuka.w.suzuki@gmail.com?subject=Consulting%20enquiry"><i class="fa-solid fa-envelope"></i> Email me</a>
  <a class="cx-btn" href="https://www.linkedin.com/in/suzukiyuka/"><i class="fa-brands fa-linkedin"></i> LinkedIn</a>
  <a class="cx-btn" href="https://scholar.google.com/citations?hl=en&user=lIh6QvUAAAAJ"><i class="fa-solid fa-graduation-cap"></i> Google Scholar</a>
</div>
