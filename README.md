# Portfolio Contribution Forensics Skill

[한국어 README](README.ko.md)

Turn one or more Git repositories into portfolio-ready contribution documents.

This skill is for **evidence-backed portfolio reconstruction**. It helps an agent separate:

- what the project does
- what the team built
- what one contributor actually owned
- what is only historically true
- what is still true in the latest code

## Why This Exists

Many portfolio writeups stop at feature lists:

- "worked on backend"
- "implemented AI"
- "improved dashboard"

That format hides the part recruiters and interviewers actually care about:

- what problem was being solved
- what role the developer really played
- why specific technologies were chosen
- what engineering judgment was involved
- whether the claims are still defensible today

This skill provides a repeatable workflow for turning repo evidence into portfolio-ready artifacts.

## What It Produces

By default, the workflow can generate:

1. `PORTFOLIO_MATERIALS_<PROJECT>.md`
2. `MY_CONTRIBUTIONS_ONLY_<PROJECT>.md`
3. `PORTFOLIO_PROJECT_<PROJECT>_FINAL.md`

The agent can narrow scope when the user only wants one deliverable.

## What Makes This Version More Reusable

This package is structured so the agent loads only the guidance it needs:

- `SKILL.md`
  - trigger conditions and core rules
- `references/investigation-workflow.md`
  - end-to-end repo analysis workflow
- `references/claim-safety-rules.md`
  - how to soften or avoid risky portfolio claims
- `references/project-page-template.md`
  - final polished project-page structure
- `references/subagent-splits.md`
  - parallel investigation patterns
- `examples/sample-artifacts.md`
  - expected output shapes
- `examples/sample-prompts.md`
  - reliable trigger prompts for common portfolio workflows

This keeps the main skill concise while making the package more practical in real use.

## Best Use Cases

Use this skill when you need to:

- turn git history into portfolio materials
- separate team-level scope from one person's actual contributions
- reconcile a legacy repo and a current repo
- validate an existing portfolio draft against the latest code
- generate project writeups in a problem -> role -> judgment -> implementation -> result -> reflection flow

## Quick Start

Install the folder into your personal skills directory:

```text
~/.agents/skills/portfolio-contribution-forensics
```

Expected structure:

```text
portfolio-contribution-forensics/
├── SKILL.md
├── README.md
├── README.ko.md
├── LICENSE
├── agents/
│   └── openai.yaml
├── examples/
│   ├── sample-artifacts.md
│   └── sample-prompts.md
└── references/
    ├── claim-safety-rules.md
    ├── investigation-workflow.md
    ├── project-page-template.md
    └── subagent-splits.md
```

## Suggested Prompts

- "Analyze this repo for portfolio use and separate team context from my actual contributions."
- "Use git history, docs, and latest code to write portfolio materials for this project."
- "There is a current repo and a previous repo. Reconstruct my contribution story for portfolio writing."
- "Validate this portfolio draft against the latest code and fix outdated claims."

## Operational Guarantees

This skill is designed to:

- avoid inventing metrics
- avoid presenting team work as individual work
- avoid treating stale docs as current truth
- avoid presenting historical experiments as current implementation
- make uncertainty explicit
- keep a claim ledger internally while validating

## Limitations

- Author identity matching can still involve interpretation when aliases are fragmented.
- Historical commit evidence can suggest ownership without proving sole ownership.
- Repo docs are often stale; code and config should win for present-state claims.
- Performance or product metrics should only be included when verified.

## License

MIT
