---
title: "From the n-Sphere to the Smooth 4-Dimensional Poincaré Conjecture"
date: 2026-12-11
categories:
  - Topology
  - Mathematics
tags:
  - n-sphere
  - fundamental-group
  - homotopy-groups
  - exotic-spheres
  - connected-sum
  - seiberg-witten
  - yamabe-invariant
  - smooth-poincare-conjecture
share: true
read_time: true
excerpt: "The smooth 4-dimensional Poincaré conjecture asks whether every smooth homotopy 4-sphere is diffeomorphic to S⁴. The post covers the n-sphere, loop and homotopy-group tests, Θ₇ ≅ ℤ/28ℤ, connected sums, Seiberg–Witten equations, the Yamabe invariant, and the reported infinite family."
---

**Challenge to the reader:** Check that $x=(\tfrac12,\tfrac12,\tfrac{1}{\sqrt2})$ lies on $S^2$. Write a homotopy that shrinks a loop on $S^2$ to a point. Then, with $[M]$ a generator of $\Theta_7\cong\mathbb{Z}/28\mathbb{Z}$, compute $15[M]+14[M]$.

<style>
  mjx-container[jax="SVG"][display="true"] {
    overflow-x: auto;
    overflow-y: hidden;
    max-width: 100%;
  }
</style>

**The question.** A closed $n$-manifold is compact, has empty boundary, and is locally homeomorphic to $\mathbb{R}^n$. A smooth homotopy $n$-sphere is a smooth closed $n$-manifold with the homotopy groups of $S^n$. The smooth Poincaré conjecture in dimension $n$ is the implication

$$
M \text{ smooth homotopy } n\text{-sphere}\;\Longrightarrow\;M\cong_{\mathrm{smooth}}S^n.
$$

