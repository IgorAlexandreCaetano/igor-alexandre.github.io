---
layout: default
title: Mathematical notes
permalink: /notes/
math: true
---

<article class="note">
  <header><h1>{{ page.title | escape }}</h1></header>
  <div class="prose" markdown="1">

## A point intersecting itself

Let $$k$$ be a field and $$A=k[x]$$. The origin of the affine line corresponds to the quotient $$A\to k$$ sending $$x$$ to zero.

<p id="definition-1"><strong>Definition 1.</strong> The derived self-intersection of the origin is the homotopy pullback in this square of derived schemes.</p>

<figure class="diagram">
  <svg width="320" height="144" viewBox="0 0 320 144" role="img" aria-label="The derived self-intersection Z maps to two copies of Spec k, each mapping to the affine line by the origin inclusion.">
    <defs><marker id="tip" markerWidth="7" markerHeight="7" refX="6" refY="3" orient="auto"><path d="M0 0L6 3L0 6" fill="none" stroke="currentColor"/></marker></defs>
    <g text-anchor="middle" fill="currentColor">
      <text x="64" y="28">Z</text><text x="255" y="28">Spec k</text>
      <text x="64" y="132">Spec k</text><text x="255" y="132">𝔸¹</text>
    </g>
    <path d="M94 21H201 M64 42V99 M255 42V99 M118 125H221" stroke="currentColor" stroke-width="1.5" marker-end="url(#tip)"/>
  </svg>
  <figcaption>Both maps to the affine line pick out the origin.</figcaption>
</figure>

<p id="proposition-1"><strong>Proposition 1.</strong> The structure sheaf of this derived point has one copy of the field in each of homotopy degrees zero and one, and vanishes in higher degrees.</p>

**Proof.** Resolve one copy of the residue field by free modules.

$$
0\longrightarrow A\xrightarrow{x}A\longrightarrow k\longrightarrow 0.
$$

Tensor the two free terms with the other copy of $$k$$. Multiplication by $$x$$ becomes zero. Thus the underlying complex of $$k\otimes_A^{\mathbf L}k$$ has homology

$$
\operatorname{Tor}_i^A(k,k)=
\begin{cases}
k & i=0,1,\\
0 & i>1.
\end{cases}
$$

The ordinary intersection retains only degree zero. What happens for [two distinct points]({{ '/problems/' | relative_url }})?

## Further reading

Charles A. Weibel, *An Introduction to Homological Algebra*, Chapters 2 and 3.

  </div>
</article>
