# Subagent Split Patterns

Load this reference only when parallel investigation is useful.

## Default 5-way Split

Use when there is a current repo, an older repo, and latest-code validation matters.

1. Current repo
   - project overview
   - architecture docs
   - product feature map

2. Previous repo
   - earlier milestones
   - older AI/backend/service history

3. Author cluster
   - emails
   - noreply aliases
   - commit counts
   - ambiguity notes

4. Latest-code validation: frontend/product
   - routes
   - UX structure
   - feature presence / renames

5. Latest-code validation: backend/AI/auth/ops
   - auth model
   - AI execution path
   - migrations
   - deploy / rate limiting / token security

## When To Collapse

Use fewer splits when:

- there is no previous repo
- the repo is small
- the user asked for only one output artifact
- the investigation is concentrated in one layer, such as current-code validation only

## What To Ask Each Subagent For

- key findings only
- exact file references
- risky claims
- missing current facts
- no edits unless explicitly requested