It holds for $n\le3$ and for $n=5,6$, and fails for $n=7$. Dimension $4$ is the remaining case. Manuscripts produced by OpenAI and [reported by Scientific American](https://www.scientificamerican.com/article/last-big-question-in-topology-solved-by-ai-through-infinite-hordes-of-exotic-spheres/) claim a disproof: infinitely many pairwise non-diffeomorphic smooth 4-manifolds homeomorphic to $S^4$. In the notation of this post the question and the claimed answer are

$$
\Theta_4=0\;?\qquad\text{claimed: }\Theta_4\text{ is infinite.}
$$

**Status of the statements.** Results attributed to Smale, Freedman, Perelman, Milnor, Kervaire–Milnor, Witten, and Schoen are established. Statements marked "reported" or "claimed" come from the manuscripts described in that article; the post does not use them as established theorems.

| Symbol | Meaning |
|--------|---------|
| $S^n$ | unit sphere in $\mathbb{R}^{n+1}$ |
| $B^{n+1}$ | closed unit ball; $\partial B^{n+1}=S^n$ |
| $\cong$ | homeomorphism |
| $\cong_{\mathrm{smooth}}$ | diffeomorphism |
| $\pi_k(X)$ | $k$-th homotopy group |
| $\Theta_n$ | oriented diffeomorphism classes of smooth homotopy $n$-spheres |
| $\sharp$ | connected sum |
| $[M]$ | class of $M$ in $\Theta_n$ |
| $M^{\sharp k}$ | connected sum of $k$ copies of $M$ |
| $\sigma(M)$ | Yamabe invariant |

---

## 1. The n-sphere and the ball it bounds

**Definition.**

$$
S^n=\lbrace x\in\mathbb{R}^{n+1}:\lVert x\rVert=1\rbrace,\qquad S^n=\partial B^{n+1},\qquad \dim S^n=n.
$$

The name counts the dimension of the surface, not of the ball it bounds. The equality $S^2=\partial B^3$ says that the surface of the ordinary 3-ball has dimension 2.

**Operation: read the dimension from the ambient space.**

1. $S^1\subset\mathbb{R}^2$: one equation in two variables gives a curve, dimension 1.
2. $S^2\subset\mathbb{R}^3$: one equation in three variables gives a surface, dimension 2.
3. $S^3\subset\mathbb{R}^4$: one equation in four variables gives dimension 3.

**Worked check.** For $x=(\tfrac12,\tfrac12,\tfrac{1}{\sqrt2})$,

$$
\lVert x\rVert^2=\tfrac14+\tfrac14+\tfrac12=1,
$$

so $x\in S^2$.

**Chart.** Remove the north pole $N=(0,\dots,0,1)$. Stereographic projection and its inverse are

$$
\sigma(x)=\frac{(x_1,\dots,x_n)}{1-x_{n+1}},\qquad
\sigma^{-1}(u)=\left(\frac{2u}{1+\lVert u\rVert^2},\ \frac{\lVert u\rVert^2-1}{1+\lVert u\rVert^2}\right).
$$

The inverse is an operation on $u\in\mathbb{R}^n$: scale $u$ by $2/(1+\lVert u\rVert^2)$ and set the last coordinate to $(\lVert u\rVert^2-1)/(1+\lVert u\rVert^2)$. Its image lies on $S^n$, because

$$
\left\lVert\sigma^{-1}(u)\right\rVert^2=\frac{4\lVert u\rVert^2+(\lVert u\rVert^2-1)^2}{(1+\lVert u\rVert^2)^2}=1.
$$

Two charts, one at each pole, cover the sphere. Each chart is a homeomorphism onto $\mathbb{R}^n$, which is the local model required of an $n$-manifold.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 430" role="img" aria-labelledby="fig1-title fig1-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig1-title">The ladder of spheres S0, S1, S2, S3 with defining equations</title>
  <desc id="fig1-desc">Four panels show S0 as two points on a line, S1 as a circle, S2 as the surface of a ball with latitude and longitude lines, and S3 as a schematic of nested dashed circles. Each panel gives the equation and the dimension. A strip at the bottom records that S n is the boundary of the ball B n plus 1 and has dimension n.</desc>
  <defs>
    <radialGradient id="fig1-ball" cx="35%" cy="30%" r="72%">
      <stop offset="0%" stop-color="#7dd3fc"/>
      <stop offset="55%" stop-color="#2563eb"/>
      <stop offset="100%" stop-color="#0b2a5b"/>
    </radialGradient>
    <linearGradient id="fig1-strip" x1="0" y1="0" x2="900" y2="0" gradientUnits="userSpaceOnUse">
      <stop offset="0" stop-color="#0e1a2e"/>
      <stop offset="1" stop-color="#12233d"/>
    </linearGradient>
  </defs>
  <rect x="1" y="1" width="898" height="428" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="40" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">Sⁿ = { x ∈ ℝⁿ⁺¹ : ‖x‖ = 1 }</text>
  <text x="450" y="64" text-anchor="middle" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">one equation in n + 1 variables; the solution set has dimension n</text>

  <g>
    <line x1="75" y1="200" x2="165" y2="200" stroke="#334155" stroke-width="3" stroke-linecap="round"/>
    <circle cx="98" cy="200" r="8" fill="#f472b6"/>
    <circle cx="142" cy="200" r="8" fill="#f472b6"/>
    <text x="120" y="118" text-anchor="middle" fill="#f9a8d4" font-size="17" font-weight="700" font-family="Source Sans Pro, sans-serif">S⁰</text>
    <text x="120" y="288" text-anchor="middle" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">x² = 1</text>
    <text x="120" y="312" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">two points · dim 0</text>
  </g>

  <g>
    <circle cx="330" cy="200" r="56" fill="none" stroke="#38bdf8" stroke-width="5"/>
    <circle cx="330" cy="200" r="3" fill="#7dd3fc"/>
    <line x1="330" y1="200" x2="386" y2="200" stroke="#7dd3fc" stroke-width="1.4" stroke-dasharray="3 3"/>
    <text x="360" y="194" fill="#7dd3fc" font-size="11" font-family="Source Sans Pro, sans-serif">1</text>
    <text x="330" y="118" text-anchor="middle" fill="#7dd3fc" font-size="17" font-weight="700" font-family="Source Sans Pro, sans-serif">S¹</text>
    <text x="330" y="288" text-anchor="middle" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">x² + y² = 1</text>
    <text x="330" y="312" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">circle · dim 1</text>
  </g>

  <g>
    <circle cx="540" cy="200" r="62" fill="url(#fig1-ball)" stroke="#60a5fa" stroke-width="2"/>
    <ellipse cx="540" cy="200" rx="62" ry="20" fill="none" stroke="#e0f2fe" stroke-opacity="0.5" stroke-width="1.3"/>
    <ellipse cx="540" cy="200" rx="20" ry="62" fill="none" stroke="#e0f2fe" stroke-opacity="0.35" stroke-width="1.3"/>
    <text x="540" y="118" text-anchor="middle" fill="#93c5fd" font-size="17" font-weight="700" font-family="Source Sans Pro, sans-serif">S²</text>
    <text x="540" y="288" text-anchor="middle" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">x² + y² + z² = 1</text>
    <text x="540" y="312" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">surface of B³ · dim 2</text>
  </g>

  <g>
    <circle cx="750" cy="200" r="62" fill="none" stroke="#a78bfa" stroke-width="3" stroke-dasharray="7 5"/>
    <circle cx="750" cy="200" r="44" fill="none" stroke="#38bdf8" stroke-width="2.5" stroke-dasharray="5 5"/>
    <circle cx="750" cy="200" r="26" fill="none" stroke="#f472b6" stroke-width="2" stroke-dasharray="3 4"/>
    <circle cx="750" cy="200" r="4" fill="#f472b6"/>
    <text x="750" y="118" text-anchor="middle" fill="#c4b5fd" font-size="17" font-weight="700" font-family="Source Sans Pro, sans-serif">S³</text>
    <text x="750" y="288" text-anchor="middle" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">x² + y² + z² + w² = 1</text>
    <text x="750" y="312" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">schematic · dim 3</text>
  </g>

  <rect x="35" y="344" width="830" height="62" rx="12" fill="url(#fig1-strip)" stroke="#243447"/>
  <text x="55" y="372" fill="#7dd3fc" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">∂Bⁿ⁺¹ = Sⁿ</text>
  <text x="55" y="393" fill="#fde68a" font-size="14" font-family="Source Sans Pro, sans-serif">dim Sⁿ = n</text>
  <text x="250" y="372" fill="#cbd5e1" font-size="12.5" font-family="Source Sans Pro, sans-serif">S² is the surface of the 3-ball B³, so dim S² = 2.</text>
  <text x="250" y="393" fill="#cbd5e1" font-size="12.5" font-family="Source Sans Pro, sans-serif">S³ is the surface of the 4-ball B⁴, so dim S³ = 3.</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 1.</em> Each sphere is the boundary of the next ball. The ambient space grows by one coordinate, the dimension of the sphere grows by one, and the equation always has the form ‖x‖ = 1. Read the labels left to right: points, circle, surface, 3-dimensional surface.</figcaption>
</figure>

---

## 2. The loop test and the fundamental group

**Definitions.** A loop in $X$ based at $x_0$ is a continuous map

$$
\alpha:[0,1]\to X,\qquad \alpha(0)=\alpha(1)=x_0.
$$

A homotopy from $\alpha$ to $\beta$ is a continuous map

$$
H:[0,1]\times[0,1]\to X,\qquad H(0,t)=\alpha(t),\quad H(1,t)=\beta(t),\quad H(s,0)=H(s,1)=x_0.
$$

The homotopy classes of loops based at $x_0$, with concatenation as multiplication, form the fundamental group $\pi_1(X,x_0)$. A space is simply connected when $\pi_1(X)=0$.

**Operation: contract a loop on $S^n$.** Choose a point $p$ not on the loop; for $n\ge2$ a compact curve cannot fill $S^n$. In the chart $S^n\setminus\lbrace p\rbrace\cong\mathbb{R}^n$ the loop becomes a closed curve $\eta$, and scaling contracts it:

$$
H(s,t)=(1-s)\,\eta(t).
$$

For a loop through the north pole $N$ that avoids the antipode of $N$, the same contraction is written in geodesic normal coordinates at $N$:

$$
H(s,t)=\exp_N\left((1-s)\exp_N^{-1}\alpha(t)\right).
$$

- $s=0$: $H(0,t)=\alpha(t)$.
- $s=1$: $H(1,t)=N$ for every $t$.
- $t=0$: $H(s,0)=N$ for every $s$, so the basepoint is fixed.

The factor $1-s$ sends every tangent vector to zero. A free null-homotopy of a loop gives a based null-homotopy at any point of the loop, so the based class is trivial as well. Therefore $[\alpha]=0$ and

$$
\pi_1(S^2)=0.
$$

**Operation: test a loop on the torus.** Write $T^2=\mathbb{R}^2/\mathbb{Z}^2$ and take

$$
\alpha(t)=(t,0)\bmod\mathbb{Z}^2,\qquad \tilde\alpha(t)=(t,0).
$$

A null-homotopy of $\alpha$ would lift to a homotopy from $\tilde\alpha$ to a constant path. The endpoint of the lift would not move, so it would satisfy

$$
\tilde\alpha(1)=\tilde\alpha(0).
$$

But

$$
\tilde\alpha(1)-\tilde\alpha(0)=(1,0)-(0,0)=(1,0)\neq(0,0).
$$

Hence $\alpha$ is not null-homotopic, and

$$
\pi_1(T^2)\cong\mathbb{Z}\oplus\mathbb{Z}.
$$

**Poincaré's original test (1904).** If $M^3$ is a closed 3-manifold with $\pi_1(M)=0$, is $M\cong S^3$? The answer is yes (Perelman, 2002–2003).

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 460" role="img" aria-labelledby="fig2-title fig2-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig2-title">Loop contraction on the sphere compared with a non-contractible loop on the torus</title>
  <desc id="fig2-desc">Left: a sphere with latitude loops drawn in amber, pink and green, shrinking toward the north pole N. The result is pi one of S two equals zero. Right: a torus with a cyan loop around the central hole and a pink meridian loop around the tube. Neither can contract, and pi one of the torus is Z plus Z. A middle label separates the two cases.</desc>
  <defs>
    <radialGradient id="fig2-ball" cx="35%" cy="30%" r="72%">
      <stop offset="0%" stop-color="#7dd3fc"/>
      <stop offset="55%" stop-color="#2563eb"/>
      <stop offset="100%" stop-color="#0b2a5b"/>
    </radialGradient>
  </defs>
  <rect x="1" y="1" width="898" height="458" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="36" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">The loop test on the sphere and on the torus</text>

  <g>
    <circle cx="235" cy="235" r="125" fill="url(#fig2-ball)" stroke="#60a5fa" stroke-width="2"/>
    <ellipse cx="235" cy="235" rx="125" ry="45" fill="none" stroke="#e0f2fe" stroke-opacity="0.15" stroke-width="1.2"/>
    <ellipse cx="235" cy="235" rx="45" ry="125" fill="none" stroke="#e0f2fe" stroke-opacity="0.15" stroke-width="1.2"/>
    <ellipse cx="235" cy="235" rx="125" ry="35" fill="none" stroke="#fbbf24" stroke-width="3"/>
    <ellipse cx="235" cy="154.7" rx="95.8" ry="26.8" fill="none" stroke="#f472b6" stroke-width="2.6"/>
    <ellipse cx="235" cy="126.8" rx="62.5" ry="15.6" fill="none" stroke="#4ade80" stroke-width="2.3"/>
    <circle cx="235" cy="110" r="5" fill="#ef4444"/>
    <text x="252" y="108" fill="#fca5a5" font-size="12" font-family="Source Sans Pro, sans-serif">N</text>
    <text x="235" y="88" text-anchor="middle" fill="#93c5fd" font-size="16" font-weight="700" font-family="Source Sans Pro, sans-serif">S²</text>
    <text x="360" y="170" fill="#cbd5e1" font-size="11.5" font-family="Source Sans Pro, sans-serif">H(s, ·) shrinks</text>
    <text x="360" y="186" fill="#cbd5e1" font-size="11.5" font-family="Source Sans Pro, sans-serif">the loop to N</text>
    <text x="235" y="392" text-anchor="middle" fill="#4ade80" font-size="18" font-weight="700" font-family="Source Sans Pro, sans-serif">π₁(S²) = 0</text>
    <text x="235" y="414" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">every loop contracts to a point</text>
  </g>

  <text x="450" y="240" text-anchor="middle" fill="#64748b" font-size="18" font-weight="700" font-family="Source Sans Pro, sans-serif">vs.</text>

  <g>
    <ellipse cx="665" cy="235" rx="125" ry="68" fill="#111a2b" stroke="#fbbf24" stroke-width="2.5"/>
    <ellipse cx="665" cy="235" rx="50" ry="27" fill="#0b1220" stroke="#fbbf24" stroke-width="2"/>
    <ellipse cx="665" cy="235" rx="118" ry="62" fill="none" stroke="#38bdf8" stroke-width="3.5"/>
    <ellipse cx="580" cy="235" rx="14" ry="30" fill="none" stroke="#f472b6" stroke-width="3.5"/>
    <text x="665" y="145" text-anchor="middle" fill="#fcd34d" font-size="16" font-weight="700" font-family="Source Sans Pro, sans-serif">T²</text>
    <text x="665" y="240" text-anchor="middle" fill="#64748b" font-size="12" font-family="Source Sans Pro, sans-serif">hole</text>
    <line x1="720" y1="308" x2="720" y2="298" stroke="#38bdf8" stroke-width="1.2"/>
    <text x="720" y="322" text-anchor="middle" fill="#7dd3fc" font-size="12.5" font-family="Source Sans Pro, sans-serif">equator (1, 0)</text>
    <line x1="626" y1="314" x2="594" y2="272" stroke="#f472b6" stroke-width="1.2"/>
    <text x="530" y="320" fill="#f9a8d4" font-size="12.5" font-family="Source Sans Pro, sans-serif">meridian (0, 1)</text>
    <text x="665" y="392" text-anchor="middle" fill="#f472b6" font-size="18" font-weight="700" font-family="Source Sans Pro, sans-serif">π₁(T²) ≅ ℤ ⊕ ℤ</text>
    <text x="665" y="414" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">the meridian is stuck on the tube</text>
  </g>

  <text x="450" y="440" text-anchor="middle" fill="#64748b" font-size="11.5" font-family="Source Sans Pro, sans-serif">A null-homotopy of (t, 0) would give a closed lift to ℝ²; the lift ends at (1, 0) ≠ (0, 0).</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 2.</em> The sphere has no hole, so the latitude loops can shrink to the pole; the map H(s, t) is the contraction. The torus has two independent loops: the equator goes around the central hole, the meridian goes around the tube. The equator is blocked by the hole; the meridian wraps the tube and cannot be removed. Their classes (1, 0) and (0, 1) generate ℤ ⊕ ℤ.</figcaption>
</figure>

**Challenge 1.** On the torus, give the loop that represents $(0,1)$ and explain why the lifting argument rules out a null-homotopy for it.

---

## 3. Higher homotopy groups and the homotopy-sphere condition

**Definition.** The $k$-th homotopy group is the set of homotopy classes of maps from the $k$-sphere:

$$
\pi_k(X)=[S^k,X].
$$

For the spheres themselves,

$$
\pi_k(S^n)=0\ \ (k<n),\qquad \pi_n(S^n)\cong\mathbb{Z}.
$$

The group $\pi_n(S^n)$ is isomorphic to $\mathbb{Z}$ through the degree of a map: the map $S^n\to S^n$ wraps the sphere an integer number of times.

**Definition.** A closed $n$-manifold $M$ is a homotopy $n$-sphere when

$$
\pi_k(M)=0\ \ (0<k<n),\qquad \pi_n(M)\cong\mathbb{Z}.
$$

**Operation: check $M=S^4$.** Here $n=4$, so the condition is

$$
\pi_1(S^4)=\pi_2(S^4)=\pi_3(S^4)=0,\qquad \pi_4(S^4)\cong\mathbb{Z}.
$$

All four values are read from the column $n=4$ in Figure 3: three zeros above the diagonal entry $\mathbb{Z}$.

**Generalized Poincaré theorem.** In the topological category,

$$
M\simeq S^n\;\Longrightarrow\;M\cong S^n,
$$

with Smale for $n\ge5$, Freedman for $n=4$, and Perelman for $n=3$. This is the theorem in the *topological* category. The smooth version in dimension 4 is the question of this post.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 450" role="img" aria-labelledby="fig3-title fig3-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig3-title">Table of homotopy groups of spheres for k and n from 1 to 4</title>
  <desc id="fig3-desc">A four by four grid of rounded tiles. Rows are k and columns are n. Entries with k less than n are zero, entries on the diagonal are Z, and entries with k greater than n are unstable groups such as Z and Z over two. The n equals 4 column is outlined: it contains three zeros followed by Z.</desc>
  <rect x="1" y="1" width="898" height="448" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="36" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">πₖ(Sⁿ): zeros where k &lt; n, ℤ where k = n</text>
  <text x="450" y="60" text-anchor="middle" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">the n = 4 column is the data in the homotopy 4-sphere test</text>

  <rect x="697" y="118" width="116" height="252" rx="14" fill="#0b2233" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="6 4"/>
  <text x="755" y="108" text-anchor="middle" fill="#7dd3fc" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">n = 4</text>
  <text x="380" y="108" text-anchor="middle" fill="#94a3b8" font-size="14" font-family="Source Sans Pro, sans-serif">n = 1</text>
  <text x="505" y="108" text-anchor="middle" fill="#94a3b8" font-size="14" font-family="Source Sans Pro, sans-serif">n = 2</text>
  <text x="630" y="108" text-anchor="middle" fill="#94a3b8" font-size="14" font-family="Source Sans Pro, sans-serif">n = 3</text>
  <text x="305" y="155" text-anchor="middle" fill="#94a3b8" font-size="14" font-family="Source Sans Pro, sans-serif">k = 1</text>
  <text x="305" y="220" text-anchor="middle" fill="#94a3b8" font-size="14" font-family="Source Sans Pro, sans-serif">k = 2</text>
  <text x="305" y="285" text-anchor="middle" fill="#94a3b8" font-size="14" font-family="Source Sans Pro, sans-serif">k = 3</text>
  <text x="305" y="350" text-anchor="middle" fill="#94a3b8" font-size="14" font-family="Source Sans Pro, sans-serif">k = 4</text>

  <g font-family="Source Sans Pro, sans-serif" font-size="15" font-weight="700" text-anchor="middle">
    <rect x="330" y="128" width="100" height="44" rx="10" fill="#2a2109" stroke="#fbbf24"/><text x="380" y="156" fill="#fde68a">ℤ</text>
    <rect x="455" y="128" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="505" y="156" fill="#64748b">0</text>
    <rect x="580" y="128" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="630" y="156" fill="#64748b">0</text>
    <rect x="705" y="128" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="755" y="156" fill="#64748b">0</text>

    <rect x="330" y="193" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="380" y="221" fill="#64748b">0</text>
    <rect x="455" y="193" width="100" height="44" rx="10" fill="#2a2109" stroke="#fbbf24"/><text x="505" y="221" fill="#fde68a">ℤ</text>
    <rect x="580" y="193" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="630" y="221" fill="#64748b">0</text>
    <rect x="705" y="193" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="755" y="221" fill="#64748b">0</text>

    <rect x="330" y="258" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="380" y="286" fill="#64748b">0</text>
    <rect x="455" y="258" width="100" height="44" rx="10" fill="#2a1220" stroke="#f472b6"/><text x="505" y="286" fill="#f9a8d4">ℤ</text>
    <rect x="580" y="258" width="100" height="44" rx="10" fill="#2a2109" stroke="#fbbf24"/><text x="630" y="286" fill="#fde68a">ℤ</text>
    <rect x="705" y="258" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="755" y="286" fill="#64748b">0</text>

    <rect x="330" y="323" width="100" height="44" rx="10" fill="#0f1728" stroke="#263449"/><text x="380" y="351" fill="#64748b">0</text>
    <rect x="455" y="323" width="100" height="44" rx="10" fill="#2a1220" stroke="#f472b6"/><text x="505" y="351" fill="#f9a8d4">ℤ/2</text>
    <rect x="580" y="323" width="100" height="44" rx="10" fill="#2a1220" stroke="#f472b6"/><text x="630" y="351" fill="#f9a8d4">ℤ/2</text>
    <rect x="705" y="323" width="100" height="44" rx="10" fill="#2a2109" stroke="#fbbf24"/><text x="755" y="351" fill="#fde68a">ℤ</text>
  </g>

  <g font-family="Source Sans Pro, sans-serif" font-size="12">
    <rect x="250" y="380" width="86" height="28" rx="8" fill="#2a2109" stroke="#fbbf24"/>
    <text x="293" y="399" text-anchor="middle" fill="#fde68a" font-size="13" font-weight="700">ℤ</text>
    <text x="344" y="399" fill="#94a3b8">diagonal / stable</text>
    <rect x="450" y="380" width="86" height="28" rx="8" fill="#0f1728" stroke="#263449"/>
    <text x="493" y="399" text-anchor="middle" fill="#64748b" font-size="13" font-weight="700">0</text>
    <text x="544" y="399" fill="#94a3b8">vanishes</text>
    <rect x="650" y="380" width="86" height="28" rx="8" fill="#2a1220" stroke="#f472b6"/>
    <text x="693" y="399" text-anchor="middle" fill="#f9a8d4" font-size="13" font-weight="700">ℤ/2</text>
    <text x="744" y="399" fill="#94a3b8">unstable</text>
  </g>
  <text x="450" y="432" text-anchor="middle" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">Entries left of the diagonal are unstable groups, such as π₃(S²) ≅ ℤ; they do not enter the test.</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 3.</em> The test uses only the diagonal and the zeros above it. For n = 4 the column reads 0, 0, 0, ℤ: the three groups below the top dimension vanish and the top group is ℤ. The entries left of the diagonal are not part of the definition; they show that homotopy groups above the diagonal can be nonzero.</figcaption>
</figure>

---

## 4. Homeomorphism and diffeomorphism

The post uses two equivalences. They differ in how much regularity the inverse must have.

**Homeomorphism.** A bijection $f:X\to Y$ such that $f$ and $f^{-1}$ are continuous, written $X\cong Y$. Stretching, bending, and creasing are allowed.

**Diffeomorphism.** A bijection $f:X\to Y$ such that $f$ and $f^{-1}$ are smooth, written $X\cong_{\mathrm{smooth}}Y$. Creases and corners are not allowed.

**Worked example: a continuous inverse is not automatically smooth.** Let

$$
f(x)=x^3,\qquad f^{-1}(y)=y^{1/3}.
$$

The map $f$ is a bijection of $\mathbb{R}$, and both $f$ and $f^{-1}$ are continuous. But

$$
(f^{-1})'(y)=\tfrac13 y^{-2/3}\ \longrightarrow\ \infty\quad(y\to0),
$$

so $f^{-1}$ is not differentiable at $0$. The map $f$ is a homeomorphism and not a diffeomorphism. The distinction is present already in one dimension.

**Exotic sphere.** A smooth manifold $E$ with

$$
E\cong_{\mathrm{top}}S^n\qquad\text{and}\qquad E\ncong_{\mathrm{smooth}}S^n
$$

carries a smooth structure that is not the standard one. The underlying topological space is the ordinary sphere; the smooth atlas differs.

**Status by dimension.** The smooth Poincaré conjecture is

$$
M\text{ smooth, }M\cong_{\mathrm{top}}S^n\;\Longrightarrow\;M\cong_{\mathrm{smooth}}S^n.
$$

| Dimension $n$ | Status | Reason |
|---|---|---|
| $1,2,3$ | true | a unique smooth structure exists in these dimensions |
| $4$ | open; claimed false | the manuscripts claim $\Theta_4$ is infinite |
| $5,6$ | true | $\Theta_5=\Theta_6=0$ |
| $7$ | false | $\Theta_7\cong\mathbb{Z}/28\mathbb{Z}$ |
| many $n\ge7$ | false | Milnor's exotic spheres |

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 480" role="img" aria-labelledby="fig4-title fig4-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig4-title">Homeomorphism versus diffeomorphism, the nested classes, and the cube map with its non-smooth inverse</title>
  <desc id="fig4-desc">Two cards define homeomorphism and diffeomorphism. A nested pair of ovals shows the diffeomorphic class inside the homeomorphic class, with the gap labelled exotic. A graph shows y equals x cubed and its inverse y equals the cube root of x meeting at the origin; the inverse curve has a vertical tangent at zero.</desc>
  <defs>
    <marker id="fig4-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#94a3b8"/>
    </marker>
  </defs>
  <rect x="1" y="1" width="898" height="478" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="36" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">Two equivalences and the gap between them</text>

  <rect x="30" y="58" width="400" height="104" rx="12" fill="#0e1a2e" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="48" y="86" fill="#7dd3fc" font-size="15" font-weight="700" font-family="Source Sans Pro, sans-serif">homeomorphism</text>
  <text x="48" y="116" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">f : X → Y is a bijection</text>
  <text x="48" y="140" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">f and f⁻¹ are continuous</text>
  <rect x="470" y="58" width="400" height="104" rx="12" fill="#0e2418" stroke="#4ade80" stroke-width="1.5"/>
  <text x="488" y="86" fill="#86efac" font-size="15" font-weight="700" font-family="Source Sans Pro, sans-serif">diffeomorphism</text>
  <text x="488" y="116" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">f : X → Y is a bijection</text>
  <text x="488" y="140" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">f and f⁻¹ are smooth</text>

  <ellipse cx="230" cy="320" rx="160" ry="95" fill="#0d1b2e" stroke="#38bdf8" stroke-width="2.5"/>
  <ellipse cx="230" cy="320" rx="100" ry="58" fill="#10301f" stroke="#4ade80" stroke-width="2.5"/>
  <text x="230" y="252" text-anchor="middle" fill="#fbbf24" font-size="15" font-weight="700" font-family="Source Sans Pro, sans-serif">exotic</text>
  <text x="230" y="315" text-anchor="middle" fill="#86efac" font-size="13" font-weight="700" font-family="Source Sans Pro, sans-serif">diffeomorphic to Sⁿ</text>
  <text x="230" y="335" text-anchor="middle" fill="#94a3b8" font-size="11.5" font-family="Source Sans Pro, sans-serif">standard smooth structure</text>
  <text x="230" y="400" text-anchor="middle" fill="#7dd3fc" font-size="12" font-family="Source Sans Pro, sans-serif">homeomorphic to Sⁿ</text>
  <text x="230" y="435" text-anchor="middle" fill="#fbbf24" font-size="12" font-family="Source Sans Pro, sans-serif">exotic: homeomorphic to Sⁿ, not diffeomorphic to Sⁿ</text>

  <rect x="480" y="200" width="390" height="255" rx="12" fill="#0c1524" stroke="#243447"/>
  <line x1="585" y1="335" x2="845" y2="335" stroke="#64748b" stroke-width="1.5" marker-end="url(#fig4-arrow)"/>
  <line x1="710" y1="440" x2="710" y2="245" stroke="#64748b" stroke-width="1.5" marker-end="url(#fig4-arrow)"/>
  <text x="848" y="330" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">x</text>
  <text x="718" y="250" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">y</text>
  <polyline points="598,428.3 614,393.8 630,369 646,352.4 662,342.3 678,337.2 694,335.3 710,335 726,334.7 742,332.8 758,327.7 774,317.6 790,301 806,276.2 822,241.7" fill="none" stroke="#38bdf8" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"/>
  <polyline points="598,373 614,371.1 630,369 646,366.6 662,363.7 678,360.1 694,354.9 710,335 726,315.1 742,309.9 758,306.3 774,303.4 790,301 806,298.9 822,297" fill="none" stroke="#fbbf24" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"/>
  <line x1="500" y1="224" x2="530" y2="224" stroke="#38bdf8" stroke-width="3"/>
  <text x="540" y="228" fill="#e2e8f0" font-size="12" font-family="Source Sans Pro, sans-serif">f(x) = x³</text>
  <line x1="500" y1="246" x2="530" y2="246" stroke="#fbbf24" stroke-width="3"/>
  <text x="540" y="250" fill="#e2e8f0" font-size="12" font-family="Source Sans Pro, sans-serif">f⁻¹(x) = ∛x</text>
  <circle cx="710" cy="335" r="4" fill="#f472b6"/>
  <line x1="718" y1="378" x2="712" y2="345" stroke="#fbbf24" stroke-width="1" opacity="0.7"/>
  <text x="720" y="385" fill="#fcd34d" font-size="11.5" font-family="Source Sans Pro, sans-serif">vertical tangent at 0</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 4.</em> Diffeomorphism is the stricter relation: the green oval sits inside the blue one. The gap contains the exotic spheres. On the right, y = x³ and y = ∛x meet at the origin, where the inverse curve is vertical: the inverse is continuous but not differentiable, so the map is a homeomorphism and not a diffeomorphism.</figcaption>
</figure>

**Challenge 2.** Show that $g(x)=x^5$ is a homeomorphism of $\mathbb{R}$ that is not a diffeomorphism, and that $h(x)=x^3+x$ is a diffeomorphism. Use the derivative test.

---

## 5. Connected sum and the group Θₙ

**Operation: form $M\sharp N$.**

1. Choose a closed $n$-ball $D^n$ embedded in $M$ and one embedded in $N$.
2. Remove the interiors, leaving $M\setminus\operatorname{int}D^n$ and $N\setminus\operatorname{int}D^n$.
3. Each new boundary is a copy of $S^{n-1}$.
4. Glue the two boundary copies by an orientation-reversing diffeomorphism $\phi:S^{n-1}\to S^{n-1}$:

$$
M\sharp N=(M\setminus\operatorname{int}D^n)\cup_{\phi}(N\setminus\operatorname{int}D^n).
$$

Up to diffeomorphism, the result does not depend on the chosen balls or on the gluing map. The operation is commutative and associative. The formulas write it as $M\sharp N$; the figures use the plain-text spelling M # N for the same operation.

**The set $\Theta_n$.** Its elements are the oriented diffeomorphism classes of smooth homotopy $n$-spheres. The connected sum induces an addition:

$$
[M]+[N]=[M\sharp N],\qquad [M]+[-M]=[S^n].
$$

Here $[-M]$ is $M$ with the opposite orientation. For $n\neq4$, $\Theta_n$ is a finite abelian group with identity $[S^n]$.

**Milnor's 7-spheres.** Milnor's 1956 construction gives the first smooth 7-manifolds homeomorphic to $S^7$ that are not diffeomorphic to it. Kervaire–Milnor showed that the oriented classes number 28 and form a cyclic group:

$$
\Theta_7\cong\mathbb{Z}/28\mathbb{Z}.
$$

Of the 28 classes, one is the standard sphere and 27 are exotic.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 440" role="img" aria-labelledby="fig5-title fig5-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig5-title">The connected sum operation: remove a ball from each manifold, then glue along the boundary sphere</title>
  <desc id="fig5-desc">Two balls labelled M and N each have a small ball removed, shown as dashed red circles. Arrows lead to a single sphere labelled M hash N with a dashed seam. The formula below defines the connected sum, and four numbered steps describe the operation: cut out a ball, identify the boundary sphere, glue with an orientation-reversing map, and smooth the seam.</desc>
  <defs>
    <radialGradient id="fig5-blue" cx="35%" cy="30%" r="72%">
      <stop offset="0%" stop-color="#60a5fa"/>
      <stop offset="100%" stop-color="#123a6b"/>
    </radialGradient>
    <radialGradient id="fig5-amber" cx="35%" cy="30%" r="72%">
      <stop offset="0%" stop-color="#fcd34d"/>
      <stop offset="100%" stop-color="#7c4a07"/>
    </radialGradient>
    <radialGradient id="fig5-green" cx="35%" cy="30%" r="72%">
      <stop offset="0%" stop-color="#86efac"/>
      <stop offset="100%" stop-color="#14532d"/>
    </radialGradient>
    <marker id="fig5-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#64748b"/>
    </marker>
  </defs>
  <rect x="1" y="1" width="898" height="438" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="36" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">Connected sum: M # N</text>

  <circle cx="170" cy="185" r="76" fill="url(#fig5-blue)" stroke="#93c5fd" stroke-width="2"/>
  <circle cx="216" cy="155" r="22" fill="#0b1220" stroke="#ef4444" stroke-width="2.2" stroke-dasharray="5 3"/>
  <text x="170" y="92" text-anchor="middle" fill="#93c5fd" font-size="16" font-weight="700" font-family="Source Sans Pro, sans-serif">M</text>
  <text x="216" y="104" text-anchor="middle" fill="#fca5a5" font-size="11" font-family="Source Sans Pro, sans-serif">cut out Dⁿ</text>

  <circle cx="450" cy="185" r="76" fill="url(#fig5-amber)" stroke="#fcd34d" stroke-width="2"/>
  <circle cx="404" cy="155" r="22" fill="#0b1220" stroke="#ef4444" stroke-width="2.2" stroke-dasharray="5 3"/>
  <text x="450" y="92" text-anchor="middle" fill="#fcd34d" font-size="16" font-weight="700" font-family="Source Sans Pro, sans-serif">N</text>
  <text x="404" y="104" text-anchor="middle" fill="#fca5a5" font-size="11" font-family="Source Sans Pro, sans-serif">cut out Dⁿ</text>

  <circle cx="740" cy="185" r="76" fill="url(#fig5-green)" stroke="#86efac" stroke-width="2"/>
  <ellipse cx="740" cy="185" rx="13" ry="68" fill="none" stroke="#fbbf24" stroke-width="2.4" stroke-dasharray="6 4"/>
  <text x="740" y="92" text-anchor="middle" fill="#86efac" font-size="16" font-weight="700" font-family="Source Sans Pro, sans-serif">M # N</text>
  <text x="740" y="285" text-anchor="middle" fill="#fcd34d" font-size="11.5" font-family="Source Sans Pro, sans-serif">seam Sⁿ⁻¹</text>

  <line x1="258" y1="185" x2="330" y2="185" stroke="#64748b" stroke-width="2" marker-end="url(#fig5-arrow)"/>
  <line x1="542" y1="185" x2="614" y2="185" stroke="#64748b" stroke-width="2" marker-end="url(#fig5-arrow)"/>

  <rect x="35" y="300" width="830" height="56" rx="12" fill="#0e1a2e" stroke="#243447"/>
  <text x="55" y="324" fill="#e2e8f0" font-size="13.5" font-family="Source Sans Pro, sans-serif">M # N = (M ∖ int Dⁿ) ∪ (N ∖ int Dⁿ)</text>
  <text x="55" y="344" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">the two boundary copies of Sⁿ⁻¹ are identified by an orientation-reversing map φ</text>

  <g font-family="Source Sans Pro, sans-serif" font-size="11.5">
    <rect x="35" y="372" width="190" height="40" rx="9" fill="#2a1014" stroke="#ef4444"/>
    <text x="49" y="397" fill="#fca5a5">1  cut out Dⁿ</text>
    <rect x="245" y="372" width="190" height="40" rx="9" fill="#2a2109" stroke="#fbbf24"/>
    <text x="259" y="397" fill="#fde68a">2  boundary is Sⁿ⁻¹</text>
    <rect x="455" y="372" width="200" height="40" rx="9" fill="#0e2a3d" stroke="#38bdf8"/>
    <text x="469" y="397" fill="#7dd3fc">3  glue, φ reverses orientation</text>
    <rect x="675" y="372" width="190" height="40" rx="9" fill="#0e2418" stroke="#4ade80"/>
    <text x="689" y="397" fill="#86efac">4  smooth the seam</text>
  </g>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 5.</em> Both manifolds lose an open ball; the exposed boundaries are spheres. The gluing map φ reverses orientation, and the seam is smoothed. The result is again a homotopy sphere. Choosing different balls or a different gluing map changes the result only by a diffeomorphism.</figcaption>
</figure>

---

## 6. Order arithmetic in Θ₇

Write $k[M]$ for the class of the connected sum of $k$ copies of $M$:

$$
k[M]=[M^{\sharp k}],\qquad 0[M]=[S^7].
$$

Because $\Theta_7$ is a finite group of order 28, every element satisfies

$$
28[M]=0.
$$

For a generator $[M]$, the order is exactly 28, so

$$
k[M]=0\iff k\equiv0\pmod{28}.
$$

Read the cycle in Figure 6 as an operation: start at $S^7$, add $M$ once per step, and stop when the class returns to $S^7$. The first return is at step 28.

| $k$ | $k[M]$ | Note |
|---|---|---|
| $0$ | $[S^7]$ | identity |
| $1$ | $[M]$ | generator |
| $2$ | $2[M]$ | still exotic |
| $14$ | $14[M]$ | the unique element of order 2 |
| $27$ | $27[M]$ | last exotic class |
| $28$ | $[S^7]$ | order 28 |

**Challenge 3.** In $\Theta_7\cong\mathbb{Z}/28\mathbb{Z}$, find all residues $k\bmod 28$ with $k[M]=0$ for a generator $[M]$, and count the classes $[N]$ with $2[N]=0$.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 450" role="img" aria-labelledby="fig6-title fig6-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig6-title">The cyclic group of order 28 drawn as a ring of 28 classes</title>
  <desc id="fig6-desc">Twenty-eight dots form a ring. The top dot is labelled zero and S seven in green, the next is M in cyan, the bottom dot is 14 M in amber, and the dot before the top is 27 M in pink. The centre gives the group as Z modulo 28 and the relation 28 M equals zero. A note states that residues one through twenty-seven are exotic.</desc>
  <rect x="1" y="1" width="898" height="448" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="36" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">Θ₇ ≅ ℤ/28ℤ: connected sum has finite order</text>
  <text x="450" y="62" text-anchor="middle" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">oriented diffeomorphism classes of smooth homotopy 7-spheres</text>

  <g fill="#334155">
    <circle cx="508.5" cy="113.4" r="5.5"/>
    <circle cx="534.2" cy="129.4" r="5.5"/>
    <circle cx="555.6" cy="150.8" r="5.5"/>
    <circle cx="571.6" cy="176.5" r="5.5"/>
    <circle cx="581.6" cy="204.9" r="5.5"/>
    <circle cx="585" cy="235" r="5.5"/>
    <circle cx="581.6" cy="265.1" r="5.5"/>
    <circle cx="571.6" cy="293.5" r="5.5"/>
    <circle cx="555.6" cy="319.2" r="5.5"/>
    <circle cx="534.2" cy="340.6" r="5.5"/>
    <circle cx="508.5" cy="356.6" r="5.5"/>
    <circle cx="480" cy="366.6" r="5.5"/>
    <circle cx="420" cy="366.6" r="5.5"/>
    <circle cx="391.5" cy="356.6" r="5.5"/>
    <circle cx="365.8" cy="340.6" r="5.5"/>
    <circle cx="344.4" cy="319.2" r="5.5"/>
    <circle cx="328.4" cy="293.5" r="5.5"/>
    <circle cx="318.4" cy="265.1" r="5.5"/>
    <circle cx="315" cy="235" r="5.5"/>
    <circle cx="318.4" cy="204.9" r="5.5"/>
    <circle cx="328.4" cy="176.5" r="5.5"/>
    <circle cx="344.4" cy="150.8" r="5.5"/>
    <circle cx="365.8" cy="129.4" r="5.5"/>
    <circle cx="391.5" cy="113.4" r="5.5"/>
  </g>
  <circle cx="450" cy="100" r="9" fill="#4ade80"/>
  <circle cx="480" cy="103.4" r="9" fill="#38bdf8"/>
  <circle cx="450" cy="370" r="9" fill="#fbbf24"/>
  <circle cx="420" cy="103.4" r="9" fill="#f472b6"/>

  <text x="450" y="82" text-anchor="middle" fill="#86efac" font-size="12" font-family="Source Sans Pro, sans-serif">0 = S⁷</text>
  <text x="496" y="108" fill="#7dd3fc" font-size="13" font-weight="700" font-family="Source Sans Pro, sans-serif">M</text>
  <text x="468" y="376" fill="#fde68a" font-size="13" font-weight="700" font-family="Source Sans Pro, sans-serif">14M</text>
  <text x="404" y="108" text-anchor="end" fill="#f9a8d4" font-size="13" font-weight="700" font-family="Source Sans Pro, sans-serif">27M</text>

  <text x="450" y="222" text-anchor="middle" fill="#e2e8f0" font-size="21" font-weight="700" font-family="Source Sans Pro, sans-serif">Θ₇ ≅ ℤ/28ℤ</text>
  <text x="450" y="250" text-anchor="middle" fill="#fde68a" font-size="13.5" font-family="Source Sans Pro, sans-serif">28[M] = 0 for every class [M]</text>
  <text x="450" y="272" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">one step = add M by connected sum</text>
  <text x="450" y="418" text-anchor="middle" fill="#cbd5e1" font-size="12.5" font-family="Source Sans Pro, sans-serif">Residues 1 through 27 give 27 exotic classes; residue 0 returns to S⁷.</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 6.</em> The 28 classes form a cycle. Adding M moves one step around the ring; the class returns to S⁷ only after 28 steps. The highlighted dots are the identity, the generator, the unique element of order 2, and the last exotic class. Every element has finite order because the group is finite.</figcaption>
</figure>

---

## 7. Dimension 4 and the reported infinite family

**Reported claim.** There is a smooth 4-manifold $E$, homeomorphic to $S^4$ and not diffeomorphic to it, such that the connected sums are pairwise non-diffeomorphic:

$$
E^{\sharp j}\ncong_{\mathrm{smooth}}E^{\sharp k}\quad(j\neq k).
$$

In particular,

$$
E^{\sharp k}\ncong_{\mathrm{smooth}}S^4\quad(k\ge1).
$$

**Why pairwise distinctness matters.** The conclusion that $\Theta_4$ is infinite needs infinitely many distinct classes, not just infinitely many nontrivial ones.

1. If $E^{\sharp k}\cong S^4$ for some $k\ge1$, then the class $k[E]$ equals $[S^4]$.
2. The stronger reported statement is that $j[E]\neq k[E]$ whenever $j\neq k$.
3. Hence the classes $k[E]$ for $k=0,1,2,\dots$ are pairwise distinct, and $\Theta_4$ is infinite.

A statement of the form "$E^{\sharp k}$ is never $S^4$" rules out the standard class at each step. It does not by itself separate $E^{\sharp j}$ from $E^{\sharp k}$ for $j\neq k$; two distinct exotic classes could, in principle, both be non-standard. The reported manuscripts claim the pairwise statement, which is what produces the infinite family.

The notation $k[E]$ is shorthand for the connected sum of $k$ copies. No group structure on $\Theta_4$ under connected sum is needed, and none is known; pairwise distinctness of the classes is the input.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 500" role="img" aria-labelledby="fig7-title fig7-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig7-title">A finite cycle in dimension seven compared with the reported endless family in dimension four</title>
  <desc id="fig7-desc">The top row is a cycle of five nodes labelled S seven, M, 2 M, and so on to 27 M, with a return arrow labelled 28. The bottom row is a ray of nodes labelled E, E hash E, E hash E hash E, continuing to the right, with a red arrow labelled never returns to S four. A box below lists three logical steps: a connected sum of k copies of E equal to S four would make k times E the standard class; the reported claim says the classes are pairwise distinct; therefore the set of classes is infinite.</desc>
  <defs>
    <marker id="fig7-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#4ade80"/>
    </marker>
    <marker id="fig7-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#ef4444"/>
    </marker>
    <marker id="fig7-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#64748b"/>
    </marker>
  </defs>
  <rect x="1" y="1" width="898" height="498" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="36" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">A finite cycle in dimension 7, an endless family in dimension 4 (reported)</text>

  <text x="40" y="74" fill="#86efac" font-size="15" font-weight="700" font-family="Source Sans Pro, sans-serif">Θ₇: every class has finite order</text>
  <path d="M 720 128 C 600 78 280 78 160 128" fill="none" stroke="#4ade80" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#fig7-green)"/>
  <text x="440" y="72" text-anchor="middle" fill="#86efac" font-size="12.5" font-family="Source Sans Pro, sans-serif">28 steps return to S⁷</text>
  <line x1="160" y1="160" x2="300" y2="160" stroke="#64748b" stroke-width="1.6" marker-end="url(#fig7-slate)"/>
  <line x1="300" y1="160" x2="440" y2="160" stroke="#64748b" stroke-width="1.6" marker-end="url(#fig7-slate)"/>
  <line x1="440" y1="160" x2="580" y2="160" stroke="#64748b" stroke-width="1.6" marker-end="url(#fig7-slate)"/>
  <line x1="580" y1="160" x2="720" y2="160" stroke="#64748b" stroke-width="1.6" marker-end="url(#fig7-slate)"/>
  <circle cx="160" cy="160" r="30" fill="#0e2418" stroke="#4ade80" stroke-width="2"/>
  <circle cx="300" cy="160" r="30" fill="#0e2a3d" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="440" cy="160" r="30" fill="#0e2a3d" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="580" cy="160" r="30" fill="#0f1728" stroke="#334155" stroke-width="2"/>
  <circle cx="720" cy="160" r="30" fill="#2a1220" stroke="#f472b6" stroke-width="2"/>
  <g font-family="Source Sans Pro, sans-serif" font-size="12" text-anchor="middle">
    <text x="160" y="165" fill="#86efac" font-weight="700">S⁷</text>
    <text x="300" y="165" fill="#7dd3fc" font-weight="700">M</text>
    <text x="440" y="165" fill="#7dd3fc" font-weight="700">2M</text>
    <text x="580" y="165" fill="#94a3b8">⋯</text>
    <text x="720" y="165" fill="#f9a8d4" font-weight="700">27M</text>
  </g>

  <line x1="30" y1="215" x2="870" y2="215" stroke="#1e293b" stroke-width="1.5"/>

  <text x="40" y="252" fill="#fca5a5" font-size="15" font-weight="700" font-family="Source Sans Pro, sans-serif">Θ₄ (reported): the classes k[E] are pairwise distinct</text>
  <line x1="150" y1="320" x2="290" y2="320" stroke="#ef4444" stroke-width="1.8" marker-end="url(#fig7-red)"/>
  <line x1="290" y1="320" x2="430" y2="320" stroke="#ef4444" stroke-width="1.8" marker-end="url(#fig7-red)"/>
  <line x1="430" y1="320" x2="570" y2="320" stroke="#ef4444" stroke-width="1.8" marker-end="url(#fig7-red)"/>
  <line x1="570" y1="320" x2="710" y2="320" stroke="#ef4444" stroke-width="1.8" marker-end="url(#fig7-red)"/>
  <line x1="710" y1="320" x2="850" y2="320" stroke="#ef4444" stroke-width="2" stroke-dasharray="7 5" marker-end="url(#fig7-red)"/>
  <circle cx="150" cy="320" r="32" fill="#2a1014" stroke="#ef4444" stroke-width="2.2"/>
  <circle cx="290" cy="320" r="32" fill="#2a1014" stroke="#ef4444" stroke-width="2.2"/>
  <circle cx="430" cy="320" r="32" fill="#2a1014" stroke="#ef4444" stroke-width="2.2"/>
  <circle cx="570" cy="320" r="32" fill="#2a1014" stroke="#ef4444" stroke-width="2.2"/>
  <circle cx="710" cy="320" r="32" fill="#2a1014" stroke="#ef4444" stroke-width="2.2"/>
  <g font-family="Source Sans Pro, sans-serif" text-anchor="middle">
    <text x="150" y="325" fill="#fca5a5" font-size="15" font-weight="700">E</text>
    <text x="290" y="325" fill="#fca5a5" font-size="12.5" font-weight="700">E#E</text>
    <text x="430" y="325" fill="#fca5a5" font-size="11.5" font-weight="700">E#E#E</text>
    <text x="570" y="325" fill="#94a3b8" font-size="13">⋯</text>
    <text x="710" y="325" fill="#fca5a5" font-size="12.5" font-weight="700">E#ᵏ</text>
  </g>
  <text x="480" y="382" text-anchor="middle" fill="#ef4444" font-size="12.5" font-family="Source Sans Pro, sans-serif">never returns to S⁴</text>

  <rect x="35" y="400" width="830" height="80" rx="12" fill="#0e1a2e" stroke="#243447"/>
  <text x="55" y="424" fill="#fde68a" font-size="12.5" font-family="Source Sans Pro, sans-serif">1  E#ᵏ ≅ S⁴ would make k[E] equal [S⁴].</text>
  <text x="55" y="444" fill="#fde68a" font-size="12.5" font-family="Source Sans Pro, sans-serif">2  Reported claim: the classes [E#ʲ] and [E#ᵏ] differ whenever j ≠ k.</text>
  <text x="55" y="464" fill="#86efac" font-size="12.5" font-family="Source Sans Pro, sans-serif">3  Therefore Θ₄ contains infinitely many pairwise distinct classes.</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 7.</em> In dimension 7 the operation cycles: 28 additions return to the standard sphere. The reported dimension-4 family is a ray, not a cycle: every further connected sum is a new class. The three lines in the box separate the statements needed for the conclusion. Pairwise distinctness, not just "never standard", gives infinitely many classes.</figcaption>
</figure>

---

## 8. The Seiberg–Witten equations

**Data.** Let $X$ be a closed, oriented, smooth 4-manifold with a $\mathrm{Spin}^c$ structure. The structure gives a spinor bundle

$$
S=S^+\oplus S^-.
$$

Write $A$ for a $U(1)$ connection on the determinant line bundle of $S^+$, $\psi$ for a spinor field on $S^+$, and $F_A$ for the curvature 2-form of $A$. The Hodge star splits the curvature into self-dual and anti-self-dual parts:

$$
F_A=F_A^{+}+F_A^{-}.
$$

**The equations.**

$$
D_A\psi=0,\qquad F_A^{+}=\sigma(\psi).
$$

| Symbol | Meaning and operation |
|---|---|
| $D_A$ | Dirac operator twisted by the connection $A$ |
| $F_A^{+}$ | self-dual part of the curvature |
| $\sigma(\psi)$ | traceless Hermitian endomorphism of $S^+$, quadratic in $\psi$ |
| gauge group | $A\mapsto A-g^{-1}dg$, $\psi\mapsto g\psi$, where $g:X\to U(1)$ |

**The invariant.** Solutions are counted modulo the gauge group. For a generic metric with $b_2^+(X)\ge2$, the solution space modulo gauge is finite, and counting with signs gives

$$
\mathrm{SW}_X:\mathrm{Spin}^c(X)\to\mathbb{Z}.
$$

The count does not change along a path of metrics, so it is an invariant of the smooth structure. Two smooth 4-manifolds that are homeomorphic but not diffeomorphic can have different values.

**Why curvature enters: the Weitzenböck identity.** The square of the Dirac operator expands into a Laplacian, a scalar-curvature term, and a curvature term:

$$
D_A^2\psi=\nabla_A^*\nabla_A\psi+\tfrac14 s_g\psi+\tfrac12 c(F_A^{+})\psi.
$$

Pair with $\psi$ and integrate:

$$
\int_X\lvert D_A\psi\rvert^2\,dV=\int_X\left(\lvert\nabla_A\psi\rvert^2+\tfrac14 s_g\lvert\psi\rvert^2+\tfrac12\langle c(F_A^{+})\psi,\psi\rangle\right)dV.
$$

With $F_A^{+}=\sigma(\psi)$, the last term is a positive multiple of $\lvert\psi\rvert^4$. If $s_g>0$, all three terms on the right are nonnegative. A solution of $D_A\psi=0$ has left side zero, so every term is zero, and the middle term forces $\psi\equiv0$. Positive scalar curvature therefore eliminates every nonzero solution. This is the mechanism that links the curvature of a metric to the smooth invariant.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 520" role="img" aria-labelledby="fig8-title fig8-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig8-title">The Seiberg-Witten equations as a pipeline from geometric data to an integer invariant</title>
  <desc id="fig8-desc">Three columns: input data X, a Spin c structure, and a connection with a spinor; the two Seiberg-Witten equations D A psi equals zero and F A plus equals sigma of psi; and the output, solutions modulo gauge counted with signs to give an integer invariant independent of the metric. A box at the bottom gives the Weitzenbock identity and states that positive scalar curvature forces the spinor to vanish.</desc>
  <defs>
    <marker id="fig8-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#64748b"/>
    </marker>
  </defs>
  <rect x="1" y="1" width="898" height="518" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="36" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">From geometric data to an integer invariant</text>

  <rect x="30" y="70" width="230" height="68" rx="10" fill="#0e2a3d" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="48" y="94" fill="#7dd3fc" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">X</text>
  <text x="48" y="114" fill="#e2e8f0" font-size="11.5" font-family="Source Sans Pro, sans-serif">closed, oriented,</text>
  <text x="48" y="130" fill="#e2e8f0" font-size="11.5" font-family="Source Sans Pro, sans-serif">smooth 4-manifold</text>
  <rect x="30" y="150" width="230" height="68" rx="10" fill="#1a1230" stroke="#a78bfa" stroke-width="1.5"/>
  <text x="48" y="174" fill="#c4b5fd" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">Spinᶜ structure</text>
  <text x="48" y="194" fill="#e2e8f0" font-size="11.5" font-family="Source Sans Pro, sans-serif">spinor bundle</text>
  <text x="48" y="210" fill="#e2e8f0" font-size="11.5" font-family="Source Sans Pro, sans-serif">S = S⁺ ⊕ S⁻</text>
  <rect x="30" y="230" width="230" height="68" rx="10" fill="#2a1220" stroke="#f472b6" stroke-width="1.5"/>
  <text x="48" y="254" fill="#f9a8d4" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">A, ψ</text>
  <text x="48" y="274" fill="#e2e8f0" font-size="11.5" font-family="Source Sans Pro, sans-serif">U(1) connection A</text>
  <text x="48" y="290" fill="#e2e8f0" font-size="11.5" font-family="Source Sans Pro, sans-serif">spinor ψ on S⁺</text>

  <line x1="264" y1="117" x2="296" y2="117" stroke="#64748b" stroke-width="2" marker-end="url(#fig8-arrow)"/>
  <line x1="264" y1="207" x2="296" y2="207" stroke="#64748b" stroke-width="2" marker-end="url(#fig8-arrow)"/>

  <text x="445" y="66" text-anchor="middle" fill="#fcd34d" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">Seiberg–Witten equations</text>
  <rect x="300" y="82" width="290" height="70" rx="10" fill="#241d07" stroke="#fbbf24" stroke-width="2"/>
  <text x="445" y="126" text-anchor="middle" fill="#fde68a" font-size="22" font-weight="700" font-family="Source Sans Pro, sans-serif">D<tspan dy="6" font-size="15">A</tspan><tspan dy="-6"> ψ = 0</tspan></text>
  <rect x="300" y="172" width="290" height="70" rx="10" fill="#241d07" stroke="#fbbf24" stroke-width="2"/>
  <text x="445" y="216" text-anchor="middle" fill="#fde68a" font-size="22" font-weight="700" font-family="Source Sans Pro, sans-serif">F<tspan dy="6" font-size="15">A</tspan><tspan dy="-6">⁺ = σ(ψ)</tspan></text>
  <rect x="300" y="262" width="290" height="74" rx="10" fill="#0f1728" stroke="#334155"/>
  <text x="445" y="286" text-anchor="middle" fill="#e2e8f0" font-size="14" font-family="Source Sans Pro, sans-serif">F<tspan dy="5" font-size="10">A</tspan><tspan dy="-5"> = F</tspan><tspan dy="5" font-size="10">A</tspan><tspan dy="-5">⁺ + F</tspan><tspan dy="5" font-size="10">A</tspan><tspan dy="-5">⁻</tspan></text>
  <text x="445" y="310" text-anchor="middle" fill="#94a3b8" font-size="11" font-family="Source Sans Pro, sans-serif">self-dual + anti-self-dual parts</text>

  <line x1="594" y1="117" x2="626" y2="117" stroke="#64748b" stroke-width="2" marker-end="url(#fig8-arrow)"/>
  <line x1="594" y1="207" x2="626" y2="207" stroke="#64748b" stroke-width="2" marker-end="url(#fig8-arrow)"/>

  <rect x="630" y="82" width="240" height="70" rx="10" fill="#0e2a3d" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="750" y="108" text-anchor="middle" fill="#7dd3fc" font-size="12.5" font-weight="700" font-family="Source Sans Pro, sans-serif">moduli space</text>
  <text x="750" y="128" text-anchor="middle" fill="#e2e8f0" font-size="11.5" font-family="Source Sans Pro, sans-serif">solutions modulo gauge</text>
  <rect x="630" y="172" width="240" height="70" rx="10" fill="#0e2418" stroke="#4ade80" stroke-width="1.5"/>
  <text x="750" y="198" text-anchor="middle" fill="#86efac" font-size="12.5" font-weight="700" font-family="Source Sans Pro, sans-serif">count with signs</text>
  <text x="750" y="220" text-anchor="middle" fill="#e2e8f0" font-size="12.5" font-family="Source Sans Pro, sans-serif">SW_X(ξ) ∈ ℤ</text>
  <rect x="630" y="262" width="240" height="70" rx="10" fill="#1a1230" stroke="#a78bfa" stroke-width="1.5"/>
  <text x="750" y="288" text-anchor="middle" fill="#c4b5fd" font-size="12.5" font-weight="700" font-family="Source Sans Pro, sans-serif">independent of metric</text>
  <text x="750" y="310" text-anchor="middle" fill="#e2e8f0" font-size="12" font-family="Source Sans Pro, sans-serif">smooth invariant</text>

  <rect x="30" y="350" width="840" height="150" rx="12" fill="#0d1526" stroke="#a78bfa" stroke-width="1.5"/>
  <text x="50" y="378" fill="#c4b5fd" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">Weitzenböck identity: positive curvature kills the spinor</text>
  <text x="50" y="406" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">D<tspan dy="5" font-size="10">A</tspan><tspan dy="-5">²ψ = ∇</tspan><tspan dy="5" font-size="10">A</tspan><tspan dy="-5">*∇</tspan><tspan dy="5" font-size="10">A</tspan><tspan dy="-5">ψ + ¼ s</tspan><tspan dy="5" font-size="10">g</tspan><tspan dy="-5">ψ + ½ c(F</tspan><tspan dy="5" font-size="10">A</tspan><tspan dy="-5">⁺)ψ</tspan></text>
  <text x="50" y="436" fill="#86efac" font-size="12.5" font-family="Source Sans Pro, sans-serif">If s_g &gt; 0, the right side is a sum of nonnegative terms.</text>
  <text x="50" y="458" fill="#86efac" font-size="12.5" font-family="Source Sans Pro, sans-serif">Then D_A ψ = 0 forces ψ = 0: no nonzero solution survives.</text>
  <text x="50" y="482" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">Positive scalar curvature forces the invariant to vanish; this is how curvature constrains smooth structure.</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 8.</em> Read left to right: geometric data go into the two equations; the solutions, modulo gauge, are counted; the count is an integer that does not change with the metric. The box gives the identity that couples the equations to scalar curvature. When s_g &gt; 0 every term on the right is nonnegative, so the only solution has ψ = 0.</figcaption>
</figure>

---

## 9. The Yamabe invariant and the sign test

**Definition.** For a closed smooth $n$-manifold $M$, the Yamabe invariant is

$$
\sigma(M)=\sup_{[g]}\inf_{g\in[g]}\frac{\int_M s_g\,dV_g}{\left(\int_M dV_g\right)^{(n-2)/n}},
$$

where $s_g$ is the scalar curvature, $dV_g$ is the volume element, and $[g]$ is the conformal class of the metric $g$. The inner infimum is the Yamabe constant of a conformal class; the outer supremum takes the best conformal class.

**Sign criterion.** The sign of $\sigma$ records whether positive scalar curvature is possible:

$$
\sigma(M)>0\iff M\text{ carries a metric }g\text{ with }s_g>0\text{ everywhere.}
$$

A positive value means the manifold can be curved positively all over. A nonpositive value means no conformal class admits such a metric.

**The round sphere.** For the standard round metric on $S^n$, with $\omega_n=\lvert S^n\rvert$,

$$
\sigma(S^n)=n(n-1)\omega_n^{2/n}.
$$

For $n=4$, $\omega_4=8\pi^2/3$, so

$$
\sigma(S^4)=12\left(\frac{8\pi^2}{3}\right)^{1/2}=12\pi\sqrt{\frac{8}{3}}\approx61.56>0.
$$

The formula gives the exact value; 61.56 is its decimal form.

**The reported sign for the exotic sphere.** For one of the reported exotic 4-spheres $E$,

$$
\sigma(E)<0.
$$

Then no metric on $E$ has positive scalar curvature everywhere.

**The detection chain.**

1. $\sigma$ is computed from metrics, so $\sigma$ is an invariant of the smooth structure: if $M\cong_{\mathrm{smooth}}N$, then $\sigma(M)=\sigma(N)$.
2. $\sigma(S^4)\approx61.56>0$ and $\sigma(E)<0$.
3. Therefore $E\ncong_{\mathrm{smooth}}S^4$.

A single smooth invariant with different values on two homeomorphic manifolds separates their smooth structures.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 470" role="img" aria-labelledby="fig9-title fig9-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig9-title">Positive curvature on the round four-sphere compared with negative sign on the reported exotic sphere</title>
  <desc id="fig9-desc">Left: a round sphere with green outward arrows, labelled sigma of S four approximately 61.6 and positive scalar curvature exists. Right: a lumpy closed surface with red inward arrows, labelled E, sigma less than zero, no metric with positive scalar curvature. Below, a chain of three boxes states that sigma is a smooth invariant, the two values differ, and therefore the manifolds are not diffeomorphic.</desc>
  <defs>
    <radialGradient id="fig9-ball" cx="35%" cy="30%" r="72%">
      <stop offset="0%" stop-color="#7dd3fc"/>
      <stop offset="55%" stop-color="#2563eb"/>
      <stop offset="100%" stop-color="#0b2a5b"/>
    </radialGradient>
    <radialGradient id="fig9-exotic" cx="38%" cy="30%" r="75%">
      <stop offset="0%" stop-color="#fca5a5"/>
      <stop offset="60%" stop-color="#b91c1c"/>
      <stop offset="100%" stop-color="#4c0a0a"/>
    </radialGradient>
    <marker id="fig9-g" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#4ade80"/>
    </marker>
    <marker id="fig9-r" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#ef4444"/>
    </marker>
    <marker id="fig9-a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#fbbf24"/>
    </marker>
  </defs>
  <rect x="1" y="1" width="898" height="468" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="450" y="36" text-anchor="middle" fill="#e2e8f0" font-size="19" font-weight="700" font-family="Source Sans Pro, sans-serif">Curvature invariant: σ(S⁴) &gt; 0 and σ(E) &lt; 0</text>

  <circle cx="215" cy="185" r="90" fill="url(#fig9-ball)" stroke="#60a5fa" stroke-width="2"/>
  <ellipse cx="215" cy="185" rx="90" ry="28" fill="none" stroke="#e0f2fe" stroke-opacity="0.25" stroke-width="1.2"/>
  <ellipse cx="215" cy="185" rx="28" ry="90" fill="none" stroke="#e0f2fe" stroke-opacity="0.2" stroke-width="1.2"/>
  <g stroke="#4ade80" stroke-width="2" fill="none" marker-end="url(#fig9-g)">
    <line x1="309" y1="185" x2="336" y2="185"/>
    <line x1="215" y1="279" x2="215" y2="306"/>
    <line x1="121" y1="185" x2="94" y2="185"/>
    <line x1="281" y1="119" x2="300" y2="100"/>
    <line x1="149" y1="119" x2="130" y2="100"/>
    <line x1="281" y1="251" x2="300" y2="270"/>
    <line x1="149" y1="251" x2="130" y2="270"/>
  </g>
  <text x="215" y="78" text-anchor="middle" fill="#93c5fd" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">S⁴, round metric</text>
  <text x="215" y="334" text-anchor="middle" fill="#4ade80" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">σ(S⁴) = 12π√(8/3) ≈ 61.6</text>
  <text x="215" y="356" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">positive scalar curvature exists</text>

  <line x1="450" y1="72" x2="450" y2="350" stroke="#1e293b" stroke-width="1.5" stroke-dasharray="5 5"/>

  <path d="M 685 95 C 735 95, 775 125, 775 180 C 775 235, 740 278, 695 278 C 655 278, 620 252, 612 212 C 604 172, 632 122, 685 95 Z" fill="url(#fig9-exotic)" stroke="#fca5a5" stroke-width="2"/>
  <g stroke="#ef4444" stroke-width="2" fill="none" marker-end="url(#fig9-r)">
    <line x1="628" y1="108" x2="656" y2="138"/>
    <line x1="700" y1="92" x2="694" y2="126"/>
    <line x1="752" y1="112" x2="722" y2="138"/>
  </g>
  <text x="685" y="78" text-anchor="middle" fill="#fca5a5" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">E, reported exotic</text>
  <text x="685" y="334" text-anchor="middle" fill="#ef4444" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">σ(E) &lt; 0</text>
  <text x="685" y="356" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">no metric with s_g &gt; 0</text>

  <text x="450" y="384" text-anchor="middle" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">both are homeomorphic to S⁴; the smooth structures differ</text>

  <g font-family="Source Sans Pro, sans-serif" font-size="12.5" text-anchor="middle">
    <rect x="60" y="400" width="230" height="38" rx="9" fill="#241d07" stroke="#fbbf24"/>
    <text x="175" y="424" fill="#fde68a">σ is a smooth invariant</text>
    <line x1="294" y1="419" x2="330" y2="419" stroke="#fbbf24" stroke-width="2" marker-end="url(#fig9-a)"/>
    <rect x="335" y="400" width="230" height="38" rx="9" fill="#241d07" stroke="#fbbf24"/>
    <text x="450" y="424" fill="#fde68a">σ(E) ≠ σ(S⁴)</text>
    <line x1="569" y1="419" x2="605" y2="419" stroke="#fbbf24" stroke-width="2" marker-end="url(#fig9-a)"/>
    <rect x="610" y="400" width="230" height="38" rx="9" fill="#0e2418" stroke="#4ade80"/>
    <text x="725" y="424" fill="#86efac">E ≇ S⁴ (smooth)</text>
  </g>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 9.</em> The round sphere admits a metric with positive scalar curvature everywhere, so its Yamabe invariant is positive. The reported exotic sphere admits no such metric, so its invariant is negative. Since the invariant is computed from metrics, it is unchanged by diffeomorphism; different signs therefore separate the smooth structures.</figcaption>
</figure>

**Challenge 4.** Compute $\sigma(S^4)$ from $\omega_4=8\pi^2/3$ and state its sign. Then explain why $\sigma(E)<0$ rules out a diffeomorphism $E\to S^4$.

---

## 10. The claims and their formal statements

| Reported statement | Formal statement |
|---|---|
| rubber-sheet geometry | homeomorphism $X\cong Y$ |
| surface of a 3-ball is a 2-sphere | $S^2=\partial B^3$, $\dim S^2=2$ |
| the loop test | $\pi_1(M)=0$ |
| the sphere passes, the torus fails | $\pi_1(S^2)=0$, $\pi_1(T^2)\cong\mathbb{Z}\oplus\mathbb{Z}$ |
| spheres of every dimension shrink to a point | $\pi_k(M)=0$ for $0<k<n$, $\pi_n(M)\cong\mathbb{Z}$ |
| the looser standard | $M\cong_{\mathrm{top}}S^n$ |
| the stricter standard | $M\cong_{\mathrm{smooth}}S^n$ |
| an exotic sphere | $E\cong_{\mathrm{top}}S^n$, $E\ncong_{\mathrm{smooth}}S^n$ |
| 28 seven-spheres | $\Theta_7\cong\mathbb{Z}/28\mathbb{Z}$ |
| the sum cancels in 7 dimensions | $28[M]=0$ for every $[M]\in\Theta_7$ |
| the sum never cancels in 4 dimensions | $k[E]\neq0$ for all $k\ge1$; the classes $k[E]$ are pairwise distinct |
| the monopole-derived tool | $D_A\psi=0$, $F_A^{+}=\sigma(\psi)$ |
| the exact curvature constant | $\sigma(S^4)>0$, $\sigma(E)<0$ |

**Final challenge.** Let $[M]$ generate $\Theta_7\cong\mathbb{Z}/28\mathbb{Z}$. Compute $15[M]+14[M]$. Then decide which statement is strong enough to prove that $\Theta_4$ is infinite, and justify each choice:

- (a) $k[E]\neq0$ for every $k\ge1$;
- (b) the classes $k[E]$, for $k=0,1,2,\dots$, are pairwise distinct;
- (c) $\sigma(E)<0$.

---

## References

- Scientific American, report on the AI work on the smooth 4-dimensional Poincaré conjecture, [article](https://www.scientificamerican.com/article/last-big-question-in-topology-solved-by-ai-through-infinite-hordes-of-exotic-spheres/).
- J. Milnor, "On manifolds homeomorphic to the 7-sphere," *Annals of Mathematics* 64 (1956), 399–405. DOI: 10.2307/1969983.
- M. Kervaire and J. Milnor, "Groups of homotopy spheres: I," *Annals of Mathematics* 77 (1963), 504–537.
- S. Smale, "Generalized Poincaré's conjecture in dimensions greater than four," *Annals of Mathematics* 74 (1961), 391–406.
- M. Freedman, "The topology of four-dimensional manifolds," *Journal of Differential Geometry* 17 (1982), 357–453.
- G. Perelman, "The entropy formula for the Ricci flow and its geometric applications," arXiv:math/0211159 (2002); "Ricci flow with surgery on three-manifolds," arXiv:math/0303109 (2003).
- E. Witten, "Monopoles and four-manifolds," *Mathematical Research Letters* 1 (1994), 769–796. arXiv:hep-th/9411102.
- R. Schoen, "Conformal deformation of a Riemannian metric to constant scalar curvature," *Journal of Differential Geometry* 20 (1984), 479–495.
- E. Moise, "Affine structures in 3-manifolds: V. The triangulation theorem and Hauptvermutung," *Annals of Mathematics* 56 (1952), 96–114.
