---
title: Absolutely maximally entangled states in composite dimensions beyond product constructions
description: Generalized seed coupling, mixed-phase constructions, explicit AME existence ranges, and continuous families and local isolation in composite dimensions.
layout: default
permalink: /research/ame/composite-dimensions/
date_created: 2026-12-04
last_modified_at: 2026-12-18
---
<section class="page-head">
<p class="eyebrow">Research preprint · <a href="https://arxiv.org/abs/2612.00509">arXiv:2612.00509</a></p>
<h1>Absolutely maximally entangled states in composite dimensions beyond product constructions</h1>
{% include page-dates.html %}
<p class="lede">Constructions through uniform mixed states and interference cancellation, with improved existence ranges for eleven, thirteen, fifteen and seventeen parties and exact tests of continuous freedom and local isolation.</p>
</section>

<article class="prose">

<p>This page summarizes my preprint <a href="https://arxiv.org/abs/2612.00509"><em>Absolutely maximally entangled states in composite dimensions beyond product constructions</em></a> (arXiv:2612.00509, v1 submitted 30 November 2026). This overview incorporates version 2, submitted 18 December 2026 and expected to appear on arXiv on 21 December; the accompanying code and data are already public. Factoring each local system does not generally produce an AME state by tensor products, because the required states of the factors may not exist. The paper instead uses interference cancellation between branches and compares a modular coupling construction with cancellation in mixed-phase states.</p>

<h2>Generalized coupling from uniform mixed seeds</h2>
<p>For \(N=2k+1\), let \(\rho\) be a \(k\)-uniform density matrix on \(N\) parties of local dimension \(r\), with rank \(R\) and spectral decomposition \(\rho=\sum_{\mu=1}^{R}\lambda_\mu|u_\mu\rangle\langle u_\mu|\). An AME\((N+1,q)\) parent supplies \(q\) projected branches. If \(q\ge R\), choose \(R\) of these branches and form</p>
<div class="family-equations">
\[
|\Psi\rangle=\sum_{\mu=1}^{R}\sqrt{\lambda_\mu}\,
|u_\mu\rangle\otimes|v_\mu\rangle .
\]
</div>
<p>The parent branches eliminate reduced cross terms between distinct branch labels, and their diagonal reductions are maximally mixed. The seed then supplies the required maximally mixed reduction on the small factor. The resulting pure state is AME\((N,rq)\). This extends the <a href="{{ '/research/ame/coupled-branch-families/' | relative_url }}">earlier coupled-branch construction</a> beyond binary seeds, with no restriction to equal eigenvalues.</p>

<h2>New constructions and existence ranges</h2>
<h3>Eleven parties: closing the gap at twelve levels</h3>
<p>For AME(11,12), three ternary code states are paired with three Pauli translates of an AME(11,4) state. The ternary and four-level factors can support off-diagonal branch terms on 30 and 105 of the 462 five-party cuts, respectively, and these two sets are disjoint. Thus all cross terms vanish and the diagonal terms give the required maximally mixed reduction. This completes the existence range d ≥ 7. The earlier merged rank-three six-level seed still gives AME(11,30).</p>
<h3>Thirteen parties: reducing the rank of uniform mixtures</h3>
<p>A six-uniform ternary stabilizer mixture of rank three attains the exact rank lower bound. Pairing its three eigenvectors with branches of an AME(14,q) parent gives AME(13,3q) for every prime power q ≥ 5, in particular AME(13,15), AME(13,21) and AME(13,24). Correlating the logical registers of the binary and ternary seeds reduces the six-level seed rank from 48 to 8, giving AME(13,66). Similarly, correlating ternary and four-level seeds reduces the twelve-level seed rank from 12 to 2, giving AME(13,60). These constructions and products establish existence at every integer d ≥ 43.</p>
<p><a class="link-arrow" href="{{ '/research/ame/ame-13-new-cells/' | relative_url }}">Read the eleven- and thirteen-party announcement →</a></p>
<h3>Fifteen and seventeen parties</h3>
<p>Further uniform mixtures, direct constructions and products give AME(15,d) for every integer d ≥ 211 and AME(17,d) for every integer d ≥ 1525. At fifteen parties the direct examples include dimensions 28, 35, 40, 140, 420 and 840; the ternary seed has rank nine. At seventeen parties, correlated logical-register constructions give uniform seeds of ranks 216 and 128 at six and twelve levels, respectively. The finite coverage checks and the seed data are provided in the public supplement.</p>
<div class="research-table-wrap" role="region" aria-label="AME existence results in composite dimensions" tabindex="0">
<table class="research-table">
<thead><tr><th scope="col">Parties</th><th scope="col">Local dimension</th><th scope="col">Construction</th></tr></thead>
<tbody>
<tr><th scope="row">11</th><td>\(3q,\ 6q,\ q\ge 5\)</td><td>Rank-three seeds and products</td></tr>
<tr><th scope="row">11</th><td>Every integer \(d\ge 7\)</td><td>Includes AME(11,12) by complementary-cut cancellation</td></tr>
<tr><th scope="row">13</th><td>\(3q,\ q\ge 5\)</td><td>Ternary seed of rank 3</td></tr>
<tr><th scope="row">13</th><td>\(4q,\ q\ge 5\)</td><td>Four-level seed of rank 4</td></tr>
<tr><th scope="row">13</th><td>\(6q,\ q\ge 8\)</td><td>Six-level seed of rank 8</td></tr>
<tr><th scope="row">13</th><td>\(12q,\ q\ge 5\)</td><td>Twelve-level seed of rank 2</td></tr>
<tr><th scope="row">13</th><td>Every integer \(d\ge 43\)</td><td>Combined constructions and products</td></tr>
<tr><th scope="row">15</th><td>\(3q,\ q\ge 9\)</td><td>Ternary seed of rank 9</td></tr>
<tr><th scope="row">15</th><td>Every integer \(d\ge 211\)</td><td>Combined constructions and products</td></tr>
<tr><th scope="row">17</th><td>Every integer \(d\ge 1525\)</td><td>Combined constructions and products</td></tr>
<tr><th scope="row">13</th><td>26</td><td>Mixed-phase Hermite coupling</td></tr>
</tbody>
</table>
</div>
<p>Here \(q\) is a prime power in the family rows. These are the sufficient ranges in Table I of the revised manuscript; they are not nonexistence bounds.</p>

