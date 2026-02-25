# CLAUDE.md

This file provides guidance for AI assistants (such as Claude Code) working in this repository.

## Repository Overview

This is the **`barrynauta/barrynauta` GitHub profile repository**. GitHub treats this specially: the `README.md` in this repository is rendered directly on the [barrynauta GitHub profile page](https://github.com/barrynauta).

There is no source code, build system, or test suite — the sole artifact is `README.md`.

## Repository Structure

```
barrynauta/
├── README.md      # GitHub profile page content (the only deliverable)
└── CLAUDE.md      # This file
```

## File Conventions

### README.md

- Written in standard GitHub-flavored Markdown.
- Uses emoji bullet points for visual style (e.g., `👋`, `📫`).
- HTML comment blocks (`<!--- ... --->`) are used for meta-notes that should not appear in the rendered output.
- Keep content concise — this is a profile card, not documentation.
- Do not add sections that expose private or sensitive personal information unless the owner explicitly requests it.

## Development Workflow

There is no build, lint, or test step. The workflow is:

1. Edit `README.md` to update the profile content.
2. Commit with a clear message describing what changed and why.
3. Push to the feature branch and open a pull request against `master`.

### Commit Message Style

Follow the pattern already used in this repo:

```
<Short imperative summary>

- Bullet explaining each logical change
- Additional bullets as needed
```

Example from history:
```
Update README to remove personal information

- Removed personal interests and learning details from README
```

### Branches

| Branch | Purpose |
|--------|---------|
| `master` | Production — what GitHub renders on the profile |
| `claude/<session-id>` | AI-assisted work sessions |

Always develop on a `claude/...` branch and open a PR to `master`.

## Key Constraints

- **No code, no tests, no build tooling** — do not introduce them unless explicitly asked.
- **Privacy-first** — the most recent commit deliberately removed personal details. Do not re-add personal information (interests, learning goals, location, etc.) unless the owner asks.
- **Minimal by design** — resist the urge to expand the README with sections, badges, stats widgets, or other embellishments unless requested.

## Git Remote

The remote is configured as:

```
origin  http://local_proxy@127.0.0.1:45348/git/barrynauta/barrynauta
```

When pushing, always use:

```bash
git push -u origin <branch-name>
```

Branch names must start with `claude/` for AI session branches, otherwise the push will be rejected with HTTP 403.
