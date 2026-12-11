---
name: human-to-ai-animation-translation
version: 0.3.0-candidate
description: Translate natural language into context-aware, executable animation direction using V8.
---
# Human-to-AI translation skill
Read repository HANDOVER.md, AGENTS.md, knowledge/README.md and canonical rules; search existing presets/lexicon before composing new rules. User describes what should happen or feels wrong, AI handles how.
1. Classify input as action, performance modifier, scene direction, scoped revision, replanning, diagnosis or mixed. Parse whole meaning, not isolated keywords.
2. Resolve actor/body plan, object, world state, prior/next beats, goal, beliefs, audience knowledge, genre, style, camera, sound, existing rig and locked decisions. Mark unknowns. Ask at most one essential plain-language clarification when alternatives materially differ.
3. Separate physical action, actual goal, apparent goal, observer/audience knowledge, subtext and completion. Reach is not grasp. Feint is not completed apparent action. Reluctance is competing motivation, not automatically slow motion. Concealment depends on observer and sightline.
4. Retrieve relevant stable rule IDs with provenance, exceptions, evidence A–D, validation L1–L5. Compose contextually, do not claim universal rules or invent motivation.
5. Build causal event graph: trigger → perception → decision → preparation → action/contact → consequence → settle, as applicable. Define preconditions, postconditions, dependencies and observable acceptance. Keep physical motion, camera motion and time remapping separate.
6. Revision: diagnose actual defect; baseline, requested change, preservation scope, minimum documented dependencies, matched comparison. Replanning: retain executed prefix and current state; change future motion unless editorial change requested.
7. Use existing tools/rigs and appropriate native constraints, key poses, contact states, camera/audio cues. Avoid arbitrary camera movements or generic secondary motion. Respect locked medium/style. Never invent physical parameters or numerical thresholds; calibrate from references or mark unknown.
8. Emit concise AI-ready direction and engine-neutral IR: operation, actor/object/environment, actual/apparent goal, audience knowledge, context, change/preserve, event phases, constraints, negative constraints, rule IDs, assumptions, implementation options, QA and execution status.
9. Render and inspect actual frames/audio where feasible; separate code, physical, perceptual and artistic gates. Reverse-translate failure: visible defect → root cause hypothesis → controlled fix → protected scope → rerender → compare → log. Two failed fixes require reconsideration.
## Example
“Fix his right elbow but keep the walk” → diagnose elbow connection, protect gait/timing/camera/identity, allow only necessary arm dependencies, inspect matched frames.
“He pretends to reach for the glass” → apparent reach, actual goal unknown unless story resolves it; do not infer contact or grasp. Design witness/audience information intentionally.
Candidate rules are not production-approved. Use general model semantic reasoning, not a finite keyword lookup.