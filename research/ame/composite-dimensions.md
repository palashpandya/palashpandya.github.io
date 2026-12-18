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
<p class="lede">Two complementary constructions for multipartite entanglement in composite local dimensions, with new existence results and exact tests of continuous freedom and local isolation.</p>
</section>

<article class="prose">

<p>This page summarizes my preprint <a href="https://arxiv.org/abs/2612.00509"><em>Absolutely maximally entangled states in composite dimensions beyond product constructions</em></a> (arXiv:2612.00509, v1 submitted 30 November 2026). Factoring each local system does not generally produce an AME state by tensor products, because the required states of the factors may not exist. The paper instead uses interference cancellation between branches and compares a modular coupling construction with cancellation in mixed-phase states.</p>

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
<p>New low-rank seeds with local dimensions three, four and six yield the following sufficient ranges. The rank-three six-level seed at eleven parties merges binary and ternary branches whose cross terms vanish on complementary sets of cuts; coupling this seed to a five-level parent constructs AME(11,30).</p>
<div class="research-table-wrap" role="region" aria-label="AME existence results in composite dimensions" tabindex="0">
<table class="research-table">
<thead><tr><th scope="col">Parties</th><th scope="col">Local dimension</th><th scope="col">Construction</th></tr></thead>
<tbody>
<tr><th scope="row">11</th><td>\(3q,\ q\ge 5\)</td><td>Ternary seed of rank 3</td></tr>
<tr><th scope="row">11</th><td>\(6q,\ q\ge 5\)</td><td>Merged six-level seed of rank 3, including AME(11,30)</td></tr>
<tr><th scope="row">11</th><td>Every integer \(d\gt 10,\ d\ne 12\)</td><td>Combined constructions and products</td></tr>
<tr><th scope="row">13</th><td>\(3q,\ q\ge 9\)</td><td>Ternary seed of rank 9, including AME(13,39) and AME(13,87)</td></tr>
<tr><th scope="row">13</th><td>\(4q,\ q\ge 5\)</td><td>Four-level seed of rank 4</td></tr>
<tr><th scope="row">13</th><td>Every integer \(d\ge 421\)</td><td>Combined constructions and products</td></tr>
<tr><th scope="row">15</th><td>\(3q,\ q\ge 27\)</td><td>Ternary seed of rank 27, including AME(15,87)</td></tr>
<tr><th scope="row">13</th><td>26</td><td>Mixed-phase Hermite coupling</td></tr>
</tbody>
</table>
</div>
<p>Here \(q\) is a prime power in the rows expressed in terms of \(q\). These ranges are sufficient, not nonexistence bounds. AME(11,12) was left open by the preprint. <strong>Update, 18 December 2026:</strong> the <a href="{{ '/research/ame/ame-13-new-cells/' | relative_url }}">subsequent research announcement</a> establishes AME(11,12), completing existence for every integer local dimension d &gt; 10 at eleven parties when combined with the preprint's results.</p>

<h2>Mixed-phase cancellation and AME(13,26)</h2>
<p>When each party consists of a qubit and an odd-prime-power system, extend Kitamura's mixed-phase form by using a binary graph sign and a finite-field additive character:</p>
<div class="family-equations">
\[
\psi(x,y)=(2q)^{-N/2}(-1)^{f_G(x)}
\chi\!\left(f_H(x)+x^{\mathsf T}By+f_C(y)\right).
\]
</div>
<p>For a symmetric zero-diagonal matrix \(M\), \(f_M(z)=\sum_{i\lt j}M_{ij}z_i z_j\). Here \(\chi\) is the standard additive character of \(\mathbb F_q\); \(G\) determines the binary signs, and \(H,B,C\) determine the finite-field phases. On each balanced cut the finite-field summation first imposes a linear equation, and a binary sign cancellation removes the surviving off-diagonal entries.</p>
<p>At thirteen parties the Paley graph, bipartite Cauchy matrix and a closed Hermite interpolation formula give an explicit AME(13,26) state. Section IV.4 and Appendices F–G reduce its proof to 32 symmetry-orbit representatives and report an independent exact check on all 1,716 balanced cuts. The original November 25 research note gives the construction and detailed verification:</p>
<p><a class="link-arrow" href="{{ '/research/ame/ame-13-26/' | relative_url }}">Read the AME(13,26) research note →</a></p>

<h2 id="six-level-states">Continuous families and locally isolated six-level states</h2>
<p>The mixed-phase search produces 213 AME(9,6) records from 220 runs and 500 AME(7,6) records from 500 runs. An exact realignment invariant yields 212 equivalence classes among the nine-party records, separate from Kitamura's reference state; among the first 100 seven-party records it certifies at least 99 classes. Equivalence here permits local unitaries and permutations of the parties.</p>
<p>Exact deformation tests identify two distinct continuous nine-party families, each containing uncountably many inequivalent states. The paper proves that two of the three original phase curves belong to one family, related by a local unitary, while the third is distinct. The contrast is particularly sharp: Kitamura's state and 210 other AME(9,6) states are locally isolated in the full AME state space modulo local unitaries. Exact rank bounds give a real linearized kernel of dimension 316, accounted for entirely by the local-unitary orbit.</p>
<p><a class="link-arrow" href="{{ '/research/ame/mixed-phase-ame6/' | relative_url }}">Read the earlier mixed-phase research note →</a></p>

<h2>Scope and open problems</h2>
<p>The two approaches have complementary strengths. Modular coupling proves families but requires sufficiently many parent branches. Mixed-phase cancellation can access smaller dimensions at the price of joint design and finite exact verification. The preprint did not settle AME(11,12) (see the subsequent announcement above), the remaining AME(13,2q) cases with \(q=5,7,9,11\), or the six-level cases at eight and ten parties.</p>

<h2>Preprint and reproducibility</h2>
<div class="notice"><strong>Preprint available.</strong> Palash Pandya, <em>Absolutely maximally entangled states in composite dimensions beyond product constructions</em>, <a href="https://arxiv.org/abs/2612.00509">arXiv:2612.00509</a> (2026). The <a href="https://github.com/palashpandya/ame-constructions-composite">public companion code and data</a> provide seed and state records, exact finite-field checks, the mixed-phase search, and full-space rank calculations.</div>
<p><a href="https://arxiv.org/pdf/2612.00509">Read the PDF ↗</a> · <a href="https://arxiv.org/html/2612.00509v1">Read v1 in HTML ↗</a> · <a href="https://github.com/palashpandya/ame-constructions-composite">Companion repository ↗</a></p>
<p><a class="link-arrow" href="{{ '/research/ame/' | relative_url }}">← Back to AME research</a></p>
</article>
