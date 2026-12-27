---
layout: page
title: Teaching
order: 5
---
{% assign i = 0 %}
{% assign s1 = site.courses %}
{% for c in s1 %}
    {% assign i = i | plus: c.hours %}
{% endfor %}


{: style="text-align: justify" }
<!--
I currently teach for the [Laboratoire d’analyse et de mathématiques appliquées (LAMA)](https://lama.u-pem.fr/){:target="_blank" rel="noopener noreferrer"} of the université Paris-Est Créteil.
-->


### Invited graduate or research-level courses
<ul class="teaching-course-list teaching-course-list-invited">
  <li class="teaching-course">
    <div class="teaching-course-heading">
      <strong>An invitation to random assignment problems</strong>
    </div>
    <div class="teaching-course-details">
      29 July&ndash;4 August 2024 · AESIM-CIMPA Summer School “Probability with / on random graphs: trees, networks, dimers, assignments” · Nesin Mathematics Village, Turkey
    </div>
    <div class="teaching-course-links">
      <a class="teaching-course-link" href="https://sites.google.com/view/probabilityinturkey/main" target="_blank" rel="noopener noreferrer">School webpage</a>
      <a class="teaching-course-link" href="{{ site.baseurl }}assets/TD1-Nesin24.pdf" target="_blank" rel="noopener noreferrer">Exercise 1</a>
      <a class="teaching-course-link" href="{{ site.baseurl }}assets/TD2-Nesin24.pdf" target="_blank" rel="noopener noreferrer">Exercise 2</a>
      <a class="teaching-course-link" href="{{ site.baseurl }}assets/TD3-Nesin24.pdf" target="_blank" rel="noopener noreferrer">Exercise 3</a>
      <a class="teaching-course-link" href="{{ site.baseurl }}assets/TD4-Nesin24.pdf" target="_blank" rel="noopener noreferrer">Exercise 4</a>
    </div>
  </li>
</ul>

###  Regular Classes

Total teaching experience: roughly {{ i }} heqTD

Classes are grouped by academic year. Each course displays its level, institution, eqTD hours as well as my role in it.
{: style="font-size: .9em" }

<!--
Click on class name for details (beware, possibly in French!).
-->
{% assign sorted = site.courses | sort: 'classnumber' | reverse %}
{% assign grouped_courses = sorted | group_by: 'year' %}
{% for year_group in grouped_courses %}
  <section class="teaching-year-group">
    <h4 class="teaching-year-heading">{{ year_group.name }}</h4>
    <ul class="teaching-course-list">
      {% for course in year_group.items %}
      <li class="teaching-course">
        <a href="{{ course.url }}"><b>{{ course.title }}</b></a>
        <div class="teaching-course-details">
          {{ course.level }} &middot; {{ course.etab }}{% if course.hours %} &middot; {{ course.hours }}&nbsp;h{% endif %}{% if course.role %} &middot; {{ course.role }}{% endif %}
        </div>
        {% if course.cours_materials or course.results_pdf %}
        <div class="teaching-course-links">
          {% if course.cours_materials %}
          <a class="teaching-course-link" href="{{ course.cours_materials }}" target="_blank" rel="noopener noreferrer">Page ARCHE</a>
          {% endif %}
          {% if course.results_pdf %}
          <a class="teaching-course-link teaching-results-link" href="{{ course.results_pdf }}" target="_blank" rel="noopener noreferrer"><i class="fa fa-file-text-o" aria-hidden="true"></i> {{ course.results_label }}</a>
          {% endif %}
        </div>
        {% endif %}
      </li>
      {% endfor %}
    </ul>
  </section>
  {% endfor %}
