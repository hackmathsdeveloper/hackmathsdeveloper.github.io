---
title: "Vanishing Points to Elliptic Curves: Projective Coordinates, the Chord–Tangent Law, and ECDH"
date: 2026-12-11
categories:
  - Cryptography
  - Mathematics
tags:
  - projective-geometry
  - homogeneous-coordinates
  - elliptic-curves
  - secp256k1
  - ecdh
  - group-law
  - finite-fields
  - bitcoin
share: true
read_time: true
excerpt: "Two parallel floor lines meet at a point at infinity. That point is the identity in the elliptic-curve group law. The post follows the link through homogeneous coordinates, worked additions over F17, ECDH on secp256k1, and the 256-bit security comparison."
---

**Challenge to the reader:** On $E:y^2=x^3+7$ over $\mathbb F_{17}$, compute $P+Q$ for $P=(1,5)$ and $Q=(2,7)$ with the chord formula. Then compute $3\cdot(5,9)$ and identify the result as a multiple of $G=(1,5)$.

<style>
  mjx-container[jax="SVG"][display="true"] {
    overflow-x: auto;
    overflow-y: hidden;
    max-width: 100%;
  }
</style>

**Central result.** In the projective plane, every pair of distinct lines meets exactly once. Parallel lines meet at a point at infinity. On the smooth cubic $y^2=x^3+ax+b$, the chord-and-tangent construction makes the points into an abelian group, and the point at infinity $O$ is the identity. Bitcoin's secp256k1 uses the same construction over a prime field:

$$
y^2=x^3+7 \quad \text{over } \mathbb F_p,\qquad p=2^{256}-2^{32}-977.
$$

The vanishing point of a perspective drawing and the identity element of Bitcoin's key exchange are the same projective object.

| Symbol | Meaning |
|--------|---------|
| $O$ | point at infinity; identity of the group |
| $\mathbb F_p$ | integers modulo the prime $p$ |
| $G$ | base point (generator) |
| $n$ | order of $G$, so $nG=O$ |
| $kG$ | $G+G+\cdots+G$ with $k$ terms |
| ECDLP | elliptic-curve discrete logarithm problem: recover $k$ from $kG$ |

---

## 1. The vanishing point as a homogeneous coordinate

Take two parallel floor lines:

$$
L_1:y=2x+1,\qquad L_2:y=2x+5.
$$

In the Euclidean plane they do not meet. Homogeneous coordinates, introduced by Möbius, add a third coordinate $Z$:

$$
(x,y)\longmapsto (X:Y:Z),\qquad x=\frac{X}{Z},\quad y=\frac{Y}{Z}.
$$

The representation is scale-invariant:

$$
(3:5:1)=(6:10:2).
$$

Rewrite each line by multiplying through by $Z$:

$$
L_1:2X-Y+Z=0,\qquad L_2:2X-Y+5Z=0.
$$

Subtract the equations:

$$
\begin{aligned}
(2X-Y+Z)-(2X-Y+5Z) &= -4Z\\
&= 0 \;\Longrightarrow\; Z=0.
\end{aligned}
$$

Substitute $Z=0$ into either line:

$$
2X-Y=0 \;\Longrightarrow\; Y=2X.
$$

The intersection is the homogeneous point

$$
(X:Y:Z)=(1:2:0).
$$

Every line of slope 2 has the same point at infinity. The line $Z=0$ is the line at infinity, drawn as the horizon; each direction on the floor is one point on it.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 430" role="img" aria-labelledby="fig1-title fig1-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig1-title">Two parallel floor lines converging at a vanishing point on the horizon</title>
  <desc id="fig1-desc">Two lines of slope 2, y equals 2x plus 1 and y equals 2x plus 5, are drawn in perspective. Both meet at the vanishing point (1:2:0) on the horizon Z=0. An inset rewrites the lines in homogeneous coordinates and solves Z=0.</desc>
  <defs>
    <linearGradient id="fig1-floor" x1="0" y1="130" x2="0" y2="430" gradientUnits="userSpaceOnUse">
      <stop offset="0" stop-color="#132744"/>
      <stop offset="1" stop-color="#070b14"/>
    </linearGradient>
    <filter id="fig1-glow" x="-80%" y="-80%" width="260%" height="260%">
      <feGaussianBlur stdDeviation="4" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>
  <rect x="1" y="1" width="758" height="428" rx="16" fill="#0b1220" stroke="#243447"/>
  <rect x="1" y="130" width="758" height="299" fill="url(#fig1-floor)"/>
  <g stroke="#334155" stroke-width="1" opacity="0.55">
    <line x1="20" y1="430" x2="590" y2="130"/>
    <line x1="110" y1="430" x2="590" y2="130"/>
    <line x1="220" y1="430" x2="590" y2="130"/>
    <line x1="340" y1="430" x2="590" y2="130"/>
    <line x1="470" y1="430" x2="590" y2="130"/>
    <line x1="610" y1="430" x2="590" y2="130"/>
    <line x1="740" y1="430" x2="590" y2="130"/>
    <line x1="10" y1="165" x2="750" y2="165"/>
    <line x1="10" y1="205" x2="750" y2="205"/>
    <line x1="10" y1="255" x2="750" y2="255"/>
    <line x1="10" y1="315" x2="750" y2="315"/>
    <line x1="10" y1="385" x2="750" y2="385"/>
  </g>
  <line x1="25" y1="130" x2="735" y2="130" stroke="#38bdf8" stroke-width="2"/>
  <text x="398" y="121" fill="#7dd3fc" font-size="13" font-family="Source Sans Pro, sans-serif">horizon: Z = 0</text>
  <line x1="40" y1="430" x2="590" y2="130" stroke="#fbbf24" stroke-width="4" stroke-linecap="round"/>
  <line x1="210" y1="430" x2="590" y2="130" stroke="#f472b6" stroke-width="4" stroke-linecap="round"/>
  <circle cx="590" cy="130" r="9" fill="#fbbf24" stroke="#0b1220" stroke-width="2" filter="url(#fig1-glow)"/>
  <text x="605" y="103" fill="#fbbf24" font-size="13" font-weight="700" font-family="Source Sans Pro, sans-serif">vanishing point</text>
  <text x="605" y="122" fill="#fde68a" font-size="13" font-family="Source Sans Pro, sans-serif">(1 : 2 : 0)</text>
  <rect x="30" y="28" width="352" height="166" rx="10" fill="#0f1b2d" fill-opacity="0.96" stroke="#334155"/>
  <text x="46" y="52" fill="#7dd3fc" font-size="13" font-weight="700" font-family="Source Sans Pro, sans-serif">homogeneous coordinates</text>
  <text x="46" y="76" fill="#e2e8f0" font-size="12.5" font-family="Source Sans Pro, sans-serif">(x, y) → (X : Y : Z),  x = X/Z,  y = Y/Z</text>
  <text x="46" y="101" fill="#fbbf24" font-size="12.5" font-family="Source Sans Pro, sans-serif">L₁: 2X − Y + Z = 0</text>
  <text x="46" y="124" fill="#f472b6" font-size="12.5" font-family="Source Sans Pro, sans-serif">L₂: 2X − Y + 5Z = 0</text>
  <text x="46" y="149" fill="#e2e8f0" font-size="12.5" font-family="Source Sans Pro, sans-serif">subtract: −4Z = 0  →  Z = 0</text>
  <text x="46" y="174" fill="#4ade80" font-size="12.5" font-family="Source Sans Pro, sans-serif">then Y = 2X  →  (1 : 2 : 0)</text>
  <rect x="30" y="342" width="270" height="66" rx="10" fill="#0f1b2d" fill-opacity="0.94" stroke="#334155"/>
  <line x1="46" y1="362" x2="82" y2="362" stroke="#fbbf24" stroke-width="4" stroke-linecap="round"/>
  <text x="92" y="367" fill="#e2e8f0" font-size="12.5" font-family="Source Sans Pro, sans-serif">L₁: y = 2x + 1</text>
  <line x1="46" y1="387" x2="82" y2="387" stroke="#f472b6" stroke-width="4" stroke-linecap="round"/>
  <text x="92" y="392" fill="#e2e8f0" font-size="12.5" font-family="Source Sans Pro, sans-serif">L₂: y = 2x + 5</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 1.</em> Two floor lines of slope 2 converge at the vanishing point (1:2:0). In homogeneous coordinates, subtracting the two line equations forces Z = 0; the remaining equation Y = 2X fixes the point.</figcaption>
