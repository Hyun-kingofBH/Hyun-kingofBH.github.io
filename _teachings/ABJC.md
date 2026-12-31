---
# One activity of the /teaching/ page (see _teachings/KAO_TA.md for the meaning of each field).
# This file becomes the page /teachings/ABJC/ and one card on /teaching/.
layout: page
title: "Astro Bachelor Journal Club (ABJC)"
description: "A weekly journal club of students from Seoul National University and KAIST. We thoroughly read and review one paper every week."
# The ORIGINAL slides stay in _teachings/ABJC/ (not used by the site).
# The site uses the files in assets/img/teachings/ABJC/: a copy of each PDF, one preview image
# per PDF (preview_*.jpg, one slide saved as an image) and the square card thumbnail.
img: assets/img/teachings/ABJC/thumbnail.jpg
importance: 2
show_on_teaching: true
---

The Astro Bachelor Journal Club (ABJC) is a team of 6 to 8 senior undergraduate and graduate students from Seoul National University and KAIST. Every week, we take turns to thoroughly read one paper and review it for the other members.

**Papers I Reviewed**

I have given >7 presentations (ongoing). For each paper, I gave a review of 1 to 1.5 hours and then took questions from the members. The papers I have reviewed so far are:

<!-- NOTE: [visible text](URL) makes a link (Markdown syntax). Links to other websites open in a new tab automatically.
     To add a paper, copy one line below (it starts with "- ") and change the authors, title, journal and arXiv number. -->

- P. Natarajan et al., "First Detection of an Overmassive Black Hole Galaxy UHZ1: Evidence for Heavy Black Hole Seed Formation from Direct Collapse," ApJL, 2024 ([arXiv:2308.02654](https://arxiv.org/abs/2308.02654))
- G. Sato-Polito, M. Zaldarriaga, and E. Quataert, "Evolution of SMBHs in light of PTA measurements: implications for growth by mergers and accretion," 2025 ([arXiv:2501.09786](https://arxiv.org/abs/2501.09786))
- R. Kannan et al., "Introducing the THESAN-ZOOM Project: Radiation-Hydrodynamic Simulations of High-Redshift Galaxies with a Multi-Phase Interstellar Medium," Open Journal of Astrophysics, 2025 ([arXiv:2502.20437](https://arxiv.org/abs/2502.20437))
- L. Z. Kelley, L. Blecha, and L. Hernquist, "Massive Black Hole Binary Mergers in Dynamical Galactic Environments," MNRAS, 2017 ([arXiv:1606.01900](https://arxiv.org/abs/1606.01900)). This review took two weeks because the paper is long.
- The Event Horizon Telescope Collaboration, "First M87 Event Horizon Telescope Results. I. The Shadow of the Supermassive Black Hole," ApJL, 2019 ([arXiv:1906.11238](https://arxiv.org/abs/1906.11238))
- A. Franchini et al., "Quasi-periodic eruptions from impacts between the secondary and a rigidly precessing accretion disc in an extreme mass-ratio inspiral system," A&A, 2023 ([arXiv:2304.00775](https://arxiv.org/abs/2304.00775))

**Selected Slides**

<!-- NOTE: <strong> makes text bold and <u> underlines it. style="color: ..." changes the text color;
     var(--global-theme-color) is the theme's accent color (the same color as links), so it fits
     both the light and the dark mode. To use another color, write e.g. style="color: orange". -->

My favorite reviews are the ones on MBHB mergers (Kelley+ 2017), the first M87 image, and quasi-periodic eruptions (QPEs). If you are curious about how our presentations go, <strong style="color: var(--global-theme-color)"><u>click a slide below</u></strong>. The full slides open as a PDF in a new tab. The slides include figures from the original papers and other references, and their sources are marked on the slides.

<!-- NOTE: three slide previews in one row (they stack vertically on a phone).
     <a href="..."> ... </a> makes everything inside it a link, here the preview image.
     target="_blank" opens the link in a new tab. A link to a file of this site does not do that
     by itself, so it is written here. rel="noopener" is a standard safety setting for new tabs.
     To add slides: copy the PDF to assets/img/teachings/ABJC/, save one slide as preview_NAME.jpg
     in the same folder, then copy one "col-sm" block below and change the two file names and the text. -->
<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    <a href="{{ '/assets/img/teachings/ABJC/ABJC_Kelley_2017_Hyun.pdf' | relative_url }}" target="_blank" rel="noopener">
      {% include figure.liquid loading="eager" path="assets/img/teachings/ABJC/preview_Kelley_2017.jpg" alt="A slide from my review of Kelley et al. 2017" class="img-fluid rounded z-depth-1" %}
    </a>
    <div class="caption">
      <a href="{{ '/assets/img/teachings/ABJC/ABJC_Kelley_2017_Hyun.pdf' | relative_url }}" target="_blank" rel="noopener">MBHB mergers (Kelley+ 2017)</a><br>
      May 20, 2026 · 62 slides
    </div>
  </div>
  <div class="col-sm mt-3 mt-md-0">
    <a href="{{ '/assets/img/teachings/ABJC/ABJC_EHT_2019.pdf' | relative_url }}" target="_blank" rel="noopener">
      {% include figure.liquid loading="eager" path="assets/img/teachings/ABJC/preview_EHT_2019.jpg" alt="A slide from my review of the first M87 Event Horizon Telescope paper" class="img-fluid rounded z-depth-1" %}
    </a>
    <div class="caption">
      <a href="{{ '/assets/img/teachings/ABJC/ABJC_EHT_2019.pdf' | relative_url }}" target="_blank" rel="noopener">First M87 image (EHT Collaboration 2019)</a><br>
      July 22, 2026 · 33 slides
    </div>
  </div>
  <div class="col-sm mt-3 mt-md-0">
    <a href="{{ '/assets/img/teachings/ABJC/ABJC_QPE_Franchini.pdf' | relative_url }}" target="_blank" rel="noopener">
      {% include figure.liquid loading="eager" path="assets/img/teachings/ABJC/preview_QPE_Franchini.jpg" alt="A slide from my review of Franchini et al. 2023" class="img-fluid rounded z-depth-1" %}
    </a>
    <div class="caption">
      <a href="{{ '/assets/img/teachings/ABJC/ABJC_QPE_Franchini.pdf' | relative_url }}" target="_blank" rel="noopener">QPEs (Franchini+ 2023)</a><br>
      September 29, 2026 · 39 slides
    </div>
  </div>
</div>

Each set of slides ends with an appendix, where I work out the derivations behind the key equations of the paper so that we can go through them together during the questions.
