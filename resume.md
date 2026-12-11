---
layout: page
title: Resume
intro: From the business world to the classroom.
permalink: /resume/
class: resume
---
{% assign pdf = false %}
{% for file in site.static_files %}
  {% if file.path == '/assets/files/resume.pdf' %}{% assign pdf = true %}{% endif %}
{% endfor %}
{% if pdf %}
<p class="resume-download"><a class="button button-primary" href="{{ '/assets/files/resume.pdf' | relative_url }}">Download resume (PDF)</a></p>
{% endif %}

I made the transition to education from a lifetime in the business world. Born into a business family, I always thought that after school and athletics I would go into business, and I did. I tried this, and I tried that, again and again. Then the COVID-19 pandemic reintroduced me to coaching and team building, and I found that this is my true calling. I look forward to using those skills to educate the generations to come and make this a better world for all.

## Experience

<ul class="timeline">
  <li>
    <span class="when">2024 to present</span>
    <strong>Entrepreneurship Pathway Coordinator</strong>
    <span class="where">St. John Bosco High School, Bellflower, CA</span>
    <span class="note">Third year leading the Entrepreneurship Pathway. Teaches AP Business and Principles of American Democracy.</span>
  </li>
  <li>
    <span class="when">2024 to present</span>
    <strong>Assistant Water Polo Coach &amp; Assistant Swim Coach</strong>
    <span class="where">St. John Bosco High School, Bellflower, CA</span>
    <span class="note">2026 CIF Division 2 Champions, the first water polo championship in school history.</span>
  </li>
  <li>
    <span class="when">2022 to 2024</span>
    <strong>Assistant Water Polo &amp; Swim Coach</strong>
    <span class="where">Millikan High School, Long Beach, CA</span>
    <span class="note">Also completed student teaching at Millikan for the CSULB credential program.</span>
  </li>
  <li>
    <span class="when">2020 to 2022</span>
    <strong>Head Swim Coach, Assistant Water Polo Coach &amp; Substitute Teacher</strong>
    <span class="where">Orange Lutheran High School, Orange, CA</span>
    <span class="note">Swimmers broke more than seven school records.</span>
  </li>
  <li>
    <span class="when">2008 to 2011</span>
    <strong>Assistant Water Polo &amp; Swim Coach</strong>
    <span class="where">St. John Bosco High School, Bellflower, CA</span>
  </li>
</ul>

## Education

<ul class="degree-list">
  <li><strong>Teaching Credential</strong><span>California State University, Long Beach</span></li>
  <li><strong>MA, Sports Management</strong><span>California State University, Long Beach</span></li>
  <li><strong>BA, Political Science</strong><span>University of Washington</span></li>
</ul>

## Athletic highlights

- 2004 Australian National Water Polo League Champion, Brisbane Barracudas
- 1999 Youth National Water Polo Team
- California State University, Long Beach Water Polo, 1999–2002
- University of Washington Swim Team, 2003
- Two-time Washington State Swimming Champion
