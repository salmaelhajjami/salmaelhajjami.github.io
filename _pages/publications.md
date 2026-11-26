---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

<p class="publications-intro">Selected journal articles, conference papers, edited volumes, and book chapters on machine learning, fraud detection, imbalanced data, big data, blockchain, and applied AI. See my <a href="https://scholar.google.com/citations?user=YqXKkgIAAAAJ&amp;hl=fr&amp;oi=ao">Google Scholar profile</a> for the broader record.</p>

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
