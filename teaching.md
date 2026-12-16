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
<br/>

_29.07.24 - 04.08.24_ &nbsp; *An invitation to random assignment problems*  &nbsp; <span style="font-size: .8rem"></span><br/>

AESIM-CIMPA Summer School "Probability with / on random graphs:
trees, networks, dimers, assignments", Nesin Mathematics Village, Turkey<br/>
[**School webpage**](https://sites.google.com/view/probabilityinturkey/main){:target="_blank" rel="noopener noreferrer"}
{: style="font-size: 15px; margin-left: 170px;" }

Exercise sessions: [1]({{  site.baseurl }}assets/TD1-Nesin24.pdf){:target="_blank" rel="noopener noreferrer"}, [2]({{  site.baseurl }}assets/TD2-Nesin24.pdf){:target="_blank" rel="noopener noreferrer"}, [3]({{  site.baseurl }}assets/TD3-Nesin24.pdf){:target="_blank" rel="noopener noreferrer"}, [4]({{  site.baseurl }}assets/TD4-Nesin24.pdf){:target="_blank" rel="noopener noreferrer"}
{: style="font-size: 18px; margin-left: 170px;" }

###  Regular Classes

Total teaching experience: roughly {{ i }} heqTD

Classes are grouped by academic year; each course shows its level, institution, eqTD hours and my role in it.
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
      </li>
      {% endfor %}
    </ul>
  </section>
  {% endfor %}
