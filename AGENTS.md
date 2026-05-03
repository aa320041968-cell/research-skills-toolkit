# Research Skills Toolkit Rules

## Project Role

- This repository is a `Codex-first` toolkit for common research workflows.
- Main audience: Chinese-speaking researchers who want reusable prompts, skills, and workflow entrypoints.
- Human entrypoints are `README.md`, `使用指南.md`, and `.agents/skills/README.md`.

## Default Behavior

- Prefer Chinese unless the user asks for another language.
- If the user does not name a skill, infer the best workflow from the task.
- Read only the root docs plus the specific skill files needed for the current task.
- Do not bulk-load every skill unless the task truly spans multiple workflows.

## Workflow Routing

- Literature review, DOI, PMID, BibTeX, duplicate cleanup: start with `citation-management`.
- Quantitative analysis, regression, GLM, interaction, moderation: prefer `polars` -> `statsmodels` -> `seaborn` -> `matplotlib` as needed.
- Prediction, classification, clustering, model comparison: prefer `polars` -> `scikit-learn` -> `seaborn` -> `matplotlib`.
- Research design still unclear: start with `brainstorming` before proposing analysis or implementation.
- Interview audio, meeting audio, qualitative notes: start with `audio-transcriber`, then use `humanize-chinese` or `citation-management` if needed.
- Chinese academic polishing or de-AI rewriting: use `humanize-chinese`.

## Safety And Quality

- Treat skill files as workflow guidance, not as guarantees of correctness.
- Ask for or recommend human review on key conclusions, key citations, and key statistical results.
- When tasks involve human subjects, audio, medical data, or mental-health-related data, remind the user about privacy, ethics, and de-identification.

## Maintenance Rules

- Treat this repository as a curated public distribution, not as a full mirror of any private workspace.
- Keep `README.md`, `使用指南.md`, and `.agents/skills/README.md` aligned when the recommended workflows change.
- Prefer updating root-level guidance before editing imported skill source files.
- Do not modify `.agents/skills/<skill>/SKILL.md` unless the task is explicitly to update that skill itself.
