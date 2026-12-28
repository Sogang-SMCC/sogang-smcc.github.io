---
layout: page
title: YES Symposium
description: Young Emerging Scientists in Computational Chemistry
permalink: /yes-symposium/
nav: true
nav_order: 5

organizers:
  - 서강대 성봉준 교수
  - 연세대 심은지 교수
  - 이화여대 김준수 교수
  - 한양대 김형준 교수

# Years before early_before (no speakers listed) are shown as compact one-line entries.
early_before: 2018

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

<p class="post-description yes-description"><span><b>Y</b>oung <b>E</b>merging <b>S</b>cientists in Computational Chemistry</span><span class="yes-since">Since 2012</span></p>

<p class="yes-organizers"><span class="yes-org-label">주최</span>{% for o in page.organizers %}<span class="yes-org">{{ o }}</span>{% unless forloop.last %}<span class="yes-org-sep"> · </span>{% endunless %}{% endfor %}</p>

{% assign now = site.time | date: '%Y%m' | plus: 0 %}
<div class="tl">
{% for s in page.symposia %}
  {% assign parts = s.date | split: '. ' %}
  {% assign y = parts[0] | plus: 0 %}
  {% assign m = parts[1] | remove: '.' | plus: 0 %}
  {% assign key = y | times: 100 | plus: m %}
  <div class="tl-item{% if y < page.early_before %} tl-compact{% endif %}{% if s.venue contains '서강' %} yes-sogang{% endif %}">
    <div class="tl-date">{{ s.date }}</div>
    <div class="tl-body">
      <div class="yes-venue-line">
        <span class="yes-venue">{{ s.venue }}</span>
        {% if key >= now %}<span class="yes-badge">예정</span>{% endif %}
        {% for l in s.links %}<a class="yes-link" href="{{ l.url }}" target="_blank" rel="noopener">{{ l.text }} ↗</a>{% endfor %}
      </div>
      {% if s.speakers %}
        <div class="yes-speakers"><span class="yes-label">초청 강연</span><ul>{% for sp in s.speakers %}<li>{{ sp }}</li>{% endfor %}</ul></div>
      {% endif %}
      {% for row in s.photos %}
        <div class="smcc-photo-row{% if row.size == 1 %} smcc-photo-big{% endif %}">
          {% for photo in row %}
            <div style="flex: {{ photo.r }} 1 0;">
              {% assign path = 'assets/img/smcc/yes/' | append: photo.f %}
              {% include figure.liquid path=path class="img-fluid rounded z-depth-1" alt=s.venue zoomable=true %}
            </div>
          {% endfor %}
        </div>
      {% endfor %}
    </div>
  </div>
{% endfor %}
</div>

<style>
  /* Header description is replaced by .yes-description (bold Y/E/S); front-matter description stays plain for meta tags */
  .post-header .post-description { display: none; }
  .post article > p.yes-description { line-height: 1.5; }
  .yes-description b { font-weight: 700; }
  :root { --yes-accent: #082d78; } /* SMCC logo navy: Sogang-hosted entries, upcoming badge */
  html[data-theme='dark'] { --yes-accent: #8fb0f0; }
  .yes-organizers, .tl { word-break: keep-all; }
  .yes-organizers { line-height: 1.8; margin-bottom: 0; text-align: right; font-weight: 700; }
  .yes-org-label { margin-right: 0.6rem; }
  .yes-org { white-space: nowrap; }
  .post article > p.yes-description { display: flex; flex-wrap: wrap; justify-content: space-between; column-gap: 1rem; }
  .yes-since { margin-left: auto; white-space: nowrap; }
  .yes-org-sep { font-weight: 300; color: var(--global-text-color-light); }
  @media (max-width: 576px) {
    /* wrapped line: no dangling separator, names spaced instead */
    .yes-organizers { display: flex; flex-wrap: wrap; justify-content: flex-end; column-gap: 0.9rem; }
    .yes-org-label { margin-right: 0; }
    .yes-org-sep { display: none; }
  }

  .tl { margin-top: 3rem; }
  /* Timeline: date | dot on a vertical line | venue, speakers, photos */
  .tl-item { display: grid; grid-template-columns: 5.5rem 1fr; column-gap: 1.5rem; }
  .tl-date { text-align: right; color: var(--global-text-color-light); font-size: 1.05rem; line-height: 1.75; white-space: nowrap; }
  .tl-body { position: relative; border-left: 2px solid var(--global-divider-color); padding: 0 0 2rem 1.5rem; }
  .tl-body::before {
    content: ''; position: absolute; left: -7px; top: 0.6rem; width: 12px; height: 12px; border-radius: 50%;
    background: var(--global-bg-color); border: 2px solid var(--global-text-color-light);
  }
  .yes-sogang .tl-body::before { background: var(--yes-accent); border-color: var(--yes-accent); }
  .tl-compact .tl-body { padding-bottom: 0.6rem; }
  .tl-compact .tl-date, .tl-compact .yes-venue { font-size: 1rem; }
  .tl-compact .tl-body::before { width: 8px; height: 8px; left: -5px; top: 0.6rem; }
  .tl-item:last-child .tl-body { border-left-color: transparent; }

  .yes-venue-line { display: flex; flex-wrap: wrap; align-items: baseline; gap: 0.6rem; }
  .yes-venue { font-size: 1.2rem; line-height: 1.6; }
  .yes-sogang .yes-venue { color: var(--yes-accent); font-weight: 500; }
  .yes-badge { font-size: 0.75rem; font-weight: 500; color: #fff; background: var(--yes-accent); border-radius: 999px; padding: 0.1rem 0.6rem; position: relative; top: -0.1rem; }
  html[data-theme='dark'] .yes-badge { color: #1c1c1d; }
  .yes-link { margin-left: auto; font-size: 0.95rem; }
  .yes-speakers { display: flex; gap: 0.8rem; line-height: 1.8; margin-top: 0.15rem; }
  .yes-label { font-weight: 700; white-space: nowrap; }
  .yes-speakers li { white-space: nowrap; }
  .yes-speakers ul { list-style: none; padding: 0; margin: 0; }
  .tl-body .smcc-photo-row { margin-top: 0.8rem; }
  @media (max-width: 576px) {
    .tl-item { grid-template-columns: 4.3rem 1fr; column-gap: 1rem; }
    .tl-date { font-size: 0.9rem; }
    .tl-body { padding-left: 1rem; }
    .tl-body .smcc-photo-big { width: 100%; }
  }
</style>
