---
layout: default
title: Data Structures & Algorithms handbook
subject: dsa
permalink: /dsa/
description: A Python handbook for learning algorithms, choosing interview patterns, and diagnosing slow or incorrect solutions.
keywords: [DSA, algorithms, Python, coding interviews, algorithm complexity]
aliases: [DSA interview guide, algorithm patterns]
---
<div class="breadcrumb"><span>DSA handbook</span></div>
<header class="article-header">
  <h1>Data structures &amp; algorithms</h1>
  <p class="lead">Choose an algorithm from the constraints, then explain why it works.</p>
</header>

<article class="prose">
  <p>
    <a class="text-icon" href="{{ '/' | relative_url }}">
      {%- include icons/arrow-left.html %} All CoreTrail subjects</a
    >
  </p>
  <p class="overview-intro">
    Work from input and output contracts through sequence scans, search, trees, graphs, and dynamic programming.
    Each chapter connects Python templates with sample outputs, constraints, and counterexamples.
  </p>
  <div class="learning-route">
    <a class="route-link" href="{{ '/dsa/foundations/problem-contracts/' | relative_url }}">
      <strong class="text-icon">Start with the basics {% include icons/arrow-right.html %}</strong>
      <p>State the contract and derive the cost of your solution.</p>
    </a>
    <a class="route-link" href="{{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}">
      <strong class="text-icon">Compare graph frontiers {% include icons/arrow-right.html %}</strong>
      <p>Use a queue, deque, or heap according to the edge costs.</p>
    </a>
    <a class="route-link" href="{{ '/dsa/practice/revision-drills/' | relative_url }}">
      <strong class="text-icon">Work through problems {% include icons/arrow-right.html %}</strong>
      <p>Choose a technique, then reveal the reasoning and expected output.</p>
    </a>
  </div>

  <h2 id="learning-paths">Choose a learning path</h2>
  <ul class="topic-list">
    <li>
      <a href="{{ '/dsa/foundations/overview/' | relative_url }}">Build problem-solving fluency</a>
      <span>
        Define what to return, use <a href="{{ '/dsa/sequences/overview/' | relative_url }}">sequence scans</a>,
        then move to <a href="{{ '/dsa/trees/overview/' | relative_url }}">trees</a>,
        <a href="{{ '/dsa/graphs/overview/' | relative_url }}">graphs</a>, and
        <a href="{{ '/dsa/dynamic-programming/overview/' | relative_url }}">dynamic programming</a>.
      </span>
    </li>
    <li>
      <a href="{{ '/dsa/practice/pattern-map/' | relative_url }}">Prepare for interviews</a>
      <span>
        Use the <a href="{{ '/dsa/practice/coverage-map/' | relative_url }}">topic map</a> or work through
        the <a href="{{ '/dsa/practice/variant-revision/' | relative_url }}">variant revision trail</a>.
      </span>
    </li>
    <li>
      <a href="{{ '/dsa/diagnosis/overview/' | relative_url }}">Diagnose a solution</a>
      <span>
        Find a small counterexample, check it against a reference, and measure which operation repeats.
      </span>
    </li>
  </ul>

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
