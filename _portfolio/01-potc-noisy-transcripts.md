---
title: "P-OTC: Learning from Noisy Transcripts with Priced Wildcard Arcs"
excerpt: "A training-only extension of Omni-Temporal Classification that prices wildcard arcs per line and per position with an unbalanced optimal transport plan, making CTC-family training robust to noisy transcripts."
collection: portfolio
period: "Mar 2026 – present"
status: "Manuscript in preparation"
redirect_from:
  - /portfolio/01-alignbc-robust-ctc/
---

**Role:** First author · **Mar 2026 – present** · Manuscript in preparation

### The question

CTC training trusts the transcript. Omni-Temporal Classification (OTC) loosens
this by adding wildcard arcs to the training lattice, but every wildcard is
priced by the same fixed recipe. When is that price too low, so that the model
is rewarded for skipping tokens? And can the price be set where it is needed,
line by line and position by position?

### What I did

* Developed **P-OTC**, a training-only extension of OTC that prices the
  lattice's wildcard arcs per line and per position with an **unbalanced
  optimal transport** plan.
* Proved when wildcards become a reward, a bound that OTC's recipe exceeds on
  character vocabularies.
* Evaluated on **UIT-HWDB** under synthetic transcript noise: WER drops from
  34.9% to 27.9% at 10% noise and from 39.7% to 29.6% at 20% noise, beating
  all five published CTC-family baselines (five seeds; Holm-corrected tests).

### Output

*P-OTC: Pricing the Wildcard Arcs of Omni-Temporal Classification with
Unbalanced Optimal Transport*, manuscript in preparation.

**Tools:** Python, PyTorch, GPU-parallel training, OT solvers.
