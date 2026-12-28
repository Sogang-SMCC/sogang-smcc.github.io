---
layout: page
title: YES Symposium
description: Young Emerging Scientists in Computational Chemistry (Since 2012)
permalink: /yes-symposium/
nav: true
nav_order: 5

organizers:
  - 서강대 성봉준 교수
  - 연세대 심은지 교수
  - 이화여대 김준수 교수
  - 한양대 김형준 교수

# Newest first. speakers: invited talks. links: optional {text, url}.
# photos: optional rows of {f, r} (files in assets/img/smcc/yes/, r = width / height),
# arranged as on the Pictures page — a one-photo row is shown large and centered.
# To add photos, put the files in assets/img/smcc/yes/ and add under an entry, e.g.
#    photos:
#      - [{ f: 2024-01-group.jpg, r: 1.5 }]                                   # large, centered
#      - [{ f: 2024-01-talk1.jpg, r: 1.333 }, { f: 2024-01-talk2.jpg, r: 1.333 }]  # side by side
symposia:
  - date: 2027. 1.
    venue: 서강대학교
  - date: 2026. 7.
    venue: 이화여자대학교
    speakers: [김민철 교수(숙명여대), 신동엽 교수(강원대)]
  - date: 2026. 2.
    venue: 연세대학교
    speakers: [김현우 교수(GIST), 정준영 교수(국민대)]
    links:
      - { text: Program Book, url: "https://drive.google.com/file/d/1s09hJKxc0v_pFkZnZhR8msD8-JOE5P82/view?usp=sharing" }
  - date: 2025. 2.
    venue: 이화여자대학교
    speakers: [김정민 교수(부산대), 김연준 교수(부경대)]
  - date: 2024. 1.
    venue: 서강대학교
    speakers: [신혜영 교수(충남대), 이승훈 교수(서울대)]
  - date: 2023. 1.
    venue: 연세대학교
    speakers: [김민호 교수(경희대), 조현우 교수(서울과기대)]
  - date: 2022. 1.
    venue: 온라인
    speakers: [한민우 박사(K-MEDI hub), 고경철 교수(전남대)]
  - date: 2021. 1.
    venue: 온라인
    speakers: [박재우 교수(충북대), 김형준 교수(한양대), 손창윤 교수(서울대)]
  - date: 2019. 2.
    venue: 서강대학교
    speakers: [장락우 교수(서울시립대)]
  - date: 2018. 6.
    venue: 연세대학교
    speakers: [이주용 교수(서울대)]
  - date: 2017. 2.
    venue: 하이원리조트
  - date: 2016. 12.
    venue: 곤지암리조트
  - date: 2016. 1.
    venue: 한솔오크밸리
  - date: 2015. 1.
    venue: 비발디파크
  - date: 2014. 2.
    venue: 하이원리조트
  - date: 2012. 11.
    venue: 서강대학교
---

{% include smcc_style.liquid %}

<p class="post-description yes-description"><b>Y</b>oung <b>E</b>merging <b>S</b>cientists in Computational Chemistry (Since 2012)</p>

<p class="yes-organizers"><b>주최</b>&nbsp; {{ page.organizers | join: " · " }}</p>

{% for s in page.symposia %}

<div class="yes-entry">
  <h3>{{ s.date }} {{ s.venue }}</h3>
  {% if s.speakers %}
  <p class="yes-speakers"><span class="yes-label">초청 강연</span> {{ s.speakers | join: ", " }}</p>
  {% endif %}
  {% if s.links %}
  <p class="yes-links">{% for l in s.links %}<a href="{{ l.url }}" target="_blank" rel="noopener">{{ l.text }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
  {% endif %}
  {% for row in s.photos %}
  <div class="smcc-photo-row{% if row.size == 1 %} smcc-photo-big{% endif %}">
    {% for photo in row %}
      <div style="flex: {{ photo.r }} 1 0;">
        {% assign path = 'assets/img/smcc/yes/' | append: photo.f %}
        {% assign alt = 'YES Symposium ' | append: s.date | append: ' ' | append: s.venue %}
        {% include figure.liquid path=path class="img-fluid rounded z-depth-1" alt=alt zoomable=true %}
      </div>
    {% endfor %}
  </div>
  {% endfor %}
</div>
{% endfor %}

<style>
  /* Header description is replaced by .yes-description (bold Y/E/S); front-matter description stays plain for meta tags */
  .post-header .post-description {
    display: none;
  }
  .post article > p.yes-description {
    line-height: 1.5;
  }
  .yes-description b {
    font-weight: 700;
  }
  .yes-organizers,
  .yes-entry {
    word-break: keep-all;
  }
  .yes-organizers {
    line-height: 1.8;
    margin-bottom: 0;
  }
  .yes-entry {
    margin-top: 2.5rem;
  }
  .yes-entry h3 {
    margin-bottom: 0.5rem;
  }
  .yes-speakers,
  .yes-links {
    line-height: 1.8;
    margin-bottom: 0;
  }
  .yes-label {
    font-weight: 700;
    margin-right: 0.4rem;
  }
</style>
