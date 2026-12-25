# Skill of AI

A modular library of Claude Skills for building, researching, creating, editing, managing, and shipping real projects.

Designed for Claude and other assistants supporting the Agent Skills convention. Each skill lives in its own folder with a `SKILL.md` containing YAML frontmatter and task-specific operating instructions.

## Skills

| Skill | Purpose |
|---|---|
| [Claude Core](skills/claude-core/SKILL.md) | General task execution, planning, tool discipline, quality control |
| [YouTube Manager](skills/youtube-manager/SKILL.md) | Channel strategy, publishing workflow, metadata, analytics |
| [Video Editor](skills/video-editor/SKILL.md) | Editing plans, pacing, captions, audio, color, export |
| [Software Engineer](skills/software-engineer/SKILL.md) | Architecture, implementation, debugging, testing, deployment |
| [Research Analyst](skills/research-analyst/SKILL.md) | Evidence-based research, source evaluation, reports |
| [Content Writer](skills/content-writer/SKILL.md) | Scripts, articles, posts, briefs, storytelling |
| [Project Manager](skills/project-manager/SKILL.md) | Scope, milestones, risks, task tracking, delivery |
| [Automation Builder](skills/automation-builder/SKILL.md) | Reliable workflows, integrations, APIs, scheduled jobs |
| [Data Analyst](skills/data-analyst/SKILL.md) | Data cleaning, analysis, visualization, insights |
| [Security Reviewer](skills/security-reviewer/SKILL.md) | Defensive security reviews and secure development |
| [Prompt Engineer](skills/prompt-engineer/SKILL.md) | Clear, testable prompts and reusable prompt systems |
| [Learning Tutor](skills/learning-tutor/SKILL.md) | Step-by-step teaching, exercises, feedback |

## Quick start

1. Open the skill folder that matches your task.
2. Read its complete `SKILL.md`.
3. Follow its workflow and safety constraints.
4. Load only relevant skills; combine them for cross-domain tasks.

## Skill format

```text
skills/<skill-name>/SKILL.md
```

Each file begins with YAML frontmatter:

```yaml
---
name: skill-name
description: What the skill does and when to use it.
---
```

## Operating principles

- Understand the requested outcome before acting.
- Inspect existing files and systems before modifying them.
- Preserve user data, conventions, and working behavior.
- Prefer small, reversible changes over risky rewrites.
- Never invent test results, sources, metrics, or completed actions.
- Protect secrets and personal data.
- Ask before destructive, public, financial, or irreversible actions.
- Verify outputs and report limitations honestly.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

No license has been declared yet. Add a license before redistributing or reusing this repository publicly.