</figure>

**Conics in the projective plane.** The same completion classifies conics by their real intersections with $Z=0$:

| Conic | Real intersections with $Z=0$ | Affine shape |
|-------|-------------------------------|--------------|
| Ellipse | 0 | closed loop |
| Parabola | 1 | one branch, tangent to the horizon |
| Hyperbola | 2 | two branches |

Projectively, these are one family of curves; only the number of real points at infinity changes. An elliptic curve is not an ellipse. The name comes from elliptic integrals. The curve is a cubic; its projective completion supplies the point $O$ at infinity that the group law needs.

**Challenge 1.** Find the point at infinity shared by all lines $y=3x+c$. Then find the point at infinity of the vertical line $x=4$.

---

## 2. secp256k1: the curve and the group law

An elliptic curve over a field is the set of solutions to

$$
E:y^2=x^3+ax+b,\qquad 4a^3+27b^2\neq0.
$$

The condition $4a^3+27b^2\neq0$ excludes repeated roots, so the curve has no singular point.

Bitcoin's curve fixes

$$
a=0,\qquad b=7,\qquad p=2^{256}-2^{32}-977.
$$

The prime $p$ in decimal is

$$
\begin{aligned}
p &= 115\,792\,089\,237\,316\,195\,423\,570\,985\\
  &\qquad 008\,687\,907\,853\,269\,984\,665\,640\,564\\
  &\qquad 039\,457\,584\,007\,908\,834\,671\,663.
\end{aligned}
$$

For secp256k1, the base point $G$ has order $n$, and $n$ equals the number of points on the curve:

$$
\begin{aligned}
n &= \lvert E(\mathbb F_p)\rvert\\
  &= 115\,792\,089\,237\,316\,195\,423\,570\,985\\
  &\qquad 008\,687\,907\,852\,837\,564\,279\,074\,904\\
  &\qquad 382\,605\,163\,141\,518\,161\,494\,337.
\end{aligned}
$$

Both $p$ and $n$ are 78-digit numbers near $2^{256}$; $n$ is slightly smaller than $p$.

### Adding two distinct points

For $P=(x_1,y_1)$ and $Q=(x_2,y_2)$ with $P\neq\pm Q$:

$$
\begin{aligned}
m &= \frac{y_2-y_1}{x_2-x_1},\\
x_3 &= m^2-x_1-x_2,\\
y_3 &= m(x_1-x_3)-y_1 \pmod p.
\end{aligned}
$$

Then $P+Q=(x_3,y_3)$.

### Doubling a point

For $P=Q$:

$$
\begin{aligned}
m &= \frac{3x_1^2+a}{2y_1},\\
x_3 &= m^2-2x_1,\\
y_3 &= m(x_1-x_3)-y_1 \pmod p.
\end{aligned}
$$

If $y_1=0$, the tangent is vertical and $2P=O$.

### The geometric steps

