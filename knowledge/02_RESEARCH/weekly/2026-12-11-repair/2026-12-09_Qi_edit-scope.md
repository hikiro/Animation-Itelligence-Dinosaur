---
id: AI-RES-2612.15464
title: Beyond Motion Copying — Instruction-Guided Character Animation via Instruction Contrast
authors: [Luchao Qi et al.]
publication_date: 2026-12-09
date_added: 2026-12-11
source_type: arXiv preprint
url: https://arxiv.org/abs/2612.15464
tags: [AI-01, AI-06, revision, preservation]
evidence_grade: D
verification_status: indexed excerpts corroborated; direct access failed; exact date carried forward
---
Indexed abstract describes reference copying versus instruction-specific edits. Indexed Fig.3 p.4 describes instruction contrast; supplement Fig.S8 p.17 describes a failure when hands move but body support still assumes original hand position. These are author claims/excerpts, not audited outcomes.
HAT-EDIT-001 (L2): “fix his elbow”, “keep everything else”, “only change the hand” → identify baseline, actor, edit region, lock unrelated channels, permit only documented dependency changes, maintain contact and anatomy. Exception: necessary support/rig dependency may change; disclose. Ask side only if unresolved. Use existing masks and constraints, not global regeneration. QA compare baseline and revised frames, actual edit visible, protected channels unchanged except documented dependencies; failure: copy original unchanged, broken joint, lost support, global regeneration. Untested visual test.