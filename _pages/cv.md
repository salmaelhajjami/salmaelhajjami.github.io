---
layout: archive
title: "Academic CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p class="cv-intro">A concise overview of my academic appointments, education, teaching, research, and service. This page reflects my current professional profile.</p>

## Academic appointments and leadership

- **Associate Professor of Computer Science**, Department of Computer Science, Faculty of Sciences, Ibn Zohr University, Agadir (2021–present).
- **Coordinator, Master’s Program in Software Engineering**, Center of Excellence, Faculty of Sciences, Agadir (2024–present).

## Previous professional experience

- **Visiting Researcher**, Computer Science, Image and Interaction Laboratory (L3I), University of La Rochelle, France (September–December 2019).
- **Research and Development Engineer**, Ministry of Interior, Morocco (2017–2021).

## Education

- **Ph.D. in Computer Science**, Faculty of Sciences and Techniques, Fez, Morocco (June 2021). Dissertation: *Machine Learning Technique for Credit Card Fraud Detection: Application in Imbalanced Big Data*. Distinction: Excellent with Honors.
- **Engineering Degree in Computer Science**, National School of Applied Sciences (ENSA), Fez, Morocco (July 2015).

## Teaching

At Ibn Zohr University, I teach algorithms, object-oriented programming in C++, advanced databases, Oracle PL/SQL, data science workflow, and introductory artificial intelligence.

My part-time teaching has also included web technologies and UML at ENSA in Fez; database management systems and information systems analysis and design at EST Guelmim; and agile project management at Polytechnique Universiapolis in Agadir.

## Research interests

- Machine learning for imbalanced data, fraud detection, and anomaly detection.
- Big data analytics and scalable intelligent systems.
- Semantic web technologies, multi-agent systems, IoT, and smart applications.
- Blockchain, AI security, and applications in fintech, health, and the environment.

## Editorial and scientific service

- Co-editor of six edited volumes published in 2024–2025 on AI security, AI and big data, digital health, cognitive machine intelligence, future communication systems, and AI startups.
- Reviewer for MDPI and Elsevier journals.
- **General Chair**, C2SA’24 (1st International Conference on Computing Systems and Smart Applications), Agadir, Morocco, June 7–8, 2024.
- **Organizing Committee Member**, ICACTCE’24 and ICDTA’24.

## Selected publications

Browse recent journal articles, conference papers, edited volumes, and book chapters below. For a broader publication record, see [Google Scholar](https://scholar.google.com/citations?user=YqXKkgIAAAAJ).

<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

## Talks

<ul>{% for post in site.talks reversed %}
  {% include archive-single-talk-cv.html %}
{% endfor %}</ul>