<h2>Mixed-phase cancellation and AME(13,26)</h2>
<p>When each party consists of a qubit and an odd-prime-power system, extend Kitamura's mixed-phase form by using a binary graph sign and a finite-field additive character:</p>
<div class="family-equations">
\[
\psi(x,y)=(2q)^{-N/2}(-1)^{f_G(x)}
\chi\!\left(f_H(x)+x^{\mathsf T}By+f_C(y)\right).
\]
</div>
<p>For a symmetric zero-diagonal matrix \(M\), \(f_M(z)=\sum_{i\lt j}M_{ij}z_i z_j\). Here \(\chi\) is the standard additive character of \(\mathbb F_q\); \(G\) determines the binary signs, and \(H,B,C\) determine the finite-field phases. On each balanced cut the finite-field summation first imposes a linear equation, and a binary sign cancellation removes the surviving off-diagonal entries.</p>
<p>At thirteen parties the Paley graph, bipartite Cauchy matrix and a closed Hermite interpolation formula give an explicit AME(13,26) state. Section IV D and Appendices F–G reduce its proof to 32 symmetry-orbit representatives and report an independent exact check on all 1,716 balanced cuts. The original November 25 research note gives the construction and detailed verification:</p>
<p><a class="link-arrow" href="{{ '/research/ame/ame-13-26/' | relative_url }}">Read the AME(13,26) research note →</a></p>

<h2 id="six-level-states">Continuous families and locally isolated six-level states</h2>
<p>The mixed-phase search produces 213 AME(9,6) records from 220 runs and 500 AME(7,6) records from 500 runs. An exact realignment invariant yields 212 equivalence classes among the nine-party records, separate from Kitamura's reference state; among the first 100 seven-party records it certifies at least 99 classes. Equivalence here permits local unitaries and permutations of the parties.</p>
<p>Exact deformation tests identify two distinct continuous nine-party families, each containing uncountably many inequivalent states. The paper proves that two of the three original phase curves belong to one family, related by a local unitary, while the third is distinct. The contrast is particularly sharp: Kitamura's state and 210 other AME(9,6) states are locally isolated in the full AME state space modulo local unitaries. Exact rank bounds give a real linearized kernel of dimension 316, accounted for entirely by the local-unitary orbit.</p>
<p><a class="link-arrow" href="{{ '/research/ame/mixed-phase-ame6/' | relative_url }}">Read the earlier mixed-phase research note →</a></p>

<h2>Scope and open problems</h2>
<p>The approaches have complementary strengths. Parent coupling requires sufficiently many branches; sharing cancellation between factors and using mixed-phase sums can reach dimensions outside that prescription. The revised constructions leave the thirteen-party dimensions \(d=2,3,4,6,10,12,14,18,22,30,42\) uncovered (this list is not a classification of nonexistence). In particular a six-uniform six-level seed of rank at most seven would give AME(13,42). The six-level cases at eight and ten parties are not addressed by these new constructions.</p>

<h2>Preprint and reproducibility</h2>
<div class="notice"><strong>Version 2 submitted; supplementary data available.</strong> Palash Pandya, <em>Absolutely maximally entangled states in composite dimensions beyond product constructions</em>, <a href="https://arxiv.org/abs/2612.00509">arXiv:2612.00509</a> (2026). The <a href="https://github.com/palashpandya/ame-constructions-composite">public companion code and data</a> provide seed and state records, exact finite-field checks, the mixed-phase search, and full-space rank calculations. The <a href="https://github.com/palashpandya/ame-constructions-composite/tree/main/supplement">version 2 supplement</a> includes the AME(11,12) formula, two independent tests, higher-party constructions and coverage checks.</div>
<p><a href="https://arxiv.org/pdf/2612.00509">Read the arXiv PDF (current public version) ↗</a> · <a href="https://arxiv.org/html/2612.00509v1">Read v1 in HTML ↗</a> · <a href="https://github.com/palashpandya/ame-constructions-composite">Companion repository ↗</a></p>
<p><a class="link-arrow" href="{{ '/research/ame/' | relative_url }}">← Back to AME research</a></p>
</article>
