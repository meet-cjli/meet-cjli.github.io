---
layout: faculty
permalink: /publications/
title: Publication Archive
description: Changjiang Li’s publications, grouped by year.
nav: true
nav_order: 1
---
<section class="publication-archive" aria-labelledby="archive-title">
  <a class="return-link" href="{{ '/' | relative_url }}#research">← Recent publications</a>
  <h1 id="archive-title">{{ page.title }}</h1>
  <p class="archive">See my <a href="https://scholar.google.com/citations?user={{ site.scholar_userid }}&amp;hl=en">Google Scholar profile</a> for the full list.</p>
  {% bibliography -f papers -T faculty-paper %}
</section>
