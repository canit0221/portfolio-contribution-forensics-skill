---
name: portfolio-contribution-forensics
description: Use when a user wants portfolio-ready project materials grounded in git history, docs, and current code, especially when team scope must be separated from one contributor's actual work or older and current repositories must be reconciled.
---

# Portfolio Contribution Forensics

## Overview

Turn one or more repositories into portfolio-ready materials.

Core principle: **do not write from feature lists alone**. Reconstruct:

1. what the project is,
2. what the team built,
3. what the target contributor likely owned,
4. which claims are still true in the latest code,
5. how to rewrite that into safe portfolio language.

This skill is for **evidence-based portfolio reconstruction**, not generic project summarization.

## When to Use

Use this skill when the user asks for any of the following:

- "Summarize this project for portfolio writing"
- "Separate team context from my actual contributions"
- "Use git history, docs, and latest code to draft portfolio materials"
- "Validate this portfolio draft against the latest implementation"
- "Reconstruct my contribution story across old and current repositories"

Do not use this skill for:

- simple README summaries
- code review only
- implementation planning without portfolio intent

## Load These References Only When Needed

- `references/investigation-workflow.md`
  - load for the full repo-analysis workflow
- `references/claim-safety-rules.md`
  - load before validating or softening portfolio claims
- `references/project-page-template.md`
  - load when writing the polished final portfolio page
- `references/subagent-splits.md`
  - load when the user asks for parallel or subagent-heavy investigation
- `examples/sample-artifacts.md`
  - load only when a concrete output example would help

## Workflow

1. Collect inputs without over-questioning:
   - current repo
   - optional previous repo
   - target contributor identity
   - requested artifact scope
2. Load `references/investigation-workflow.md` and follow it.
3. If parallel work is requested, load `references/subagent-splits.md` and split only independent domains.
4. Keep four truth layers separate:
   - historical repo history
   - current code truth
   - team-level project scope
   - user-level personal contribution
5. Before writing polished output, load `references/claim-safety-rules.md` and resolve risky claims.
6. When writing the final project page, load `references/project-page-template.md`.

Default artifacts are:

- `PORTFOLIO_MATERIALS_<PROJECT>.md`
- `MY_CONTRIBUTIONS_ONLY_<PROJECT>.md`
- `PORTFOLIO_PROJECT_<PROJECT>_FINAL.md`

Adapt scope if the user only wants one deliverable.

## Required Internal Checks

Keep a lightweight claim ledger while working:

- claim
- evidence source
- confidence
- safe / soften / avoid

Before calling the work complete, verify current truth from recent code/config/routes/controllers when relevant:

- auth model
- AI execution path
- frontend route and UX reality
- study / mission / social feature presence
- migration / deploy / ops / rate limiting / token security

## Writing Rules

- Do not flatten team work and personal work together.
- Do not present historical experiments as current implementation.
- Do not trust README over code when they conflict.
- Do not invent metrics.
- Prefer "played a key role" over absolute ownership unless strongly evidenced.
- When uncertain, state the uncertainty explicitly.
- Prefer recent code/config/controllers/routes over stale planning docs for "current state" claims.
- Prefer commit clusters and repeated ownership patterns over one-off commits when assigning likely responsibility.

## Common Mistakes

- Using commit messages alone without checking current code
- Treating stale docs as current truth
- Writing team achievements as personal achievements
- Overusing stack names without the reason they were used
- Including every bugfix instead of selecting only the strongest troubleshooting stories
- Writing the final portfolio page before resolving obvious claim conflicts

## Completion Standard

You are done when:

- the repos are analyzed
- the target contributor identity cluster is established
- current-code validation is completed
- at least one portfolio-ready artifact is written
- risky claims and safe claims are clearly separated

If the user asks to repeat this workflow for another project later, reuse this skill as the default operating procedure.
