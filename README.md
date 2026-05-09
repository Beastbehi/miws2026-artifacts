# Anonymous Artifact Package for MIWS 2026 Submissions

This repository is an anonymized artifact landing page for three related
Mechanistic Interpretability Workshop submissions.

It is organized as follows:

- `paper_A_eight_metrics/`: artifact notes for the depth-localization paper.
- `paper_B_probe_distortion/`: artifact notes for the probe-distortion paper.
- `paper_C_gradient_phase_transition/`: artifact notes for the gradient phase-transition paper.
- `shared/`: shared environment, naming conventions, and release notes.

During review, the artifact is intended to provide:

- analysis code and figure-generation scripts;
- run manifests and dependency notes;
- log/data access instructions;
- reduced JSON/CSV summaries needed to audit the numerical claims in the papers;
- pointers for large hidden-state arrays or `.npz` files that may need external
  anonymous storage because of file-size limits.

Large activation arrays are not required to understand the paper narratives, but
are documented by manifest so they can be attached or linked through the same
anonymous artifact page as hosting constraints permit.

## Review-Safe Scope

This package is prepared for double-blind review. It should not contain author
names, personal usernames, institutional paths, private machine names, API keys,
or non-anonymized external links.

## Current Status

Skeleton created: 2026-05-09.

Files to add before finalizing the public artifact link:

1. Copy or upload the small code files listed in each paper subfolder.
2. Copy or upload the reduced JSON/CSV summaries listed in each paper subfolder.
3. Add checksums or size notes for large `.npz` hidden-state arrays.
4. Add the final anonymous artifact URL to the three manuscript reproducibility
   sections.
