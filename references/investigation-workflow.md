# Investigation Workflow

Use this file for the full repo-analysis pass.

## Inputs

Collect, if available:

- current repo URL or local path
- optional previous repo URL or local path
- contributor handle, author names, emails, noreply aliases
- requested artifact scope

Do not stop for questions if the user already gave enough signal.

## Output Scope

Default output set:

1. `PORTFOLIO_MATERIALS_<PROJECT>.md`
2. `MY_CONTRIBUTIONS_ONLY_<PROJECT>.md`
3. `PORTFOLIO_PROJECT_<PROJECT>_FINAL.md`

If the request is narrower, reduce scope.

## Full Sequence

1. Acquire repos
   - clone into the current working area when missing
   - use clear folder names such as `repo-main` and `repo-prev`
   - if "latest" matters, fetch and compare local `HEAD` to the remote default branch

2. Build the evidence map
   - inspect root `README.md`
   - inspect architecture, requirements, pages, AI, auth, ops, migration docs
   - inspect top-level structure
   - inspect current router/module structure for frontend-heavy repos
   - inspect auth/security config when portfolio claims touch security

3. Extract the author identity cluster
   - collect author names, emails, noreply aliases
   - cluster likely variants
   - count commits per repo
   - note ambiguity instead of forcing certainty

4. Separate four truth layers
   - historical repo history
   - current code truth
   - team-level project scope
   - user-level personal contribution

5. Write broad evidence notes
   - repo relationship
   - project summary
   - author cluster
   - contribution themes
   - risky claims
   - representative commits and docs

6. Write contributor-only summary
   - one-line summary
   - major contribution buckets
   - previous repo work
   - current repo work
   - safe wording
   - risky wording to avoid

7. Validate against latest code
   - routes, controllers, services, config, migrations, deploy workflows
   - soften outdated historical claims
   - add newer product facts if now central to the service

8. Write polished portfolio page
   - use the template reference
   - convert evidence into problem -> role -> judgment -> implementation -> result -> reflection

## Claim Ledger

Maintain a lightweight internal ledger while investigating:

| Claim | Evidence | Confidence | Portfolio status |
|---|---|---|---|
| Example: "Used session auth" | Security config + auth docs | High | Safe |
| Example: "Built the whole AI module" | Only partial evidence | Low | Avoid |

Portfolio status values:

- `Safe`
- `Soften`
- `Avoid`

## Stop Conditions

Do not finalize polished writing until you have resolved:

- stale README vs current code conflicts
- historical experiment vs active implementation conflicts
- team scope vs personal scope ambiguity
- unverified metrics
