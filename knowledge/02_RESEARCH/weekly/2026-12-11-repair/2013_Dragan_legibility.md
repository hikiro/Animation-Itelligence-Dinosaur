---
id: HAT-FOUND-2013-001
title: Legibility and Predictability of Robot Motion
authors: [Anca Dragan, Kenton Lee, Siddhartha Srinivasa]
publication_date: 2013-03
date_added: 2026-12-11
source_type: peer-reviewed conference paper
venue: ACM/IEEE HRI 2013 pp. 301–308
url: https://publications.ri.cmu.edu/legibility-and-predictability-of-robot-motion
tags: [AI-01, AI-03, AI-06, goal-inference, legibility]
evidence_grade: D
verification_status: institutional abstract inspected, methods not audited
classification: foundational_not_weekly_new
---
## Source finding
The institutional abstract separates predicting motion given a goal from inferring a goal from observed motion. Authors report experimental support and show these can conflict. Robot collaboration is not animated human acting. No effect size or independent replication claimed.
## Engineering inference L2
HAT-INT-001: represent action, actual/apparent goal, actor belief and audience knowledge separately. Reveal sufficient goal evidence when clarity is needed, delay it intentionally when suspense/deception is intended. Not all movement should be maximally obvious.
## Implementation and QA
Use existing rig and blocking. Compare neutral, reluctant, feigned and concealed reaches under matched character/layout/shot length. Randomized independent viewer responses: perceived action, actual intent, witness knowledge, confidence and time of inference. Calibrate acceptance threshold before evaluation. Failure: physical action recognized, intended meaning misread or concealed action visible to wrong observer. Untested.