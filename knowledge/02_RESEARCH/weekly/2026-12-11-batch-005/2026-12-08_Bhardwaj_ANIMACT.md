---
id: HAT-SRC-2612.13992
title: "ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation"
authors: [Shweta Bhardwaj, Ankit Khedia, Rachana Yalla, Navaneeth Bodla, Tianyi Zhou, Tom Goldstein]
publication_date: 2026-12-08
date_added: 2026-12-11
source_type: arXiv preprint
url: https://arxiv.org/abs/2612.13992
doi: 10.48550/arXiv.2612.13992
tags: [AI-01, AI-02, AI-06, interactions, identity, story-completion]
evidence_grade: B_provisional
verification_status: primary HTML abstract, sections 2.1–2.3 and 3.2 and judge analysis inspected; not replicated
---
## Source observation
The benchmark assesses 317 stories across six video models (1,902 clips). Section 3.2 reports 339 of 840 inter-character interaction edges absent; abstract reports 6.4% satisfying all applicable axes. Section 2 describes independently checked story specifications and ordered interaction graphs; human evaluation uses annotation plus review. Authors find automated judges more reliable in aggregate than at individual decisions.
## Translation implications (L2)
HAT-BIND-001 and HAT-QA-006: represent actors, targets, objects, before/after ownership, interaction order and protected identity. Assess required events separately from visual appeal. Never average away a missing essential action. Example: “she gives him the cup” requires actual transfer, not merely two people and a cup.
## Limitations
Benchmark concerns selected reference-conditioned generative systems and style, not deterministic code animation or universal failure rates. Proposed native-rig adaptation untested. QA role swaps, missing contact, double ownership, disappearing actors and omitted actions; mark each pass/fail/unknown from evidence. Visual tests UNTESTED.