# Claim Safety Rules

Use this reference before finalizing portfolio wording.

## Goal

Turn raw repo evidence into claims that are defensible in a portfolio or interview.

## Truth Priority

Prefer evidence in this order when the question is "what is true now?":

1. recent code and config
2. active routes, controllers, services, migrations, deploy workflows
3. recent operational docs
4. README and planning docs
5. old commit messages by themselves

For historical claims, git history matters more, but still check whether the current code changed the story.

## Safe Claim Patterns

Prefer wording like:

- "핵심적으로 참여했다"
- "주요 책임 영역으로 맡았다"
- "주도적으로 개선했다"
- "설계와 구현을 맡았다"
- "기능 고도화에 기여했다"

Use stronger ownership only when repeated commit clusters, file ownership, and code evidence all align.

## Risky Claim Patterns

Avoid or soften wording like:

- "전체를 혼자 만들었다"
- "현재도 X 구조로 운영된다"
- "전면 도입했다"
- "모든 아키텍처를 설계했다"

These are especially risky when:

- the repo has many contributors
- the current code contradicts old docs
- the feature began in one repo but changed after migration

## Claim Decisions

### Safe

Use directly when:

- current code supports it
- authorship evidence is repeated and consistent
- there is no major contradictory evidence

### Soften

Use weaker wording when:

- history suggests involvement but not sole ownership
- current code evolved beyond the original implementation
- documentation is mixed or partially stale

### Avoid

Do not include when:

- evidence is weak
- the claim depends on unverified metrics
- historical and current sources conflict badly
- ownership cannot be assigned with confidence

## Common Conflict Types

### README vs code

Resolve in favor of code for present-state claims.

### old repo vs migrated repo

Separate:

- what the contributor built in the old repo
- what remained active after migration

### commit appearance vs real ownership

One initial commit is not enough to claim long-term ownership.
Look for repeated changes, adjacent docs, follow-up fixes, and maintenance.

## Metric Rule

If a number is not verified, write `확인 필요` or omit it.

Never infer business or performance metrics from impression alone.
