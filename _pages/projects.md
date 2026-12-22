---
layout: page
title: projects
permalink: /projects/
description: Robots in the water and circuits on the bench, beyond my&nbsp;papers.
nav: true
nav_order: 2
---

{% comment %} Sections by the `category` in each project's front matter (field, undergraduate), each in `importance` order. {% endcomment %}
{% assign sorted_projects = site.projects | sort: "importance" %}
{% assign field_projects = sorted_projects | where: "category", "field" %}
{% assign lab_projects = sorted_projects | where: "category", "undergraduate" %}
{% assign own_talks = site.data.ihlab_seminars | where_exp: "s", "s.project != 'rails'" %}

<div class="projects">

<h2>Field work</h2>

<!-- One wide card per row: image on the left, text on the right -->
<div class="row row-cols-1">
  {% for project in field_projects %}
    {% include projects_horizontal.liquid %}
  {% endfor %}
</div>

<h2>Undergraduate research at IHLAB</h2>

<p class="prj-intro"><span class="nobr">Tech University of Korea</span>: {{ own_talks.size }}&nbsp;weekly lab seminars, <span class="nobr">Aug.&nbsp;2019 – Jul.&nbsp;2021</span>, from <span class="nobr">register-level</span> firmware to circuit boards I&nbsp;designed and brought&nbsp;up.</p>

<div class="row row-cols-1 row-cols-md-2">
  {% for project in lab_projects %}
    {% capture card %}{% include projects.liquid %}{% endcapture %}
    {{ card | replace: '<h2 class="card-title">', '<h3 class="card-title">' | replace: '</h2>', '</h3>' }}
  {% endfor %}
</div>

</div>

{% include glue_words.liquid root=".projects" %}
