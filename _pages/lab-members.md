---
layout: default
title: "Lab Members"
permalink: /lab-members/
redirect_from:
  - /lab
  - /people
  - /team
---
{% comment %} People are listed in _data/members.yml. Styles are in _sass/_lab-members.scss. {% endcomment %}
{% include base_path %}
{% assign pi = site.data.members.pi %}

<main class="projects members">

<section class="page-banner">
<img src="{{ base_path }}/images/projects/ai-wyoming-by-wyoming.jpg" srcset="{{ base_path }}/images/projects/ai-wyoming-by-wyoming-900.jpg 900w, {{ base_path }}/images/projects/ai-wyoming-by-wyoming.jpg 1920w" sizes="100vw" alt="">
<div class="page-banner__body projects__wrap">
<h1>Lab members</h1>
<p>The people of the Human-Environmental Systems Lab at the University of Wyoming.</p>
</div>
</section>

<section class="lab-pi">
<div class="lab-pi__inner projects__wrap">
<img class="lab-pi__photo" src="{{ base_path }}{{ pi.photo }}" alt="Jake Hawes">
<div class="lab-pi__text">
<h2>{{ pi.name }}</h2>
<p class="member__role">Principal investigator<br>{{ pi.role }}</p>
<p>{{ pi.bio }}</p>
<p class="lab-pi__cv"><a class="lab-button" href="{{ base_path }}{{ pi.cv }}" target="_blank">View CV</a> <a href="{{ base_path }}{{ pi.cv }}" download>Download CV</a></p>
<p class="member__links">
<a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>
<a href="{{ site.author.googlescholar }}" target="_blank">Google Scholar</a>
<a href="{{ site.author.orcid }}" target="_blank">ORCID</a>
<a href="{{ site.author.researchgate }}" target="_blank">ResearchGate</a>
<a href="https://www.linkedin.com/in/{{ site.author.linkedin }}" target="_blank">LinkedIn</a>
<a href="https://github.com/{{ site.author.github }}" target="_blank">GitHub</a>
</p>
</div>
</div>
</section>

<section class="members__list projects__wrap">
<h2>Current members</h2>
{% for person in site.data.members.current %}{% include member.html person=person %}{% endfor %}
</section>

<section class="members__list projects__wrap">
<h2>Alumni</h2>
{% for person in site.data.members.alumni %}{% include member.html person=person %}{% endfor %}
</section>

<section class="lab-callout">
<div class="lab-callout__inner projects__wrap">
<div>
<h2>Join the lab</h2>
<p>We have no open positions right now, and expect to post some in spring 2027. Every opening will be listed here and on Jake’s LinkedIn. Until then, please don’t email about positions that haven’t been posted.</p>
</div>
<a class="lab-callout__button" href="https://www.linkedin.com/in/{{ site.author.linkedin }}" target="_blank">Follow on LinkedIn</a>
</div>
</section>

</main>
