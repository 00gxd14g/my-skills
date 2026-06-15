# AI Coding Agent Skills

This repository contains reusable skill packages for AI-assisted software
development workflows. Each top-level directory is an independent skill and
normally includes a `SKILL.md` entry point plus optional references, scripts,
assets, or agent metadata.

The repository stores skills as normal source files so they can be reviewed,
versioned, and installed individually. It does not use a binary ZIP bundle.

## Categories

### Engineering Workflows

- `brainstorming`
- `executing-plans`
- `systematic-debugging`
- `test-driven-development`
- `verification-before-completion`
- `writing-plans`
- `using-git-worktrees`

### Code Review and Security

- `frontend-code-review`
- `requesting-code-review`
- `receiving-code-review`
- `security-best-practices`
- `gh-fix-ci`

### Frameworks and Platforms

- `aspnet-core`
- `next-best-practices`
- `next-cache-components`
- `next-upgrade`
- `winui-app`
- `shadcn`
- `playwright`

### Documents and Productivity

- `doc`
- `pdf`
- `spreadsheet`
- `jupyter-notebook`
- `linear`
- `notion-knowledge-capture`
- `notion-meeting-intelligence`
- `notion-spec-to-implementation`

### Design and Frontend

- `frontend-design`
- `frontend-prime`
- `redesign-existing-projects`
- `ui-ux-pro-max`
- `web-design-guidelines`

Other specialized packages are available at the repository root.

## Structure

```text
skill-name/
├── SKILL.md          Required instructions and routing
├── agents/           Optional agent metadata
├── assets/           Optional templates or media
├── references/       Optional detailed guidance
└── scripts/          Optional automation
```

## Usage

Read the selected skill's `SKILL.md` before using its supporting files. To
install a skill manually, copy the complete skill directory into the skills
directory used by your coding agent.

Example:

```bash
cp -R systematic-debugging "$CODEX_HOME/skills/"
```

Some skills are product-specific and may require additional tools, connectors,
or environment configuration.

## Maintenance

- Keep each skill self-contained.
- Do not commit nested `.git` directories, generated archives, or secrets.
- Preserve attribution and license files included with individual skills.
- Review scripts before execution, especially when a skill was imported from
  another project.

## Licensing

Licensing varies by skill. Refer to the `LICENSE` or `LICENSE.txt` file inside
each skill directory. A missing license does not imply permission to
redistribute that skill.
