---
# One activity of the /teaching/ page = one file like this in _teachings/ (same idea as _projects/).
# This file becomes the page /teachings/KAO_TA/ and one card on /teaching/.
layout: page
title: "Korean Astronomy Olympiad (KAO)"
# "description" is the small text under the title on the /teaching/ card. It is also shown
# under the title at the top of this page.
description: "Teaching assistant for the national team training camps and core member of the KAO Problem Lab."
# Images: the ORIGINAL photos stay in _teachings/KAO_TA/ (not used by the site).
# The site uses smaller copies in assets/img/teachings/KAO_TA/ so that the page loads fast.
# To add a photo, put a resized copy (about 1600 px wide) in that assets folder and refer to it as
# assets/img/teachings/KAO_TA/FILE_NAME. "img" below is the card thumbnail on /teaching/ (a square image).
img: assets/img/teachings/KAO_TA/thumbnail.jpg
# "importance" sets the order of the cards on /teaching/ (1 comes first).
importance: 1
# Only files with "show_on_teaching: true" get a card on /teaching/ (see _pages/teaching.md).
show_on_teaching: true
---

In 2026 I worked for the Korean Astronomy Olympiad (KAO) in two roles: as a core member of the Problem Lab and as a teaching assistant for the national team training camps. My students were the five high school students of the Korean national team, who were preparing for the 19th International Olympiad on Astronomy and Astrophysics (IOAA) held in Hanoi, Vietnam, in fall 2026.

<!-- NOTE: a single photo. "col-sm-10" is the width (10 of 12 columns) and "justify-content-sm-center" centers it.
     figure.liquid is the theme's image helper: "path" is the image file and "zoomable=true" lets visitors click to enlarge. -->
<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/teachings/KAO_TA/lecture.jpg" alt="Giving a solution lecture to the national team students" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Giving a solution lecture at the national team training camp.
</div>

**Problem Lab (since May 2026)**

Since May 2026, I have been one of the two core members of the KAO Problem Lab.

- I developed theory and data analysis problems to prepare students for international competitions.
- I contributed to building a problem bank for domestic and international astronomy olympiad problems.

**National Team Training Camps (August and September 2026)**

I served as a teaching assistant at two camps: the one week national team summer training camp in August and the three day final national team training camp in September.

- I managed the schedule and took care of the students' daily life at the camps.
- I wrote mock test problems and made the exam papers by combining past olympiad problems with my own problems.
- I prepared, proctored, and graded 4 hour and 5 hour mock exams in theory, data analysis, and observation.
- I gave solution lectures after the exams.

<!-- NOTE: two photos side by side. Each "col-sm" takes half of the row; on a phone they stack vertically. -->
<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/KAO_TA/night_observation.jpg" alt="Students observing the night sky with small telescopes" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/KAO_TA/whiteboard.jpg" alt="Solving a problem with students on a whiteboard" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: night observation with small telescopes at the camp. Right: discussing a problem with the students on the whiteboard.
</div>

**A Gravitational Wave Data Analysis Problem**

For the mock exam of the final training camp, I wrote a data analysis problem that takes more than 4 hours to solve. It covers the whole process from locating a gravitational wave source to extracting its physical properties.

1. **Source localization.** Students locate the source using the differences in signal arrival time between detectors.
2. **Chirp mass in the observer frame.** I provided synthetic waveforms from a phenomenological waveform model (IMRPhenom family), which is built on analytic approximations and numerical relativity. Students plot how the frequency changes with time and derive the chirp mass in the observer frame.
3. **Redshift.** Students estimate the redshift of the source from the strain amplitude.
4. **Source mass.** Students apply basic Bayesian statistics to obtain the actual mass of the source from the chirp mass.

**Other Problems I Wrote**

I mainly wrote long and medium length theory and data analysis problems. Some examples are:

- **Planning a supernova observation.** Using the standardization relation of supernovae, students plan an observation while considering various effects, such as the redshift up to which a supernova can be detected under a given condition and the redshift range where the change of the light curve can be captured well enough.
- **Black hole mass from reverberation mapping.** Students measure a black hole mass using reverberation mapping with auto and cross correlation functions.
- **Basic principles of VLBI.**

**Result**

All five students won gold medals at IOAA 2026! According to the news article below, this is the first time that every member of the Korean delegation has won a gold medal.

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/KAO_TA/ioaa_2026_news.jpg" alt="News article: All Five Korean Delegates Win Gold at Astronomy Olympiad for the First Time" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Screenshot of a news article from The Asia Business Daily (October 6, 2026).
</div>
