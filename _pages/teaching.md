---
layout: page
permalink: /teaching/
title: Teaching & Academic Services
description: Teaching, outreach, and academic service. Click a card to see each activity!
nav: true
nav_order: 3
---

<!-- pages/teaching.md -->
<!-- NOTE: this page works like /research/ (_pages/projects.md), but it reads the files in _teachings/.
     How to add a new activity:
       1. Create _teachings/NAME.md (copy _teachings/KAO_TA.md and edit it).
       2. Put its images in assets/img/teachings/NAME/.
       3. Keep "show_on_teaching: true" in its front matter and choose its "importance" (1 comes first). -->

<div class="projects">

<!-- NOTE: site.teachings = every file in _teachings/.
     "where" keeps only the files with show_on_teaching: true, so the theme's demo courses do not appear.
     "sort" orders the cards by their "importance" number. -->

{% assign visible_teachings = site.teachings | where: "show_on_teaching", true %}
{% assign sorted_teachings = visible_teachings | sort: "importance" %}

<!-- NOTE: projects.liquid is the theme's card (the same one used on /research/). It expects a variable
     named "project", so the loop variable must keep that name even though these are teaching activities.
     "row-cols-md-3" means three cards per row on a wide screen and "row-cols-1" one per row on a phone. -->

  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_teachings %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
