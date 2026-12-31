---
# One activity of the /teaching/ page (see _teachings/KAO_TA.md for the meaning of each field).
# This file becomes the page /teachings/Outreach/ and one card on /teaching/.
# Unlike the other pages, this one collects SEVERAL outreach activities, one section after another.
layout: page
title: "Outreach"
description: "Open observatory nights at Seoul National University and a mentoring talk at a high school."
# The ORIGINAL photos stay in _teachings/Outreach/ (not used by the site).
# The site uses smaller copies in assets/img/teachings/Outreach/.
# The thumbnail is a square crop of the telescope photo.
img: assets/img/teachings/Outreach/thumbnail.jpg
importance: 4
show_on_teaching: true
---

<!-- NOTE: how to add a new outreach activity to this page:
     1. Copy one whole section below, from its "## Title" line to the end of its photos.
     2. Change the title, the text and the photo file names (put the photos in assets/img/teachings/Outreach/).
     "## Title" makes a section heading (Markdown syntax). The line with three dashes (---) draws a
     horizontal line between two sections. -->

I believe that it is an important responsibility not only to explore my curiosity about supermassive black holes and nature, but also to share the findings, excitement, and joy with the public and students. With this belief, I have been steadily involved in outreach, mentoring, and tutoring for undergraduate students at my university (as a general physics and calculus tutor). Below are my recent outreach activities.

## Open Observatory Nights at Seoul National University

The Astronomy Program at Seoul National University runs an observatory with a 1 m reflecting telescope, and I volunteer as a presenter at its open observatory nights. Each night has two sessions of one hour. In each session, 30 to 40 members of the public observe two or three objects and listen to an explanation of the telescope.

I have volunteered at two nights so far. My role is to:

<!-- NOTE: [visible text]({{ '/path/' | relative_url }}) links to another page of this site.
     Here the links go to my research pages, which are the files in _projects/. -->

- help the operator prepare for the event,
- explain the observational targets of the night,
- introduce my black hole research. I introduced the [black hole seed problem]({{ '/projects/3_project/' | relative_url }}) and showed renderings from my [ray tracing project]({{ '/projects/1_project/' | relative_url }}).

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/teachings/Outreach/observatory_lobby_talk.jpg" alt="Explaining to visitors in the lobby of the observatory" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Explaining my research and the observational targets in the lobby of the observatory, before and after the observation.
</div>

<!-- NOTE: four tall photos in one row. "col-sm-3" makes each photo 3 of 12 columns wide (a quarter of the row)
     on a wide screen; on a phone they stack vertically.
     This theme only has the widths col-sm-2, 3, 4, 6, 8, 9, 10 and 12; other numbers (e.g. col-sm-5) do not work. -->
<div class="row justify-content-sm-center">
  <div class="col-sm-3 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Outreach/observatory_telescope.jpg" alt="The 1 m telescope under the open dome" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-3 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Outreach/observatory_dome_visitors.jpg" alt="Visitors around the telescope inside the dome" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-3 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Outreach/observatory_eyepiece_1.jpg" alt="A visitor looking through the eyepiece of the telescope" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-3 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Outreach/observatory_eyepiece_2.jpg" alt="A visitor looking through the eyepiece of the telescope" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  From left: the 1 m telescope under the open dome, visitors around the telescope during a session, and visitors looking through the eyepiece.
</div>

---

## Mentoring Talk at Seong Dong High School

I gave a 1.5 hour mentoring talk on career exploration and my research at Seong Dong High School, as a mentor in the natural sciences (physics, astronomy, and mathematics).

<!-- NOTE: _text_ (underscores around a word) makes italic text in Markdown. Here it marks a film title. -->

- I shared the imposter syndrome I experienced in high school and right after entering university, and how I overcame it by taking time to seriously explore what I like and setting my own goals.
- I introduced my current research on black hole ray tracing. I explained how the black hole image in _Interstellar_ is obtained and how relativistic effects shape this image.

I gave the talk wearing a T-shirt printed with an image that I obtained with my own ray tracing code. The students asked many questions about this topic, and it was a lot of fun!

<!-- NOTE: "col-sm-4" makes this photo a third of the row wide. Use col-sm-6 for a larger photo or col-sm-3 for a smaller one. -->
<div class="row justify-content-sm-center">
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/teachings/Outreach/highschool_talk.jpg" alt="Giving the mentoring talk in a classroom" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  During the talk at Seong Dong High School.
</div>
