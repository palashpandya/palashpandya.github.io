---
title: Absolutely maximally entangled states
description: Absolutely maximally entangled states: explicit AME constructions, existence ranges in composite dimensions, mixed-phase families and real AME(4,6).
layout: default
date_created: 2026-10-08
last_modified_at: 2026-12-22
permalink: /research/ame/
---
<section class="page-head">
<p class="eyebrow">Research / Multipartite entanglement</p>
<h1>Absolutely maximally entangled states</h1>
{% include page-dates.html %}
<p class="lede">Mathematical structures at the intersection of multipartite entanglement, quantum error correction, and numerical optimization.</p>
</section>
<article class="prose">
<h2>Definition</h2>
<p>A pure state \(|\psi\rangle\in(\mathbb C^d)^{\otimes n}\) is absolutely maximally entangled, denoted AME\((n,d)\), if each reduction to \(\lfloor n/2\rfloor\) parties is maximally mixed:</p>
<p>\[\rho_A=\operatorname{Tr}_{A^c}(|\psi\rangle\langle\psi|)=\frac{I_{d^{|A|}}}{d^{|A|}},\qquad |A|=\lfloor n/2\rfloor.\]</p>
<p>Reductions on smaller subsets are then maximally mixed as well. The existence and explicit construction of such states depend on the number of parties and their local dimension.</p>
<h2>Why study them?</h2>
<p>AME states connect multipartite entanglement to quantum error-correcting codes, combinatorial designs, and multiunitary structures. These connections provide complementary algebraic, geometric, and computational ways to study existence and construction problems.</p>
<h2>Computational viewpoint</h2>
<p>One diagnostic is the sum of squared deviations from maximal mixing across the relevant bipartitions:</p>
<p>\[\mathcal L(\psi)=\sum_{|A|=\lfloor n/2\rfloor}\left\|\rho_A-\frac{I}{d^{|A|}}\right\|_F^2.\]</p>
<p>For normalized pure states, \(\mathcal L(\psi)=0\) if and only if the state is AME. Finding low values numerically is not by itself an existence proof; careful validation is essential.</p>
<h2>Composite dimensions beyond product constructions — Version 2 (2026)</h2>
<p>The publicly available revised preprint generalizes coupled-branch constructions to mixed seeds of arbitrary local dimension and spectrum, and develops mixed-phase cancellation over odd finite fields. Version 2 (18 December 2026) gives explicit AME(11,12), AME(13,15), AME(13,21), AME(13,24) and further states, establishing existence for every integer d ≥ 7, 43, 211 and 1525 at N = 11, 13, 15 and 17, respectively. These are explicit sufficient ranges. The revision also gives AME(13,60) and AME(13,66), and sharply improves the fifteen-party bound. The paper distinguishes continuous families from states that are locally isolated modulo local unitaries. Preprint: <a href="https://arxiv.org/abs/2612.00509v2">arXiv:2612.00509v2</a>. The <a href="https://github.com/palashpandya/ame-constructions-composite">public companion code and data</a> are available.</p>
<p><a class="link-arrow" href="{{ '/research/ame/composite-dimensions/' | relative_url }}">Read the composite-dimensions preprint overview →</a> · <a href="https://arxiv.org/html/2612.00509v2">Read v2 ↗</a> · <a href="https://github.com/palashpandya/ame-constructions-composite/tree/main/supplement">Supplement ↗</a></p>
<h2>Four new AME existence results at eleven and thirteen parties (2026)</h2>
<p>AME(11,12) fills the remaining gap for eleven parties, establishing existence for every integer d ≥ 7. A minimum-rank ternary mixture gives AME(13,3q) for every prime power q ≥ 5, including AME(13,15), AME(13,21) and AME(13,24). Research announcement: thirteen-party discoveries on 12 December and eleven-party discovery on 14 December 2026; now included in the public v2 preprint.</p>
<p><a class="link-arrow" href="{{ '/research/ame/ame-13-new-cells/' | relative_url }}">Read the research announcement →</a></p>
<h2>AME(13,26): thirteen 26-level systems (2026)</h2>
<p>An explicit AME(13,26) state combines the binary Paley graph on thirteen vertices, a bipartite Cauchy phase over \(\mathbb F_{13}\), and Hermite coupling. Every six-party reduction is maximally mixed, with all 1,249,248 signed cancellation conditions verified exactly across 1,716 balanced cuts. This reaches local dimension 26 beyond the available parent-coupling construction. Research note, 25 November 2026. The construction and a shorter proof now appear in Section IV.4 of <a href="{{ '/research/ame/composite-dimensions/' | relative_url }}">the preprint overview</a> (<a href="https://arxiv.org/abs/2612.00509v2">arXiv:2612.00509v2</a>); the <a href="https://github.com/palashpandya/ame-constructions-composite">public companion code and data</a> include its exact checks.</p>
<p><a class="link-arrow" href="{{ '/research/ame/ame-13-26/' | relative_url }}">Read the AME(13,26) research note →</a></p>
<h2>Mixed-phase AME(9,6) and AME(7,6) states (2026)</h2>
<p>The earlier research note records 313 exactly certified states. The new preprint reports 213 nine-party and 500 seven-party states, including 212 equivalence classes among the 213 nine-party records, at least 99 classes among the first 100 seven-party records, two distinct continuous nine-party families, and full-space local isolation of 211 nine-party states including Kitamura’s. See <a href="{{ '/research/ame/composite-dimensions/#six-level-states' | relative_url }}">the updated results</a>.</p>
<p><a class="link-arrow" href="{{ '/research/ame/mixed-phase-ame6/' | relative_url }}">Read the mixed-phase research note →</a></p>
<h2>Coupled-branch AME families (2026)</h2>
<p>Explicit AME(N,2q) families for N = 9, 11, 13, 15 and 17, with q an odd prime power in the stated ranges. The companion work records 23 exactly certified coupled examples, including AME(15,18), and symmetric realizations. Together with existing inputs, the nine-party constructions establish AME(9,d) existence for every integer d ≥ 3. Preprint: <a href="https://arxiv.org/abs/2611.17216">arXiv:2611.17216</a> (2026; v2, 13 November). The <a href="https://github.com/palashpandya/coupled-branch-ame">companion code and certificates are public</a>.</p>
<p><a class="link-arrow" href="{{ '/research/ame/coupled-branch-families/' | relative_url }}">Read the coupled-branch note →</a></p>
<h2>Selected research: real AME(4,6) states</h2>
<p>A 60-term real AME(4,6) construction with a block-orthogonal description, closed-form continuous families, and a classification of 4,096 real states into 20 equivalence classes on two associated supports. Preprint: <a href="https://arxiv.org/abs/2610.16673">arXiv:2610.16673</a> (2026). The <a href="https://github.com/palashpandya/real-ame46">companion code and data are public</a>.</p>
<p><a class="link-arrow" href="{{ '/research/ame/real-ame46/' | relative_url }}">Read the research note →</a></p>
<p><a class="link-arrow" href="{{ '/research/' | relative_url }}">← All research areas</a></p>
</article>