1. Draw the line through $P$ and $Q$.
2. The line meets the cubic at a third point $R$.
3. Reflect $R$ across the $x$-axis: $P+Q=(x_R,-y_R)$.
4. If the line is vertical, the third point is $O$; hence $P+(-P)=O$.
5. If $P=Q$, use the tangent at $P$; the same reflection rule doubles $P$.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 460" role="img" aria-labelledby="fig2-title fig2-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig2-title">Chord and tangent construction on the curve y squared equals x cubed plus 7</title>
  <desc id="fig2-desc">The curve y squared equals x cubed plus 7 is drawn over the real numbers. The chord through P and Q meets the curve again at R. Reflecting R across the x-axis gives P plus Q. Both ends of the curve meet at the point at infinity O.</desc>
  <defs>
    <marker id="fig2-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#94a3b8"/>
    </marker>
  </defs>
  <rect x="1" y="1" width="758" height="458" rx="16" fill="#0b1220" stroke="#243447"/>
  <g stroke="#1e293b" stroke-width="1">
    <line x1="300" y1="40" x2="300" y2="430"/>
    <line x1="60" y1="230" x2="700" y2="230"/>
    <line x1="160" y1="40" x2="160" y2="430" opacity="0.5"/>
    <line x1="230" y1="40" x2="230" y2="430" opacity="0.5"/>
    <line x1="370" y1="40" x2="370" y2="430" opacity="0.5"/>
    <line x1="440" y1="40" x2="440" y2="430" opacity="0.5"/>
    <line x1="510" y1="40" x2="510" y2="430" opacity="0.5"/>
    <line x1="60" y1="140" x2="700" y2="140" opacity="0.5"/>
    <line x1="60" y1="320" x2="700" y2="320" opacity="0.5"/>
  </g>
  <line x1="60" y1="230" x2="700" y2="230" stroke="#64748b" stroke-width="1.5" marker-end="url(#fig2-arrow)"/>
  <line x1="300" y1="430" x2="300" y2="40" stroke="#64748b" stroke-width="1.5" marker-end="url(#fig2-arrow)"/>
  <text x="705" y="235" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">x</text>
  <text x="308" y="52" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">y</text>
  <path d="M 529.5,35.0 L 525.5,39.3 L 521.4,43.5 L 517.4,47.6 L 513.4,51.7 L 509.3,55.7 L 505.3,59.7 L 501.3,63.6 L 497.2,67.4 L 493.2,71.2 L 489.1,74.9 L 485.1,78.5 L 481.1,82.1 L 477.0,85.6 L 473.0,89.0 L 468.9,92.3 L 464.9,95.6 L 460.9,98.8 L 456.8,101.9 L 452.8,104.9 L 448.8,107.8 L 444.7,110.6 L 440.7,113.4 L 436.6,116.0 L 432.6,118.6 L 428.6,121.0 L 424.5,123.4 L 420.5,125.6 L 416.5,127.8 L 412.4,129.9 L 408.4,131.8 L 404.3,133.7 L 400.3,135.4 L 396.3,137.0 L 392.2,138.6 L 388.2,140.0 L 384.1,141.3 L 380.1,142.5 L 376.1,143.7 L 372.0,144.7 L 368.0,145.6 L 364.0,146.4 L 359.9,147.1 L 355.9,147.8 L 351.8,148.4 L 347.8,148.8 L 343.8,149.3 L 339.7,149.6 L 335.7,149.9 L 331.7,150.1 L 327.6,150.3 L 323.6,150.4 L 319.5,150.5 L 315.5,150.6 L 311.5,150.6 L 307.4,150.6 L 303.4,150.6 L 299.4,150.6 L 295.3,150.6 L 291.3,150.6 L 287.2,150.7 L 283.2,150.7 L 279.2,150.8 L 275.1,150.9 L 271.1,151.0 L 267.0,151.2 L 263.0,151.5 L 259.0,151.8 L 254.9,152.2 L 250.9,152.6 L 246.9,153.1 L 242.8,153.8 L 238.8,154.5 L 234.7,155.4 L 230.7,156.3 L 226.7,157.4 L 222.6,158.7 L 218.6,160.1 L 214.6,161.7 L 210.5,163.5 L 206.5,165.6 L 202.4,167.8 L 198.4,170.4 L 194.4,173.4 L 190.3,176.7 L 186.3,180.6 L 182.2,185.1 L 178.2,190.5 L 174.2,197.3 L 170.1,206.5 L 166.1,230.0 L 166.1,230.0 L 170.1,253.5 L 174.2,262.7 L 178.2,269.5 L 182.2,274.9 L 186.3,279.4 L 190.3,283.3 L 194.4,286.6 L 198.4,289.6 L 202.4,292.2 L 206.5,294.4 L 210.5,296.5 L 214.6,298.3 L 218.6,299.9 L 222.6,301.3 L 226.7,302.6 L 230.7,303.7 L 234.7,304.6 L 238.8,305.5 L 242.8,306.2 L 246.9,306.9 L 250.9,307.4 L 254.9,307.8 L 259.0,308.2 L 263.0,308.5 L 267.0,308.8 L 271.1,309.0 L 275.1,309.1 L 279.2,309.2 L 283.2,309.3 L 287.2,309.3 L 291.3,309.4 L 295.3,309.4 L 299.4,309.4 L 303.4,309.4 L 307.4,309.4 L 311.5,309.4 L 315.5,309.4 L 319.5,309.5 L 323.6,309.6 L 327.6,309.7 L 331.7,309.9 L 335.7,310.1 L 339.7,310.4 L 343.8,310.7 L 347.8,311.2 L 351.8,311.6 L 355.9,312.2 L 359.9,312.9 L 364.0,313.6 L 368.0,314.4 L 372.0,315.3 L 376.1,316.3 L 380.1,317.5 L 384.1,318.7 L 388.2,320.0 L 392.2,321.4 L 396.3,323.0 L 400.3,324.6 L 404.3,326.3 L 408.4,328.2 L 412.4,330.1 L 416.5,332.2 L 420.5,334.4 L 424.5,336.6 L 428.6,339.0 L 432.6,341.4 L 436.6,344.0 L 440.7,346.6 L 444.7,349.4 L 448.8,352.2 L 452.8,355.1 L 456.8,358.1 L 460.9,361.2 L 464.9,364.4 L 468.9,367.7 L 473.0,371.0 L 477.0,374.4 L 481.1,377.9 L 485.1,381.5 L 489.1,385.1 L 493.2,388.8 L 497.2,392.6 L 501.3,396.4 L 505.3,400.3 L 509.3,404.3 L 513.4,408.3 L 517.4,412.4 L 521.4,416.5 L 525.5,420.7 L 529.5,425.0" fill="none" stroke="#38bdf8" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
  <line x1="165" y1="185.2" x2="455" y2="108.5" stroke="#fbbf24" stroke-width="2.5"/>
  <line x1="186.4" y1="180.5" x2="186.4" y2="279.5" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5 5"/>
  <circle cx="300" cy="150.6" r="6" fill="#22d3ee" stroke="#0b1220" stroke-width="2"/>
  <circle cx="440" cy="113.8" r="6" fill="#4ade80" stroke="#0b1220" stroke-width="2"/>
  <circle cx="186.4" cy="180.5" r="6" fill="#a78bfa" stroke="#0b1220" stroke-width="2"/>
  <circle cx="186.4" cy="279.5" r="6" fill="#f472b6" stroke="#0b1220" stroke-width="2"/>
  <text x="290" y="132" text-anchor="end" fill="#67e8f9" font-size="12.5" font-family="Source Sans Pro, sans-serif">P = (0, √7)</text>
  <text x="450" y="108" fill="#86efac" font-size="12.5" font-family="Source Sans Pro, sans-serif">Q = (2, √15)</text>
  <text x="198" y="176" fill="#c4b5fd" font-size="12.5" font-family="Source Sans Pro, sans-serif">R</text>
  <text x="198" y="193" fill="#94a3b8" font-size="11" font-family="Source Sans Pro, sans-serif">third intersection</text>
  <text x="198" y="292" fill="#f9a8d4" font-size="12.5" font-family="Source Sans Pro, sans-serif">−R = P + Q</text>
  <text x="540" y="40" fill="#fbbf24" font-size="12.5" font-family="Source Sans Pro, sans-serif">O at infinity</text>
  <text x="540" y="428" fill="#fbbf24" font-size="12.5" font-family="Source Sans Pro, sans-serif">O at infinity</text>
  <text x="540" y="56" fill="#94a3b8" font-size="11" font-family="Source Sans Pro, sans-serif">both ends meet here</text>
  <text x="540" y="444" fill="#94a3b8" font-size="11" font-family="Source Sans Pro, sans-serif">same projective point</text>
  <rect x="30" y="330" width="300" height="104" rx="10" fill="#0f1b2d" fill-opacity="0.95" stroke="#334155"/>
  <text x="44" y="352" fill="#7dd3fc" font-size="12.5" font-weight="700" font-family="Source Sans Pro, sans-serif">chord-and-tangent formulas</text>
  <text x="44" y="374" fill="#e2e8f0" font-size="12" font-family="Source Sans Pro, sans-serif">m = (y₂ − y₁)/(x₂ − x₁)</text>
  <text x="44" y="395" fill="#e2e8f0" font-size="12" font-family="Source Sans Pro, sans-serif">x₃ = m² − x₁ − x₂</text>
  <text x="44" y="416" fill="#e2e8f0" font-size="12" font-family="Source Sans Pro, sans-serif">y₃ = m(x₁ − x₃) − y₁</text>
  <text x="225" y="352" fill="#4ade80" font-size="12" font-family="Source Sans Pro, sans-serif">P + Q = −R</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 2.</em> The chord through P and Q meets y² = x³ + 7 at a third point R. Reflect R across the x-axis to get P + Q. Both ends of the real curve meet at the point at infinity O.</figcaption>
