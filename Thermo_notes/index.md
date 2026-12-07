---
layout: default
title: Thermodynamics notes
---

# Thermodynamics notes

This page separates Mark Kennedy's main lecture sequence from Ian Cullinane's supplemental thermodynamics notes.

<section aria-labelledby="my-thermo-notes">
  <p class="eyebrow">Ian Cullinane's notes</p>
  <h2 id="my-thermo-notes">Thermodynamics reference material</h2>
  <div class="notes-card-grid notes-card-grid-compact">
    <a class="notes-card notes-card-link" href="{{ '/Thermo_notes/Thermodynamics_Quick_Reference.html' | relative_url }}">
      <span class="notes-card-author">Reference</span>
      <h3>Complete course reference</h3>
      <p>Definitions and equations from all 23 lectures, from thermodynamic laws and cycles to statistical mechanics, phase changes, cooling, and radiation.</p>
      <strong>Open reference <span aria-hidden="true">→</span></strong>
    </a>
    <a class="notes-card notes-card-link" href="{{ '/Thermo_notes/Thermodynamic_Cycles.html' | relative_url }}">
      <span class="notes-card-author">Study guide</span>
      <h3>Thermodynamic cycles</h3>
      <p>Heat engines, Carnot efficiency, and ideal Otto, Diesel, Brayton, and Rankine cycles.</p>
      <strong>Open notes <span aria-hidden="true">→</span></strong>
    </a>
  </div>
</section>

<section aria-labelledby="mark-lecture-notes">
  <p class="eyebrow">Mark Kennedy's notes</p>
  <h2 id="mark-lecture-notes">Main lecture sequence</h2>
  <p>All numbered <strong>Lecture 1–23</strong> pages are Mark Kennedy's lecture notes.</p>

<label for="lecture-search">Search Mark Kennedy's lectures</label>
<input id="lecture-search" type="search" placeholder="e.g. heat capacity" aria-controls="lecture-list" aria-describedby="lecture-search-status">
<p id="lecture-search-status" role="status" aria-live="polite"></p>

<ul id="lecture-list" class="lecture-card-grid">
{% assign markdown_pages = site.pages | where_exp: "p", "p.path contains 'Thermo_notes/Lecture '" | where_exp: "p", "p.name contains '.md'" | sort: "nav_order" %}
{% for markdown_page in markdown_pages %}
<li class="lecture-card" data-search-content="{{ markdown_page.name | append: ' ' | append: markdown_page.content | escape }}">
  <a href="{{ markdown_page.url | relative_url }}">
    <span>Mark Kennedy · {{ markdown_page.name | split: ' ' | slice: 1 }}</span>
    <strong>{{ markdown_page.name | remove: ".md" | replace: "Lecture ", "" }}</strong>
  </a>
</li>
{% endfor %}
</ul>
</section>

<script src="{{ '/assets/js/lecture-search.js' | relative_url }}" defer></script>
