---
layout: page
title: "How Far Can JWST Observe SMBHs?"
# "description" is the small text under the title on the /research/ card. It is also shown
# under the title at the top of this project page and used as the page summary for search engines.
description: "Can JWST observe more distant SMBHs beyond our current empirical horizon? Can light and heavy seed origins be distinguished at our horizon?"
# All images and PDFs of this project live in ONE folder: assets/img/projects/3_project/
# (same name as this file). To add a file, put it in that folder and refer to it as
# assets/img/projects/3_project/FILE_NAME. "img" below is the card thumbnail on /research/.
img: assets/img/projects/3_project/SMBH_thumbnail.jpg
importance: 3
category: work
show_on_research: true
---

<!-- NOTE: this first line is ordinary body text, so it has the same size as the paragraphs below.
     **text** makes text bold and [visible text](URL) makes a link (Markdown syntax). -->

**Paper:** Song, H., Jeon, J., Taylor, A., & Bromm, V., "Observing the First Supermassive Black Holes with JWST," submitted to ApJ. [arXiv:2611.39430](https://arxiv.org/abs/2611.39430)

I investigated how far JWST could detect and tentatively identify SMBHs through photometry and spectroscopy. I began this project by asking whether JWST could eventually distinguish light seed and heavy seed models, helping us understand how SMBHs formed. I was fortunate to work with Professor Volker Bromm during my exchange semester at UT Austin in 2025, and I remain grateful for his warm support and academic inspiration. I am also thankful for my wonderful collaborators.

Observations of quasars with masses above $10^7\,M_\odot$ at $z>6$ raise a puzzle: how could black holes that began as small stellar mass seeds grow so rapidly within the first billion years of the Universe? To address this puzzle, alternative heavy seed scenarios have been actively studied including direct collapse black holes. Although these models alleviate the black hole timing mystery, their growth and interaction with their surroundings may erase clues to a black hole’s initial seed, making it difficult to probe directly. Estimating JWST’s detection limits can help guide strategies for upcoming surveys.

**Photometric detectability**

I traced SMBH growth under different seed and accretion histories. I then applied a fiducial photometric sensitivity threshold to estimate the redshift horizon in three scenarios:

- Feedback regulated growth
- Light seed growth with continuous super Eddington accretion
- Direct collapse black holes, or heavy seeds, with continuous Eddington accretion

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid
       path="assets/img/projects/3_project/LS_sup_timeax.png"
       title="Example of SMBH growth from a light seed"
       class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Example of SMBH growth from a light seed. In this optimistic scenario, continuous super Eddington accretion allows the SMBH to reach $10^7\,M_\odot$ at a higher redshift.
</div>

**Spectroscopic identification**

Photometric detectability alone cannot confirm an AGN, so I also examined whether spectral features could provide an AGN signature. At $z>10$, H$\alpha$ and H$\beta$ shift beyond NIRSpec’s wavelength range. MIRI reaches longer wavelengths, but its sensitivity limits these lines for sources in the scenarios we modeled. I therefore examined high ionization lines such as $\mathrm{N\,V}\,\lambda1240$ as potential indirect AGN signatures.

Under our optimistic growth scenarios and adopted sensitivity assumptions, our estimates suggest that JWST may detect and identify SMBHs out to $z\sim16$, potentially probing them closer to their origin. Our paper is submitted to the Astrophysical Journal in November 2026!

<div class="caption">
  Thumbnail image: "Prehistoric Black Hole (Artist's Concept)" by NASA/JPL-Caltech (PIA12966),
  cropped to a square. See the
  <a href="https://science.nasa.gov/photojournal/prehistoric-black-hole-artists-concept/"
     target="_blank"
     rel="noopener">NASA image page</a>.
</div>