</figure>

### The toy curve over F17

Use the same equation with $p=17$:

$$
E(\mathbb F_{17}):y^2=x^3+7.
$$

Enumerate $x=0,\ldots,16$ and keep the values of $x^3+7$ that are quadratic residues. The nonzero rows:

| $x$ | Points $(x,y)$ | $x$ | Points $(x,y)$ |
|-----|----------------|-----|----------------|
| 1 | $(1,5)$, $(1,12)$ | 10 | $(10,2)$, $(10,15)$ |
| 2 | $(2,7)$, $(2,10)$ | 12 | $(12,1)$, $(12,16)$ |
| 3 | $(3,0)$ | 15 | $(15,4)$, $(15,13)$ |
| 5 | $(5,8)$, $(5,9)$ |  |  |
| 6 | $(6,6)$, $(6,11)$ |  |  |
| 8 | $(8,3)$, $(8,14)$ |  |  |

No solutions occur at $x=0,4,7,9,11,13,14,16$. The count is 17 affine points; adding $O$ gives 18 points.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 570" role="img" aria-labelledby="fig3-title fig3-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig3-title">The 18 points of y squared equals x cubed plus 7 over the field with 17 elements</title>
  <desc id="fig3-desc">A scatter plot of the 18 points of the curve over F17. Eight colored points are the nonzero multiples of G equals (1,5), which has order 9. Nine grey points are the remaining affine solutions, and O is the point at infinity.</desc>
  <rect x="1" y="1" width="758" height="568" rx="16" fill="#0b1220" stroke="#243447"/>
  <g stroke="#16213a" stroke-width="1">
    <line x1="80" y1="64" x2="80" y2="455"/>
    <line x1="115" y1="64" x2="115" y2="455"/>
    <line x1="150" y1="64" x2="150" y2="455"/>
    <line x1="185" y1="64" x2="185" y2="455"/>
    <line x1="220" y1="64" x2="220" y2="455"/>
    <line x1="255" y1="64" x2="255" y2="455"/>
    <line x1="290" y1="64" x2="290" y2="455"/>
    <line x1="325" y1="64" x2="325" y2="455"/>
    <line x1="360" y1="64" x2="360" y2="455"/>
    <line x1="395" y1="64" x2="395" y2="455"/>
    <line x1="430" y1="64" x2="430" y2="455"/>
    <line x1="465" y1="64" x2="465" y2="455"/>
    <line x1="500" y1="64" x2="500" y2="455"/>
    <line x1="535" y1="64" x2="535" y2="455"/>
    <line x1="570" y1="64" x2="570" y2="455"/>
    <line x1="605" y1="64" x2="605" y2="455"/>
    <line x1="640" y1="64" x2="640" y2="455"/>
    <line x1="675" y1="64" x2="675" y2="455"/>
    <line x1="80" y1="455" x2="675" y2="455"/>
    <line x1="80" y1="432" x2="675" y2="432"/>
    <line x1="80" y1="409" x2="675" y2="409"/>
    <line x1="80" y1="386" x2="675" y2="386"/>
    <line x1="80" y1="363" x2="675" y2="363"/>
    <line x1="80" y1="340" x2="675" y2="340"/>
    <line x1="80" y1="317" x2="675" y2="317"/>
    <line x1="80" y1="294" x2="675" y2="294"/>
    <line x1="80" y1="271" x2="675" y2="271"/>
    <line x1="80" y1="248" x2="675" y2="248"/>
    <line x1="80" y1="225" x2="675" y2="225"/>
    <line x1="80" y1="202" x2="675" y2="202"/>
    <line x1="80" y1="179" x2="675" y2="179"/>
    <line x1="80" y1="156" x2="675" y2="156"/>
    <line x1="80" y1="133" x2="675" y2="133"/>
    <line x1="80" y1="110" x2="675" y2="110"/>
    <line x1="80" y1="87" x2="675" y2="87"/>
    <line x1="80" y1="64" x2="675" y2="64"/>
  </g>
  <text x="690" y="477" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">x</text>
  <text x="55" y="55" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">y</text>
  <g fill="#64748b" font-size="11" font-family="Source Sans Pro, sans-serif">
    <text x="80" y="474" text-anchor="middle">0</text>
    <text x="255" y="474" text-anchor="middle">5</text>
    <text x="430" y="474" text-anchor="middle">10</text>
    <text x="605" y="474" text-anchor="middle">15</text>
    <text x="68" y="459" text-anchor="end">0</text>
    <text x="68" y="344" text-anchor="end">5</text>
    <text x="68" y="229" text-anchor="end">10</text>
    <text x="68" y="114" text-anchor="end">15</text>
  </g>
  <g fill="#64748b" opacity="0.75">
    <circle cx="185" cy="455" r="5"/>
    <circle cx="290" cy="317" r="5"/>
    <circle cx="290" cy="202" r="5"/>
    <circle cx="360" cy="386" r="5"/>
    <circle cx="360" cy="133" r="5"/>
    <circle cx="430" cy="409" r="5"/>
    <circle cx="430" cy="110" r="5"/>
    <circle cx="605" cy="363" r="5"/>
    <circle cx="605" cy="156" r="5"/>
  </g>
  <circle cx="115" cy="340" r="7" fill="#fbbf24" stroke="#0b1220" stroke-width="2"/>
  <circle cx="150" cy="225" r="7" fill="#fb923c" stroke="#0b1220" stroke-width="2"/>
  <circle cx="255" cy="248" r="7" fill="#f472b6" stroke="#0b1220" stroke-width="2"/>
  <circle cx="500" cy="432" r="7" fill="#c084fc" stroke="#0b1220" stroke-width="2"/>
  <circle cx="500" cy="87" r="7" fill="#a78bfa" stroke="#0b1220" stroke-width="2"/>
  <circle cx="255" cy="271" r="7" fill="#60a5fa" stroke="#0b1220" stroke-width="2"/>
  <circle cx="150" cy="294" r="7" fill="#22d3ee" stroke="#0b1220" stroke-width="2"/>
  <circle cx="115" cy="179" r="7" fill="#34d399" stroke="#0b1220" stroke-width="2"/>
  <g font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">
    <text x="127" y="345" fill="#fbbf24">G</text>
    <text x="162" y="230" fill="#fb923c">2G</text>
    <text x="267" y="253" fill="#f472b6">3G</text>
    <text x="512" y="437" fill="#c084fc">4G</text>
    <text x="512" y="92" fill="#a78bfa">5G</text>
    <text x="267" y="276" fill="#60a5fa">6G</text>
    <text x="162" y="299" fill="#22d3ee">7G</text>
    <text x="127" y="184" fill="#34d399">8G</text>
  </g>
  <circle cx="700" cy="150" r="18" fill="#0f172a" stroke="#fbbf24" stroke-width="2"/>
  <text x="700" y="158" text-anchor="middle" fill="#fbbf24" font-size="24" font-family="Source Sans Pro, sans-serif">∞</text>
  <text x="700" y="184" text-anchor="middle" fill="#fbbf24" font-size="12" font-family="Source Sans Pro, sans-serif">O = 9G</text>
  <rect x="80" y="495" width="600" height="52" rx="10" fill="#0f1b2d" stroke="#334155"/>
  <circle cx="100" cy="515" r="5" fill="#fbbf24"/>
  <text x="114" y="519" fill="#e2e8f0" font-size="12" font-family="Source Sans Pro, sans-serif">colored: multiples kG of G = (1,5), the subgroup of order 9</text>
  <circle cx="100" cy="538" r="5" fill="#64748b"/>
  <text x="114" y="542" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">grey: the other affine points; O is the point at infinity</text>
  <text x="660" y="519" text-anchor="end" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">E(F17): 18 points</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 3.</em> The 18 points of y² = x³ + 7 over F17. Colored points are the multiples kG; grey points are the remaining affine solutions. In the worked example P = G, Q = 7G, and P + Q = 8G.</figcaption>
