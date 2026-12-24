---
layout: post
title: "Why does addition commute in a ring?"
description: "From counting dots to multiplying matrices, when does order matter?"
date: 2026-10-12 12:00:00 +0000
---

Two dots on the left, three on the right. If I swap the two groups, do I have to count them all over again?

<figure class="diagram">
  <svg aria-hidden="true" viewBox="0 0 300 92" width="300" height="92" fill="currentColor">
    <g fill="#a83c1a">
      <circle cx="19" cy="23" r="8"/><circle cx="41" cy="23" r="8"/>
      <circle cx="125" cy="69" r="8"/><circle cx="147" cy="69" r="8"/>
    </g>
    <circle cx="103" cy="23" r="8"/><circle cx="125" cy="23" r="8"/><circle cx="147" cy="23" r="8"/>
    <circle cx="19" cy="69" r="8"/><circle cx="41" cy="69" r="8"/><circle cx="63" cy="69" r="8"/>
    <path d="M72 16v14m-7-7h14m15 39v14m-7-7h14" stroke="currentColor" stroke-width="2"/>
    <text x="179" y="31">2 + 3 = 5</text>
    <text x="179" y="77">3 + 2 = 5</text>
  </svg>
  <figcaption>Two plus three and three plus two both give five.</figcaption>
</figure>

Nothing has appeared or disappeared. Only the order changed. Mathematicians say that addition **commutes** when swapping the two things we add always gives the same result.

## From five dots to a ring

A **ring** is a collection of objects with rules for adding and multiplying them. The integers, including zero and negative numbers, form a ring.

One of the rules for every ring is that addition commutes. If we use the letters *a* and *b* for any two elements of the ring, the rule looks like this.

<p class="equation" role="math" aria-label="a plus b equals b plus a"><i>a</i> + <i>b</i> = <i>b</i> + <i>a</i></p>

The word **any** matters. Our five dots illustrate one case. The reason we can write this equation for every pair in a ring is that the rule is part of the definition. If it fails even once, the collection with those operations isn’t a ring.

## What about multiplication?

With integers, swapping the factors works too. Three times two is still two times three. But a ring doesn’t have to obey that second rule.

For example, write four real numbers in two rows of two. That little square of numbers is a **matrix**. All such two-by-two matrices together form another ring.

A matrix like this can describe a turn or a stretch of the plane. Multiplying two matrices combines their actions. To see why order matters, picture an arrow one unit long pointing right, with its tail at the origin.

1. **Stretch, then turn.** Double all horizontal distances, then turn the arrow a quarter turn counterclockwise. It points up and is two units long.
2. **Turn, then stretch.** Turn the arrow first. It now points straight up, so doubling horizontal distances leaves its length at one unit.

<figure class="diagram">
  <img src="{{ '/assets/stretch.svg' | relative_url }}" alt="" width="454" height="255">
  <figcaption>Both arrows point up. The one stretched first is twice as long.</figcaption>
</figure>

The two products send the same arrow to different places, so they can’t be the same matrix. Matrix multiplication can depend on order, even though matrix addition always commutes.

<details>
  <summary>Try it with an arrow pointing up. What changes?</summary>
  <p>Stretching first leaves the vertical arrow alone. Turning it then gives a leftward arrow one unit long. Turning first puts the arrow on the horizontal axis, so the stretch makes it two units long. The longer arrow comes from the other order this time.</p>
</details>
