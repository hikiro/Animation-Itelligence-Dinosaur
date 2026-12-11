---
id: HAT-GAIT-001
revision: 1
domains: [AI-01, AI-02, AI-06]
status: experimental_sagittal_fixture
validation: L3_geometry_checks_L4_sampled_pose_inspection
production_approved: false
---
# Consolidated R004 lesson
Triggers: walk normally, human gait, elbows bend wrong, walking looks robotic, feet slide. Context: ordinary unencumbered adult walking on level ground in profile; adapt to speed, body plan, terrain, style, age, injury and load.
Sources carried from R004: https://now.aapmr.org/biomechanics-normal-gait/ (clinical overview), https://link.springer.com/article/10.1007/s00508-016-1096-4 (review), https://pmc.ncbi.nlm.nih.gov/articles/PMC10277704/ (indexed only, direct access blocked in prior run).
Use body-local joint axes, correct flexion direction, coordinated arm/leg movement, stable stance contact and segment lengths. Prefer measured motion and existing rigs. Joint connectivity is not anatomy. QA inspect joint vectors and consecutive poses; world-space stance anchor, support, clearance, flexion and weight transfer. R004 prior report: 120 frames at 30 fps; zero reverse bends, stance anchor drift 0 px, no unsupported frames, arm vs corresponding ankle displacement correlation -0.942; sample poses 0 and 23 inspected. Not independently rerun in batch 005. No motion capture, full-body lateral/transverse mechanics or production approval. Preserve earlier fixture as narrow connectivity evidence. Local source ZIP Human_Gait_Repair_004.zip is not uploaded to this branch.