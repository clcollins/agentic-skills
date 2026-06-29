# agentic-skills

Agentic Skills — a collection of Claude Code skills and plugins for
personal and team workflows.

## Structure

Each skill lives in its own directory following the Claude Code plugin
format:

```text
skill-name/
├── .claude-plugin/
│   └── plugin.json        # Plugin metadata
├── skills/
│   └── skill-name/
│       ├── SKILL.md        # Skill definition
│       ├── references/     # Supporting documentation
│       ├── scripts/        # Helper scripts
│       └── templates/      # Output templates
└── README.md               # Skill overview
```

## Project Conventions

This repository follows the conventions defined in
[CONVENTIONS.md](CONVENTIONS.md), covering linting, documentation, and
version control standards.

## Plan Documents

Every meaningful change includes a plan document in
[docs/plans/](docs/plans/). Plans record what was built, why, and what was
learned. See [docs/plans/TEMPLATE.md](docs/plans/TEMPLATE.md) for the
template.

## AI-Orchestrated SDLC Framework

This repository's conventions are informed by the
[AI-Orchestrated Software Development Lifecycle](https://gist.github.com/clcollins/79444e363dad4dfa8053f3b2eecc0e9d)
framework. The full framework covers multi-agent orchestration across design,
review, integration, and production validation. This repo adopts the
standalone principles: plan documents, Lessons Learned, create-only posture,
and context isolation.