</figure>

Over $\mathbb F_{17}$ the points look scattered; the chord rule is an algebraic relation modulo 17, not a Euclidean line.

### Worked addition

Take $P=(1,5)$ and $Q=(2,7)$.

Step 1, slope:

$$
m=\frac{7-5}{2-1}=2.
$$

Step 2, x-coordinate:

$$
x_3=2^2-1-2=1.
$$

Step 3, y-coordinate:

$$
y_3=2(1-1)-5=-5\equiv12\pmod{17}.
$$

Result:

$$
P+Q=(1,12).
$$

Check: $12^2=144\equiv8\pmod{17}$ and $1^3+7=8$.

### Worked doubling

Take $P=(1,5)$.

Step 1, slope:

$$
m=\frac{3\cdot1^2+0}{2\cdot5}=\frac{3}{10}.
$$

Inverse:

$$
10^{-1}\equiv12\pmod{17}\qquad(10\cdot12=120\equiv1).
$$

So

$$
m\equiv3\cdot12=36\equiv2\pmod{17}.
$$

Step 2, x-coordinate:

$$
x_3=2^2-2\cdot1=2.
$$

Step 3, y-coordinate:

$$
y_3=2(1-2)-5=-7\equiv10\pmod{17}.
$$

Result:

$$
2P=(2,10).
$$

### The scalar ladder

| $k$ | $kG$ | $k$ | $kG$ |
|-----|------|-----|------|
| 1 | $(1,5)$ | 6 | $(5,8)$ |
| 2 | $(2,10)$ | 7 | $(2,7)$ |
| 3 | $(5,9)$ | 8 | $(1,12)$ |
| 4 | $(12,1)$ | 9 | $O$ |
| 5 | $(12,16)$ |  |  |

$G$ has order 9. The full group has 18 points, so the subgroup generated by $G$ has index 2. The point $(3,0)$ has order 2. In the worked example, $P=G=(1,5)$, $Q=7G=(2,7)$, and $P+Q=8G=(1,12)$.

**Challenge 2.** Compute $2Q$ for $Q=(2,10)$ over $\mathbb F_{17}$ and confirm that it equals $4G=(12,1)$.

---

## 3. ECDH with concrete numbers

Alice and Bob use the public curve $y^2=x^3+7$ over $\mathbb F_{17}$ and the base point $G=(1,5)$ of order 9.

| Step | Alice | Bob |
|------|-------|-----|
| Private key | $a=3$ | $b=5$ |
| Public key | $A=aG=3G=(5,9)$ | $B=bG=5G=(12,16)$ |
| Send | $A$ to Bob | $B$ to Alice |
| Shared value | $S=aB=3\cdot(12,16)$ | $S=bA=5\cdot(5,9)$ |
| Rewrite | $B=-4G$, so $3B=-12G=6G$ | $5A=15G=6G$ |
| Result | $(5,8)$ | $(5,8)$ |

