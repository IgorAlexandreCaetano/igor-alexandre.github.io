---
layout: default
title: Problems
permalink: /problems/
math: true
---

<article class="note">
  <header><h1>{{ page.title | escape }}</h1></header>
  <div class="prose" markdown="1">

## When does the extra degree disappear?

Replace the second origin in [Proposition 1]({{ '/notes/' | relative_url }}#proposition-1) by the point $$x=a$$, for $$a\ne 0$$. Compute the derived intersection.

<details>
  <summary>First attempt</summary>
  <p>The ordinary intersection is empty. This computes degree zero, but the self-intersection example warns us to check the whole complex.</p>
</details>

<details>
  <summary>Solution</summary>
  <p>Tensor the free resolution of the origin with the residue field at the second point. The differential is now multiplication by the non-zero scalar <em>a</em>. It is an isomorphism, so both homology groups vanish.</p>
</details>

## A further question

Two coordinate axes meet at the origin of the affine plane. Does the derived intersection have a non-zero first homotopy group?

<details>
  <summary>Hint</summary>
  <p>Resolve the quotient by the first coordinate, then tensor with the quotient by the second. Is multiplication by the first coordinate still injective?</p>
</details>

  </div>
</article>
