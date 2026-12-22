---
title: Four new AME existence results at eleven and thirteen parties
description: Discoveries of 12 and 14 December 2026: AME(11,12), AME(13,15), AME(13,21) and AME(13,24), now in arXiv:2612.00509v2.
layout: default
permalink: /research/ame/ame-13-new-cells/
date_created: 2026-12-12
last_modified_at: 2026-12-22
---
<section class="page-head">
<p class="eyebrow">Research announcement · December 2026 · <a href="https://arxiv.org/abs/2612.00509v2">arXiv:2612.00509v2</a></p>
<h1>Four new AME existence results at eleven and thirteen parties</h1>
{% include page-dates.html %}
<p class="lede">AME(11,12) fills the remaining gap for eleven parties, establishing existence for every integer d ≥ 7. A minimum-rank ternary mixture gives AME(13,3q) for every prime power q ≥ 5, including AME(13,15), AME(13,21) and AME(13,24).</p>
</section>

<article class="prose">

<h2>Eleven-party result — 14 December 2026</h2>
<p>The explicit AME(11,12) state is a superposition of three product branches, each pairing a basis state of a rank-three, five-uniform ternary stabilizer mixture with a local Pauli translate of an AME(11,4) state. Each party holds a qutrit and a four-level system, giving local dimension 12.</p>
<p>The two factors share the task of eliminating interference. Of the 462 five-party subsets, only 30 can support a cross term in the ternary factor; the four-level factor allows cross terms on 105 subsets, none of which overlaps those 30. The diagonal terms supply the maximally mixed reduction. Thus the construction is exact on every cut:</p>
<div class="family-equations">
\[
\rho_A=\frac{I_{12^5}}{12^5},\qquad |A|=5.
\]
</div>
<p>Together with the other constructions and known states, this establishes <strong>AME(11,d) for every integer d ≥ 7</strong>.</p>

<h2>Thirteen-party results — 12 December 2026</h2>
<p>I have obtained explicit constructions of three absolutely maximally entangled states:</p>
<ul>
<li><strong>AME(13,15)</strong></li>
<li><strong>AME(13,21)</strong></li>
<li><strong>AME(13,24)</strong></li>
</ul>
<p>All three states arise from one construction. A six-uniform ternary mixed state of thirteen parties has rank three, which meets an exact lower bound on the rank for arbitrary spectra. Its three orthonormal code states are paired with three projected branches of an AME(14,q) parent. The parent eliminates every cross term on every six-party cut. The resulting family is</p>
<div class="family-equations">
\[
\mathrm{AME}(13,3q),\qquad q\ge 5\ \text{a prime power}.
\]
</div>
<p>The smallest choices \(q=5,7,8\) yield the three announced dimensions. Unlike a direct product construction, this does not require a pure AME(13,3) state.</p>
<p>For each of these local dimensions \(d\), every six-party reduced density matrix satisfies</p>
<div class="family-equations">
\[
\rho_A=\frac{I_{d^6}}{d^6},\qquad |A|=6.
\]
</div>
<p>Consequently, all smaller subsystems are maximally mixed as well.</p>

<h2>Exact verification</h2>
<p>All four results follow from exact mathematical constructions rather than numerical approximations. The AME(11,12) state has two independent tests in the public supplementary data. The AME(13,15) and AME(13,21) states have additionally been directly certified through computational verification.</p>

<h2>Research status</h2>
<p>These discoveries are included in the now-public <a href="https://arxiv.org/abs/2612.00509v2">version 2</a> of <em>Absolutely maximally entangled states in composite dimensions beyond product constructions</em>, dated 18 December 2026. The <a href="https://github.com/palashpandya/ame-constructions-composite">public companion repository</a> provides construction data and exact verification code. This announcement retains the original discovery dates above.</p>
<p>The same revision gives AME(13,66) and AME(13,60) by correlating logical registers, and establishes sufficient existence thresholds of d ≥ 43, 211 and 1525 at thirteen, fifteen and seventeen parties.</p>
<p><a class="link-arrow" href="{{ '/research/ame/composite-dimensions/' | relative_url }}">Read the full preprint overview →</a> &nbsp; <a href="https://arxiv.org/html/2612.00509v2">Read v2 ↗</a> &nbsp; <a href="https://arxiv.org/pdf/2612.00509v2">PDF ↗</a> &nbsp; <a href="https://github.com/palashpandya/ame-constructions-composite/tree/main/supplement">Supplementary data and checks ↗</a></p>

<p><a class="link-arrow" href="{{ '/research/ame/' | relative_url }}">← Back to AME research</a></p>
</article>
