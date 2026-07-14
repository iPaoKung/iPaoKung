# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is a **GitHub special profile repository**. Because the repository name
(`iPaoKung/iPaoKung`) matches the owner's GitHub username, its `README.md` is
rendered on the owner's public GitHub profile page at
<https://github.com/iPaoKung>.

There is no application code, build system, test suite, or dependencies. The
entire content is a single Markdown file, `README.md`. Any work here is
**content editing and Markdown formatting**, not software engineering.

## Repository structure

```
.
├── README.md    # The profile content shown on github.com/iPaoKung
└── CLAUDE.md    # This file
```

## Working conventions

- **The deliverable is `README.md`.** Edits should improve the profile
  content: introduction, interests, skills, links, and any GitHub-flavored
  Markdown flourishes (badges, stats cards, emoji).
- **GitHub-Flavored Markdown (GFM).** GitHub renders the profile with GFM.
  HTML embedded in Markdown is allowed and commonly used for layout (e.g.
  `<img>`, `<div align="center">`, `<a>`), but GitHub sanitizes HTML, so
  scripts and most style attributes are stripped — don't rely on them.
- **The HTML comment block matters.** The `<!--- ... --->` comment near the
  bottom of `README.md` is GitHub's default onboarding note. It's invisible on
  the profile; keep it or remove it, but don't leave it half-edited.
- **Preserve the owner's voice and language.** The README may mix English and
  Thai (the owner writes Thai). Don't translate or rewrite existing personal
  content unless asked.
- **No secrets or private data.** This file is public on the owner's profile.
  Never add email addresses, tokens, or personal details the owner hasn't
  already chosen to publish.

## Verifying changes

There is nothing to build or run. To check a change:

- Confirm the Markdown renders as intended — GitHub shows a **Preview** tab in
  its editor, and the profile updates immediately on push to the default
  branch.
- Verify any linked images/badges resolve (e.g. shields.io URLs) and that
  links point where intended.

## Development workflow

- **Default branch:** `main`. Pushing to `main` updates the live profile
  immediately.
- **Branches:** Feature/content work happens on a dedicated branch (this
  session uses `claude/claude-md-docs-pilik0`); open a pull request into `main`
  when a review step is wanted, or commit directly for trivial content tweaks.
- **Commits:** Use short, descriptive messages (e.g. `Add tech-stack badges`,
  `Update learning section`).
- Do **not** open a pull request unless explicitly asked.