The step $B=-4G$ uses $4G=(12,1)$; its negative is $(12,-1)=(12,16)$.

$$
\begin{aligned}
3B &= 3(-4G) = -12G\\
   &= (-12+18)G = 6G = (5,8).
\end{aligned}
$$

$$
\begin{aligned}
5A &= 5(3G) = 15G\\
   &= (15-9)G = 6G = (5,8).
\end{aligned}
$$

Both sides obtain $(5,8)$. The identity

$$
a(bG)=b(aG)=abG
$$

holds because the group is abelian. In real ECDH, the x-coordinate 5 or a hash of the full point becomes the symmetric key.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 520" role="img" aria-labelledby="fig4-title fig4-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig4-title">ECDH key exchange with private keys 3 and 5 on the order-9 toy curve</title>
  <desc id="fig4-desc">Alice uses private key 3 and sends A equals 3G equals (5,9). Bob uses private key 5 and sends B equals 5G equals (12,16). Alice computes 3B and Bob computes 5A; both obtain 6G equals (5,8).</desc>
  <defs>
    <marker id="fig4-cyan" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#38bdf8"/>
    </marker>
    <marker id="fig4-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#fbbf24"/>
    </marker>
    <marker id="fig4-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#4ade80"/>
    </marker>
  </defs>
  <rect x="1" y="1" width="758" height="518" rx="16" fill="#0b1220" stroke="#243447"/>
  <text x="380" y="34" text-anchor="middle" fill="#94a3b8" font-size="12.5" font-family="Source Sans Pro, sans-serif">public: curve y² = x³ + 7, field F17, base point G = (1,5), order 9</text>
  <rect x="30" y="60" width="270" height="225" rx="14" fill="#0b1a2b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="165" y="92" text-anchor="middle" fill="#7dd3fc" font-size="20" font-weight="700" font-family="Source Sans Pro, sans-serif">Alice</text>
  <line x1="50" y1="108" x2="280" y2="108" stroke="#1e3a5f"/>
  <text x="50" y="132" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">private key</text>
  <text x="280" y="132" text-anchor="end" fill="#fbbf24" font-size="18" font-weight="700" font-family="Source Sans Pro, sans-serif">a = 3</text>
  <text x="50" y="171" fill="#e2e8f0" font-size="15" font-family="Source Sans Pro, sans-serif">A = aG = 3G</text>
  <text x="280" y="171" text-anchor="end" fill="#7dd3fc" font-size="15" font-weight="700" font-family="Source Sans Pro, sans-serif">(5, 9)</text>
  <text x="50" y="205" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">sends A to Bob</text>
  <rect x="460" y="60" width="270" height="225" rx="14" fill="#241a0d" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="595" y="92" text-anchor="middle" fill="#fbbf24" font-size="20" font-weight="700" font-family="Source Sans Pro, sans-serif">Bob</text>
  <line x1="480" y1="108" x2="710" y2="108" stroke="#4a3a1a"/>
  <text x="480" y="132" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">private key</text>
  <text x="710" y="132" text-anchor="end" fill="#fbbf24" font-size="18" font-weight="700" font-family="Source Sans Pro, sans-serif">b = 5</text>
  <text x="480" y="171" fill="#e2e8f0" font-size="15" font-family="Source Sans Pro, sans-serif">B = bG = 5G</text>
  <text x="710" y="171" text-anchor="end" fill="#fbbf24" font-size="15" font-weight="700" font-family="Source Sans Pro, sans-serif">(12, 16)</text>
  <text x="480" y="205" fill="#94a3b8" font-size="13" font-family="Source Sans Pro, sans-serif">sends B to Alice</text>
  <line x1="300" y1="140" x2="455" y2="140" stroke="#38bdf8" stroke-width="2.5" marker-end="url(#fig4-cyan)"/>
  <text x="380" y="130" text-anchor="middle" fill="#7dd3fc" font-size="12" font-family="Source Sans Pro, sans-serif">A = (5, 9)</text>
  <line x1="460" y1="200" x2="305" y2="200" stroke="#fbbf24" stroke-width="2.5" marker-end="url(#fig4-amber)"/>
  <text x="380" y="190" text-anchor="middle" fill="#fbbf24" font-size="12" font-family="Source Sans Pro, sans-serif">B = (12, 16)</text>
  <rect x="50" y="315" width="230" height="70" rx="10" fill="#0f172a" stroke="#334155"/>
  <text x="165" y="338" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">Alice computes</text>
  <text x="165" y="360" text-anchor="middle" fill="#e2e8f0" font-size="14" font-family="Source Sans Pro, sans-serif">S = aB = 3·(12, 16)</text>
  <text x="165" y="377" text-anchor="middle" fill="#4ade80" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">= 6G = (5, 8)</text>
  <rect x="480" y="315" width="230" height="70" rx="10" fill="#0f172a" stroke="#334155"/>
  <text x="595" y="338" text-anchor="middle" fill="#94a3b8" font-size="12" font-family="Source Sans Pro, sans-serif">Bob computes</text>
  <text x="595" y="360" text-anchor="middle" fill="#e2e8f0" font-size="14" font-family="Source Sans Pro, sans-serif">S = bA = 5·(5, 9)</text>
  <text x="595" y="377" text-anchor="middle" fill="#4ade80" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">= 6G = (5, 8)</text>
  <line x1="165" y1="385" x2="285" y2="420" stroke="#4ade80" stroke-width="2" marker-end="url(#fig4-green)"/>
  <line x1="595" y1="385" x2="475" y2="420" stroke="#4ade80" stroke-width="2" marker-end="url(#fig4-green)"/>
  <rect x="285" y="415" width="190" height="60" rx="12" fill="#10261c" stroke="#4ade80" stroke-width="2"/>
  <text x="380" y="440" text-anchor="middle" fill="#4ade80" font-size="15" font-weight="700" font-family="Source Sans Pro, sans-serif">shared secret</text>
  <text x="380" y="463" text-anchor="middle" fill="#e2e8f0" font-size="16" font-family="Source Sans Pro, sans-serif">S = (5, 8)</text>
  <text x="380" y="500" text-anchor="middle" fill="#94a3b8" font-size="12.5" font-family="Source Sans Pro, sans-serif">Eve sees G, A, B. Recovering a or b requires solving ECDLP.</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 4.</em> Alice and Bob send public keys 3G and 5G. Alice computes 3B, Bob computes 5A, and both obtain 6G = (5,8) because a(bG) = b(aG).</figcaption>
