# Changelog

## 2026-09-30 — Initial governed curriculum repository

- Added official syllabus snapshots for the three supplied modules.
- Added first-principles foundation bridges, clearly separated from official syllabus items.
- Added AI tutor anti-drift rules.
- Added mastery gates and progress states.
- Added timetable control that refuses to infer missing day/time mappings.
- Recorded the 2026-09-30 drift event and corrective action.

## 2026-09-30 — Locked Monday-Friday study allocation

Authorized by student instruction: modules involving programming receive two study days per week; otherwise one day is sufficient; scheduling is Monday-Friday.

- Classified CSCM445 Machine Learning as programming-heavy because the supplied syllabus requires Python implementation/evaluation.
- Classified FEM & Structural Dynamics as programming-heavy because the supplied syllabus states MATLAB is used throughout.
- Classified EG-M384 Engineering Simulation as simulation-tool-led because the supplied syllabus does not state a programming requirement.
- Locked Monday/Thursday to Machine Learning, Tuesday/Friday to FEM & Structural Dynamics, and Wednesday to Engineering Simulation.
- Resolved the current Wednesday session to Engineering Simulation topic 1.
- Kept the separate university lecture/lab timetable explicitly unknown.


## 2026-10-05 — Automatic traceable teaching trigger

Authorized by student instruction: when the student asks “what are we learning today?” or an equivalent study-start request, the tutor must automatically use the standardized teaching method without requiring the student to restate it.

- Made the traceable first-principles sequence the default teaching execution method.
- Moved the smallest meaningful numerical example before symbolic compression/derivation.
- Added the no-hidden-step rule for the first complete worked example.
- Added an automatic repair loop for questions that expose untraceable symbols, numbers, assumptions or operations.
- Added an explicit automatic study-start trigger to AGENTS.md.
- Required source/syllabus resolution and mastery-gate enforcement on automatic session start.


## 2026-10-05 — Mandatory session ledger and mode control

Authorized by student instruction: all study sessions must be recorded so the system can determine when to study theory versus programming.

- Made recording mandatory for every study session, including theory, programming, simulation, review and catch-up sessions.
- Added `state/session_history.csv` as the structured session-mode ledger.
- Added a required `Session mode` and `Next session mode` to session records.
- Made recorded evidence, rather than weekday alone, authoritative for choosing theory versus programming emphasis.
- Recorded the 2026-10-05 CSCM445 K-means session as theory and set the next CSCM445 mode to programming/verification.
- Updated `state/current.yaml` to point to the recorded session and next mode.


## 2026-10-06 — Added TEACHING_STANDARD.md

Correction after repository verification: the teaching standard had been described and partially embedded in other governance files, but the dedicated `TEACHING_STANDARD.md` file itself had not been committed.

- Added `TEACHING_STANDARD.md` to the repository root.
- Made it the explicit authority for how substantial technical teaching is executed.
- Updated `AGENTS.md` so tutors must read and apply it automatically at study-session start.
- Updated `GOVERNANCE.md` with teaching-standard authority.
- Updated `README.md` to include the teaching standard and session-history controller in the repository map/source hierarchy.

## 2026-12-08 — Retrospective CSCM445 coursework checkpoint

Student requested a dedicated folder and commit of work to date. Recorded coursework-specific learning notes, original teaching code examples, research bibliography, experimental design, and retrospective dated session records. No change to official syllabus, weekly allocation, or mastery criteria. Official topic statuses remain unchanged because no independent gate evidence was established; known earlier state discrepancies are not silently promoted. Public repo: supplied notebooks, datasets and coursework materials not redistributed.

## 2026-12-08 — Coursework contemporary literature policy

Authorized by learner instruction to focus research on peer-reviewed articles from 2020 onwards and commit the bibliography. Updated the coursework reading list and selection criteria, retained pre-2020 foundations/historical context separately, mapped the two supplied textbooks, and recorded that independent journal reading and appraisal are outside the 20-hour core coursework limit. Candidate metadata and full-text claims still require appraisal. No syllabus, timetable, mastery status or implementation changes.

## 2026-12-09 — Evidence-based SVM selection for coursework

Authorized by learner request to commit the evidence for choosing SVM and avoid unnecessary expansion into alternative classifier derivations. Added a traceable methodological decision with three checked contemporary publication passages, mathematical suitability, alternatives, limitations and falsification criteria. Linked it from the coursework index, experiment design and bibliography. No empirical superiority, training results or official mastery advancement claimed. No change to syllabus or timetable.

## 2026-12-10 — Fixed-HOG optimisation decision

Learner instructed that HOG extraction cannot change and requested a commit of the recommended framework. Recorded priority PCA, whitened PCA and LDA experiments, controlled CV and test-exposure limitations, recognition-only evaluation, reading candidates, and CNN-first resume point. No model modification, new experimental results, syllabus, timetable or mastery change.

## 2026-12-10 — Fixed-CAE optimisation and time-budget decision

Learner limited new optimisation candidates to three per representation and requested the recommended selection be committed. Recorded CAE PCA, spatial pyramid pooling and BoCF with the existing frozen encoder, retained HOG PCA/whitening/LDA, deferred other experiments, documented conditional CV limitations and updated the coursework resume point. No new experiment, syllabus, timetable or mastery change.

## 2026-12-10 — CNN optimisation framework and final scope

Learner requested a commit of the three selected CNN candidates: GAP, dropout and training-only right-angle rotation augmentation. Documented analytical parameter counts, literature candidates, validation-based selection and training-budget controls (including augmentation's effect on optimizer steps). Nine new candidates total across HOG, CAE and CNN, excluding controls. Baseline CNN evaluation remains the resume point. No new experiments, syllabus, timetable or mastery changes.
