---
layout: default
permalink: /
title: "Hawes Social-Environmental Systems Research Group"
body_class: home
redirect_from:
  - /about/
  - /about.html
---
{% comment %} Homepage. Styles are in _sass/_home.scss; research areas come from _data/themes.yml; news comes from _posts. {% endcomment %}
{% include base_path %}

<main class="projects home">

<section class="home-hero">
<img src="{{ base_path }}/images/projects/smoke-tourism.jpg" srcset="{{ base_path }}/images/projects/smoke-tourism-900.jpg 900w, {{ base_path }}/images/projects/smoke-tourism.jpg 1920w" sizes="100vw" alt="The snow-covered Teton Range under a blue sky">
<div class="home-hero__body projects__wrap">
<h1>Human-Environmental Systems Lab</h1>
<p>We study sustainability, resilience, and justice in coupled natural-human systems at the University of Wyoming.</p>
<p class="home-hero__buttons"><a class="home-button" href="{{ base_path }}/research/">See our projects</a><a class="home-button home-button--outline" href="{{ base_path }}/lab-members/">Meet the team</a></p>
</div>
</section>

<section class="home-about projects__wrap">
<h2>Research for communities</h2>
<div>
<p class="home-about__lead">Our work draws on computing, geography, and engineering to understand how built, natural, and social systems interact, and how thoughtful design and policy can promote more equitable and resilient outcomes.</p>
<p>We are based at the <a href="https://www.uwyo.edu">University of Wyoming</a>, where lab PI Jake Hawes is jointly appointed in the <a href="https://www.uwyo.edu/cosc/">School of Computing</a> and the <a href="https://www.uwyo.edu/haub/">Haub School of Environment and Natural Resources</a>.</p>
</div>
</section>

<section class="home-areas projects__wrap" aria-label="Research areas">
{% for theme in site.data.themes %}
<a class="area-banner" href="{{ base_path }}/research/topics/#{{ theme.name | slugify }}">
<img src="{{ base_path }}{{ theme.home_image | default: theme.image }}" alt="" loading="lazy">
<span class="area-banner__text">
<span class="area-banner__title">{{ theme.home_title | default: theme.name }}</span>
<span class="area-banner__summary">{{ theme.home_description | default: theme.description }}</span>
</span>
</a>
{% endfor %}
</section>

<section class="home-news">
<div class="home-news__inner projects__wrap">
<div class="home-news__head">
<h2>News and updates</h2>
<a href="{{ base_path }}/blog-posts/">View all posts</a>
</div>
<ul>
{% for post in site.posts limit: 3 %}
<li><a class="post-row post-row--news" href="{{ base_path }}{{ post.url }}"><span class="post-row__date">{{ post.date | date: "%B %Y" }}</span><span class="post-row__title">{{ post.title }}</span></a></li>
{% endfor %}
</ul>
</div>
</section>

</main>