</figure>

An eavesdropper sees $G$, $A=3G$, and $B=5G$. Recovering $a=3$ or $b=5$ requires solving the elliptic-curve discrete logarithm problem. On this toy group, brute force finds the answer in at most 8 steps. On secp256k1, the search space is about $2^{256}$.

**Challenge 3.** With $a=4$ and $b=7$, compute $A=4G$, $B=7G$, and both shared secrets. Confirm that $aB=bA$.

---

## 4. Why 256 bits suffice: security per bit

| Scheme | Public key size | Approximate security | Relative speed |
|--------|-----------------|----------------------|----------------|
| RSA-2048 | 2048 bits | 112 bits | baseline |
| RSA-3072 | 3072 bits | 128 bits | slower |
| secp256k1 | 256 bits | 128 bits | faster |

A 256-bit ECC public key gives about the same security as a 3072-bit RSA key. The ratio is

$$
\frac{3072}{256}=12,
$$

so the ECC key is 12 times shorter. Verification is also faster, which matters when thousands of Bitcoin nodes validate the same signatures.

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 340" role="img" aria-labelledby="fig5-title fig5-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig5-title">Key size and security level for RSA-2048, RSA-3072, and secp256k1</title>
  <desc id="fig5-desc">Two bar panels. The public key size panel shows RSA-2048 at 2048 bits, RSA-3072 at 3072 bits, and secp256k1 at 256 bits. The security level panel shows about 112 bits, 128 bits, and 128 bits respectively.</desc>
  <rect x="1" y="1" width="758" height="338" rx="16" fill="#0b1220" stroke="#243447"/>
  <line x1="380" y1="30" x2="380" y2="300" stroke="#243447"/>
  <text x="190" y="55" text-anchor="middle" fill="#7dd3fc" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">public key size (bits)</text>
  <text x="570" y="55" text-anchor="middle" fill="#fbbf24" font-size="14" font-weight="700" font-family="Source Sans Pro, sans-serif">security level (bits)</text>
  <g font-size="12" font-family="Source Sans Pro, sans-serif">
    <text x="45" y="115" fill="#e2e8f0">RSA-2048</text>
    <text x="45" y="175" fill="#e2e8f0">RSA-3072</text>
    <text x="45" y="235" fill="#e2e8f0">secp256k1</text>
    <text x="405" y="115" fill="#e2e8f0">RSA-2048</text>
    <text x="405" y="175" fill="#e2e8f0">RSA-3072</text>
    <text x="405" y="235" fill="#e2e8f0">ECC</text>
  </g>
  <rect x="135" y="101" width="147" height="18" rx="5" fill="#60a5fa"/>
  <rect x="135" y="161" width="220" height="18" rx="5" fill="#818cf8"/>
  <rect x="135" y="221" width="18" height="18" rx="5" fill="#fbbf24"/>
  <text x="290" y="115" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">2048</text>
  <text x="363" y="175" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">3072</text>
  <text x="161" y="235" fill="#fbbf24" font-size="12" font-family="Source Sans Pro, sans-serif">256</text>
  <rect x="470" y="101" width="193" height="18" rx="5" fill="#60a5fa"/>
  <rect x="470" y="161" width="220" height="18" rx="5" fill="#818cf8"/>
  <rect x="470" y="221" width="220" height="18" rx="5" fill="#fbbf24"/>
  <text x="671" y="115" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">112</text>
  <text x="698" y="175" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">128</text>
  <text x="698" y="235" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">128</text>
  <text x="380" y="288" text-anchor="middle" fill="#94a3b8" font-size="12.5" font-family="Source Sans Pro, sans-serif">same security level, different key sizes</text>
  <text x="380" y="312" text-anchor="middle" fill="#64748b" font-size="11" font-family="Source Sans Pro, sans-serif">the two panels use different horizontal scales</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 5.</em> A 256-bit secp256k1 key and a 3072-bit RSA key both target about 128-bit classical security. The key-size bars use one scale; the security bars use another.</figcaption>
</figure>

Pollard's rho solves the discrete logarithm in a generic group of order $n$ in about

$$
\sqrt{n}\approx2^{128}
$$

group operations when $n\approx2^{256}$. No classical algorithm known solves ECDLP on a general 256-bit curve faster than this. A quantum computer running Shor's algorithm would break ECDLP, so lattice-based and isogeny-based post-quantum schemes are being developed. The 128-bit figure is classical security, not post-quantum security.

Bitcoin uses ECDSA over secp256k1. Each signature and public-key hash fits in script and block space, and verification is cheap enough for a large peer-to-peer network.

---

## 5. The historical chain

