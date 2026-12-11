---
layout: homepage
study_notes:
  - title: "[Paper Review] Diffusion Posterior Sampling for General Noisy Inverse Problem"
    slug: DPS
    date: "2026-11-30"
    summary: Tweedie-based likelihood approximation and guidance under Gaussian and Poisson noise
    thumbnail: study-note-dps.svg
    thumbnail_alt: DPS study note teaser
  - title: "[Paper Review] Denoising Diffusion Probabilistic Models"
    slug: DDPM
    date: "2026-11-28"
    summary: Forward noising, reverse denoising, and the simplified noise-prediction objective
    thumbnail: study-note-ddpm.png
    thumbnail_alt: DDPM study note teaser
  - title: "[Paper Review] WISH: Wavefront Imaging Sensor with High Resolution"
    slug: WISH
    date: "2026-11-26"
    summary: High-resolution wavefront sensing and phase recovery
  - title: "[Paper Review] Minimalist Vision with Freeform Pixels"
    slug: minicam
    date: "2026-11-25"
    summary: Task-driven imaging with freeform pixels
  - title: "[Paper Review] Dirty Pixels: Towards End-to-end Image Processing and Perception"
    slug: DirtyPixels
    date: "2026-11-23"
    summary: Joint optimization of image processing and perception from raw sensor data
  - title: "[Paper Review] Flow Matching for Generative Modeling"
    slug: Flow-Matching
    date: "2026-08-19"
    summary: Training generative flows by learning velocity fields
---

## About Me

I am an undergraduate student at Korea University (Seoul), majoring in Biomedical Engineering and Electrical Engineering. I am currently an undergraduate researcher at the Medical Information Processing Laboratory, where I work on medical imaging, gamma-camera data processing, and learning-based methods for imaging and signal analysis.

My research interests lie in computational imaging, inverse problems, signal processing, and generative models. I am particularly interested in developing computational methods that leverage physical models and data-driven priors for reconstruction and inference from real-world measurements.

More broadly, I am interested in the co-design of hardware, computational algorithms, and artificial intelligence, with the goal of developing integrated imaging systems for scientific and biomedical applications.

I use this site to organize my research experience, projects, and study notes.

## Interests

- Computational Imaging
- Inverse Problems
- Generative Models
- Signal Processing
- Scientific & Biomedical AI

## News

- **[Jul 2026]** Launched this personal portfolio website.

## Projects

- <span class="project-title">Development of an Automated Pipeline to Generate Segmentation Maps for Gamma Camera Calibration Using Deep Learning</span><span class="project-summary">Developed an end-to-end automated pipeline for gamma-ray imaging calibration by integrating a U-Net-based peak detection model with a self- and cross-attention-based point set registration algorithm. The system automates the generation of segmentation maps, reducing calibration time from approximately 5 minutes of manual work to under 10 seconds while improving the efficiency and consistency of the gamma camera calibration process.</span>
- <span class="project-title">Generative Model-Based Background Signal Separation for Gamma Detectors and Radioisotope Identification</span><span class="project-summary"><em>In progress.</em></span>

## Honors & Awards

- **Excellence Award, Capstone Design** — College of Engineering, Korea University, Dec 2026. Project: *Do VLA Token Selectors See What Matters? An XAI Study*.
- **Academic Honors** — Korea University. Semester High Honors (3), Honors (3).

## Study Notes

<div class="publications study-notes">
<ol class="bibliography">
{% for note in page.study_notes %}
{% assign note_url = 'https://velog.io/@schnwn/' | append: note.slug %}
<li>
<div class="pub-row">
  {% if note.thumbnail %}
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 15px;padding-left: 15px;">
    <a href="{{ note_url }}" target="_blank" rel="noopener">
      <img src="{{ '/assets/img/' | append: note.thumbnail | relative_url }}" class="teaser img-fluid z-depth-1" alt="{{ note.thumbnail_alt | escape }}">
    </a>
  </div>
  {% endif %}
  <div class="col-sm-9" style="position: relative;padding-right: 15px;padding-left: 20px;">
    <div class="title"><a href="{{ note_url }}" target="_blank" rel="noopener">{{ note.title | escape }}</a></div>
    <div class="author">{{ note.summary | escape }}</div>
    <div class="periodical"><em>Velog, <time datetime="{{ note.date }}">{{ note.date | date: "%b %d, %Y" }}</time>.</em></div>
    <div class="links">
      <a href="{{ note_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">Read</a>
    </div>
  </div>
</div>
</li>
{% endfor %}
</ol>
</div>

[All posts on Velog](https://velog.io/@schnwn/posts)
