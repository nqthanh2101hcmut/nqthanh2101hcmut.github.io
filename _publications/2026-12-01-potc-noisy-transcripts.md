---
title: "P-OTC: Pricing the Wildcard Arcs of Omni-Temporal Classification with Unbalanced Optimal Transport"
collection: publications
category: inpreparation
selected: true
permalink: /publication/potc-noisy-transcripts
redirect_from:
  - /publication/2026-11-01-alignbc-robust-ctc
  - /publication/2026-09-15-alignbc-robust-ctc
excerpt: 'A training-only extension of Omni-Temporal Classification (OTC) that prices the wildcard arcs of the training lattice per line and per position with an unbalanced optimal transport plan, making CTC-family training robust to noisy transcripts.'
date: 2026-12-01
venue: 'In preparation'
citation: 'Thanh Nguyen, et al. &quot;P-OTC: Pricing the Wildcard Arcs of Omni-Temporal Classification with Unbalanced Optimal Transport.&quot; <i>In preparation</i>.'
---

<!-- TODO: update venue/date and add paperurl (e.g. arXiv) once the manuscript is submitted or posted. -->

**Summary.** Connectionist Temporal Classification (CTC) assumes the target
transcript is correct. Omni-Temporal Classification (OTC) relaxes this by adding
wildcard arcs to the training lattice, so the model can skip over tokens that
the transcript gets wrong. P-OTC changes how those wildcard arcs are *priced*:
instead of one penalty recipe for every arc, it sets the price per line and per
position from an **unbalanced optimal transport** plan.

**What the paper does**

* Introduces **P-OTC**, a training-only extension of OTC that prices the
  lattice's wildcard arcs per line and per position with an unbalanced optimal
  transport plan. The decoder and inference are unchanged.
* Proves when wildcards become a reward rather than a penalty, and shows that
  OTC's penalty recipe exceeds this bound on character vocabularies.
* On **UIT-HWDB** under synthetic transcript noise, cuts WER from 34.9% to
  27.9% at 10% noise and from 39.7% to 29.6% at 20% noise, beating all five
  published CTC-family baselines (five seeds; Holm-corrected significance
  tests).
