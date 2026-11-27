---
title: "Python for coding interviews"
description: "Use Python's containers and iterators where their behavior fits the algorithm."
chapter: "python"
order: 0
sequence: 150
level: "Chapter overview"
nav_title: "Overview"
---

Choosing a container changes update cost, ownership, and ordering. Check which operation the main loop repeats, and what state it must keep between records.

| Problem signal | Template to try |
|---|---|
| Membership by key | dict or set |
| Queue with removal at the front | deque |
| Sort records with tied keys | Stable sort with an explicit key |
| Data larger than memory | Iterator and bounded state |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/python/container-costs/' | relative_url }}">Container costs &amp; record ordering</a><span>Watch shifting, slicing, and aliasing in a hot loop.</span></li>
<li><a href="{{ '/dsa/python/keyed-records/' | relative_url }}">Group records &amp; reconcile snapshots</a><span>Index by ID, resolve duplicates, and compare keyed state.</span></li>
<li><a href="{{ '/dsa/python/nested-and-streaming/' | relative_url }}">Nested records, parsing &amp; streaming</a><span>Choose stack depth, a parser, and the size of live state.</span></li>
</ul>