<figure markdown="0" style="margin:2rem 0;overflow-x:auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 690" role="img" aria-labelledby="fig6-title fig6-desc" style="display:block;width:100%;min-width:680px;height:auto;">
  <title id="fig6-title">Timeline from Brunelleschi's vanishing point to Bitcoin's secp256k1</title>
  <desc id="fig6-desc">A vertical timeline with nine entries: Brunelleschi in 1415 to 1420, Desargues in 1639, Poncelet in 1822, Abel and Galois in 1829 to 1832, Poincare in 1901, Miller and Koblitz in 1985, ECC toolkits in 2004, Bitcoin in 2009, and wide ECC deployment in 2025.</desc>
  <rect x="1" y="1" width="758" height="688" rx="16" fill="#0b1220" stroke="#243447"/>
  <line x1="380" y1="35" x2="380" y2="655" stroke="#334155" stroke-width="2"/>
  <rect x="35" y="45" width="315" height="50" rx="10" fill="#0e1726" stroke="#38bdf8" stroke-opacity="0.55"/>
  <line x1="350" y1="70" x2="373" y2="70" stroke="#38bdf8" stroke-width="1.5"/>
  <circle cx="380" cy="70" r="7" fill="#38bdf8" stroke="#0b1220" stroke-width="2"/>
  <text x="47" y="64" fill="#38bdf8" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">1415–1420</text>
  <text x="47" y="83" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">Brunelleschi: vanishing point in perspective</text>
  <rect x="410" y="110" width="315" height="50" rx="10" fill="#0e1726" stroke="#fbbf24" stroke-opacity="0.55"/>
  <line x1="387" y1="135" x2="410" y2="135" stroke="#fbbf24" stroke-width="1.5"/>
  <circle cx="380" cy="135" r="7" fill="#fbbf24" stroke="#0b1220" stroke-width="2"/>
  <text x="422" y="129" fill="#fbbf24" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">1639</text>
  <text x="422" y="148" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">Desargues: projective geometry</text>
  <rect x="35" y="175" width="315" height="50" rx="10" fill="#0e1726" stroke="#f472b6" stroke-opacity="0.55"/>
  <line x1="350" y1="200" x2="373" y2="200" stroke="#f472b6" stroke-width="1.5"/>
  <circle cx="380" cy="200" r="7" fill="#f472b6" stroke="#0b1220" stroke-width="2"/>
  <text x="47" y="194" fill="#f472b6" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">1822</text>
  <text x="47" y="213" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">Poncelet: points at infinity formalized</text>
  <rect x="410" y="240" width="315" height="50" rx="10" fill="#0e1726" stroke="#a78bfa" stroke-opacity="0.55"/>
  <line x1="387" y1="265" x2="410" y2="265" stroke="#a78bfa" stroke-width="1.5"/>
  <circle cx="380" cy="265" r="7" fill="#a78bfa" stroke="#0b1220" stroke-width="2"/>
  <text x="422" y="259" fill="#a78bfa" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">1829–1832</text>
  <text x="422" y="278" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">Abel and Galois: elliptic integrals, groups</text>
  <rect x="35" y="305" width="315" height="50" rx="10" fill="#0e1726" stroke="#4ade80" stroke-opacity="0.55"/>
  <line x1="350" y1="330" x2="373" y2="330" stroke="#4ade80" stroke-width="1.5"/>
  <circle cx="380" cy="330" r="7" fill="#4ade80" stroke="#0b1220" stroke-width="2"/>
  <text x="47" y="324" fill="#4ade80" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">1901</text>
  <text x="47" y="343" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">Poincaré: rational points form an abelian group</text>
  <rect x="410" y="370" width="315" height="50" rx="10" fill="#0e1726" stroke="#fb923c" stroke-opacity="0.55"/>
  <line x1="387" y1="395" x2="410" y2="395" stroke="#fb923c" stroke-width="1.5"/>
  <circle cx="380" cy="395" r="7" fill="#fb923c" stroke="#0b1220" stroke-width="2"/>
  <text x="422" y="389" fill="#fb923c" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">1985</text>
  <text x="422" y="408" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">Miller and Koblitz: elliptic-curve cryptography</text>
  <rect x="35" y="435" width="315" height="50" rx="10" fill="#0e1726" stroke="#22d3ee" stroke-opacity="0.55"/>
  <line x1="350" y1="460" x2="373" y2="460" stroke="#22d3ee" stroke-width="1.5"/>
  <circle cx="380" cy="460" r="7" fill="#22d3ee" stroke="#0b1220" stroke-width="2"/>
  <text x="47" y="454" fill="#22d3ee" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">2004</text>
  <text x="47" y="473" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">ECC toolkits enter common use</text>
  <rect x="410" y="500" width="315" height="50" rx="10" fill="#0e1726" stroke="#f87171" stroke-opacity="0.55"/>
  <line x1="387" y1="525" x2="410" y2="525" stroke="#f87171" stroke-width="1.5"/>
  <circle cx="380" cy="525" r="7" fill="#f87171" stroke="#0b1220" stroke-width="2"/>
  <text x="422" y="519" fill="#f87171" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">2009</text>
  <text x="422" y="538" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">Bitcoin: secp256k1 ECDSA</text>
  <rect x="35" y="565" width="315" height="50" rx="10" fill="#0e1726" stroke="#34d399" stroke-opacity="0.55"/>
  <line x1="350" y1="590" x2="373" y2="590" stroke="#34d399" stroke-width="1.5"/>
  <circle cx="380" cy="590" r="7" fill="#34d399" stroke="#0b1220" stroke-width="2"/>
  <text x="47" y="584" fill="#34d399" font-size="12" font-weight="700" font-family="Source Sans Pro, sans-serif">2025</text>
  <text x="47" y="603" fill="#cbd5e1" font-size="12" font-family="Source Sans Pro, sans-serif">ECC widespread; post-quantum research</text>
  <rect x="180" y="640" width="400" height="34" rx="10" fill="#0f172a" stroke="#334155"/>
  <text x="380" y="662" text-anchor="middle" fill="#e2e8f0" font-size="13" font-family="Source Sans Pro, sans-serif">point at infinity → group identity → ECDH</text>
</svg>
<figcaption style="margin-top:0.6rem;text-align:center;color:#94a3b8;font-size:0.92rem;line-height:1.5;"><em>Figure 6.</em> The sequence of results that connects the vanishing point to secp256k1. Each entry supplies an object used by the next.</figcaption>
</figure>

The chain has one continuous technical thread. Brunelleschi's vanishing point is a point at infinity; Desargues and Poncelet formalize projective geometry; Abel and Galois supply elliptic functions and groups; Poincaré puts the group law on the rational points; Miller and Koblitz turn the discrete log into a public-key system; Bitcoin fixes the curve to secp256k1.

**Final challenge.** Alice chooses $a=2$, Bob chooses $b=4$ in the order-9 subgroup generated by $G=(1,5)$. Compute $A$, $B$, and the shared secret. Recover Alice's private key from $A$ by listing $1G,2G,\ldots$ until you reach $A$. State why the same search is infeasible on secp256k1, where $n\approx1.158\times10^{77}$.

---

## References and related posts

- Scientific American, [This Bitcoin Encryption Comes From Renaissance Art and Math](https://www.scientificamerican.com/article/this-bitcoin-encryption-comes-from-renaissance-art-and-math/).
- SECG, [SEC 2: Recommended Elliptic Curve Domain Parameters, Version 2.0](https://www.secg.org/sec2-v2.pdf). Source for the secp256k1 parameters.
- Related post: [Why You Can Add Points on a Curve]({% post_url 2026-08-30-chord-and-tangent-group-law %}) derives the chord-and-tangent law over arbitrary fields.
- Related post: [Counting Points, Keeping Secrets]({% post_url 2026-08-30-point-counting-hasse-cryptography %}) covers point counting, Hasse's bound, and the move to cryptography.
