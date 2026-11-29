---
layout: default
title: Data Structures & Algorithms handbook
subject: dsa
permalink: /dsa/
description: Quick revision notes for data structures, algorithms, Python templates, and coding interviews.
keywords: [DSA, algorithms, Python, coding interviews, algorithm complexity]
aliases: [DSA interview guide, algorithm patterns]
---
<div class="breadcrumb"><span>DSA handbook</span></div>
<header class="article-header">
  <h1>Data structures &amp; algorithms</h1>
  <p class="lead">Find the pattern, the Python, and the detail you forgot.</p>
</header>

<article class="prose">
  <p>
    <a class="text-icon" href="{{ '/' | relative_url }}">
      {%- include icons/arrow-left.html %} All CoreTrail subjects</a
    >
  </p>
  <div class="learning-route">
    <a class="route-link" href="{{ '/dsa/foundations/problem-contracts/' | relative_url }}">
      <strong class="text-icon">Start with the basics {% include icons/arrow-right.html %}</strong>
      <p>What do you return, and what does it cost?</p>
    </a>
    <a class="route-link" href="{{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}">
      <strong class="text-icon">Compare graph frontiers {% include icons/arrow-right.html %}</strong>
      <p>Use a queue, deque, or heap according to the edge costs.</p>
    </a>
    <a class="route-link" href="{{ '/dsa/practice/problem-index/' | relative_url }}">
      <strong class="text-icon">Work through problems {% include icons/arrow-right.html %}</strong>
      <p>Find a worked problem by topic or difficulty.</p>
    </a>
  </div>

  <h2 id="learning-paths">Quick revision</h2>
  <ul class="topic-list">
    <li>
      <a href="{{ '/dsa/practice/pattern-spotter/' | relative_url }}">Pattern Spotter</a>
      <span>Pick the technique before seeing the answer. Then try a <a href="{{ '/dsa/practice/problem-index/' | relative_url }}">worked problem</a> or a <a href="{{ '/dsa/practice/variant-revision/' | relative_url }}">follow-up</a>.</span>
    </li>
    <li>
      <a href="{{ '/dsa/practice/pattern-map/' | relative_url }}">Choose the right technique</a>
      <span>Look up a clue, check the constraint, and jump to the Python.</span>
    </li>
    <li>
      <a href="{{ '/dsa/foundations/complexity/' | relative_url }}">Big-O reference</a>
      <span>Check container operations, sorting, and algorithm costs.</span>
    </li>
    <li>
      <a href="{{ '/dsa/diagnosis/overview/' | relative_url }}">Diagnose a solution</a>
      <span>Find the smallest failing input or count what repeats.</span>
    </li>
  </ul>

  <p>For an ordered refresher, start with <a href="{{ '/dsa/foundations/overview/' | relative_url }}">foundations</a>, then go through <a href="{{ '/dsa/sequences/overview/' | relative_url }}">sequences</a>, <a href="{{ '/dsa/search/overview/' | relative_url }}">search</a>, and <a href="{{ '/dsa/recursive-search/overview/' | relative_url }}">recursion</a> before <a href="{{ '/dsa/trees/overview/' | relative_url }}">trees</a>, <a href="{{ '/dsa/graphs/overview/' | relative_url }}">graphs</a>, and <a href="{{ '/dsa/dynamic-programming/overview/' | relative_url }}">dynamic programming</a>.</p>

  <h2 id="chapters">Explore the chapters</h2>
  <div class="chapter-index">
    {% for chapter in site.data.chapters.dsa -%}
      {%- assign topics = site.dsa
        | where: 'chapter', chapter.id
        | where_exp: 'item', 'item.order > 0'
      -%}
      <a
        class="chapter-row"
        href="{{ '/dsa/' | append: chapter.id | append: '/overview/' | relative_url }}"
        ><span class="chapter-number" aria-hidden="true">{% include icons/arrow-right.html %}</span>
        <div>
          <strong>{{ chapter.title }}</strong>
          <p>{{ chapter.description }}</p>
        </div>
        <span class="count">{{ topics.size }} topics</span></a
      >
    {%- endfor %}
  </div>
</article>
