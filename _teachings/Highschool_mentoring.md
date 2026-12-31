---
# One activity of the /teaching/ page (see _teachings/KAO_TA.md for the meaning of each field).
# This file becomes the page /teachings/Highschool_mentoring/ and one card on /teaching/.
layout: page
title: "High School Research Mentoring"
description: "Mentor of three high school students in a mentoring program run by international science olympiad participants. Our exoplanet project won first place among the astronomy teams."
# The ORIGINAL photos and slide captures stay in _teachings/Highschool_mentoring/ (not used by the site).
# The site uses smaller copies in assets/img/teachings/Highschool_mentoring/. In those copies the
# students' names (name tags, name lines on slides and on the poster) are blurred.
img: assets/img/teachings/Highschool_mentoring/thumbnail.jpg
importance: 3
show_on_teaching: true
---

In 2023 I joined a mentoring and social contribution program hosted by the Korean Mathematical Society and the Korean Astronomical Society. There are several astronomy olympiads (IOAA, IAO, APAO, etc.), and I was selected for the Korean national team for APAO in 2019. In this program, students who competed in an international olympiad or were selected for a national team each take a team of three high school students from relatively rural areas, mentor them, and lead a research project with them.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/teachings/Highschool_mentoring/presentation_intro.jpg" alt="On stage with my three mentees at the closing ceremony" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Presenting on stage with my team, Team Venus, at the closing ceremony (Seoul National University, November 18, 2023).
</div>

**Lectures**

I gave five online astronomy lectures of one hour each. The topics included space exploration (such as the launch of space telescopes and Mars exploration projects) and cosmology.

**Research Project: Size and Orbit of an Exoplanet from Kepler Transit Data**

Considering the students' interests and background, I guided a research project to derive physical quantities of an exoplanet, such as its size and orbit, from Kepler transit data. The target was Kepler-103 c.

- I chose samples from the Kepler data where the transit is clearly observed, preprocessed them, and gave them to the students in a form they could work on in Excel.
- The students derived the size of the exoplanet and the radius of its orbit from the duration of the dimming during a transit, the period of the transits, and the change in brightness.
- The mentoring was supposed to be done on Zoom, but I also met the students in person and guided their research directly.

The analysis is based on two ideas, which the students explained in their slides below.

<!-- NOTE: $$ ... $$ writes a formula (LaTeX syntax). Inside a sentence it is shown inline. -->

1. **Planet radius.** When the planet passes in front of the star, it blocks a part of the star. The decrease in brightness gives the ratio of the two areas, $$\pi r^2 / \pi R_s^2 = (L_o - L_f) / L_o$$, where $$r$$ is the planet radius and $$R_s$$ is the stellar radius.
2. **Orbital radius.** Assuming a circular orbit that is much larger than the star, the ratio of the transit duration $$\tau$$ to the orbital period $$T$$ is the ratio of the stellar diameter to the circumference of the orbit, $$\tau : 2R_s = T : 2\pi x$$, where $$x$$ is the orbital radius.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Highschool_mentoring/slide_planet_radius.jpg" alt="Students' slide on how to derive the planet radius from the decrease in brightness" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Highschool_mentoring/slide_orbital_rad.jpg" alt="Students' slide on how to derive the orbital radius from the transit duration and the period" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  The students' slides on the method (in Korean). Left: planet radius. Right: orbital radius.
</div>

Each of the three students analyzed the same five transits and averaged the results. The planet radius they obtained agreed with the known value within about 8.5%. The orbital radius had a much larger error, and the students discussed its possible causes, such as reading the transit duration by eye and assuming an orbital inclination of 90°.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Highschool_mentoring/slide_data_analysis.jpg" alt="Students' slide with five transit light curves and the tables of their measurements" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Highschool_mentoring/presentation_analysis.jpg" alt="The students presenting their data analysis" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: the five transits and the students' measurements. Right: the students presenting this analysis.
</div>

**Result**

Our team was selected as first place among the astronomy teams, and both the mentor and the mentees received awards. As the representative astronomy team, we presented our project at the closing ceremony together with the top mathematics team.

<!-- NOTE: three photos in one row. All three have the same shape (3:4), so their heights match. -->
<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Highschool_mentoring/poster.jpg" alt="With my mentees in front of our poster" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Highschool_mentoring/award_ceremony.jpg" alt="At the award ceremony" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Highschool_mentoring/award_team.jpg" alt="With my mentees holding our award certificates" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: in front of our poster. Middle: at the award ceremony. Right: with our award certificates.
</div>
