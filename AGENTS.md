# Repository Guidelines

## Project Structure & Module Organization
This repository packages one Codex skill for legacy Yii 1.x backend work. [`SKILL.md`](./SKILL.md) is the canonical prompt and workflow definition. [`agents/openai.yaml`](agents/openai.yaml) holds the published interface metadata. Supporting guidance lives in [`references/`](references), with one topic per file, such as PHP compatibility, PHPUnit 5.7 traps, DDD boundaries, and Context7 query rules.

## Build, Test, and Development Commands
There is no build step or app runtime in this repo. Use lightweight review commands instead:

- `rg --files` lists the repository contents quickly.
- `sed -n '1,200p' SKILL.md` reviews the main skill prompt before editing.
- `sed -n '1,200p' agents/openai.yaml` checks exposed metadata and default prompt text.
- `git diff -- SKILL.md agents/openai.yaml references/` reviews only contributor-facing changes.
- `git status --short` confirms the final file set before commit.

## Coding Style & Naming Conventions
Keep Markdown concise, imperative, and task-oriented. Use sentence-case bullets unless a proper noun requires otherwise. Prefer short sections, explicit checklists, and concrete examples over narrative prose. Add new reference files in lowercase kebab-case, for example `security-hardening.md`. Preserve YAML with two-space indentation and quoted strings only when needed for clarity or escaping.

## Testing Guidelines
Testing here is review-driven, not automated. Verify that Markdown headings render cleanly, links resolve, and examples match the surrounding guidance. When editing `SKILL.md`, confirm that referenced files exist and that the workflow order still matches the documented rules in `references/`. When editing `agents/openai.yaml`, re-check that `display_name`, `short_description`, and `default_prompt` stay aligned with `SKILL.md`.

## Commit & Pull Request Guidelines
Git history is currently minimal and includes only `Initial commit`, so follow a simple imperative style with scoped subjects, for example `docs: tighten PHPUnit reference wording` or `skill: clarify Context7 routing`. Pull requests should explain the user-facing behavior change, list the files touched, and call out any prompt, workflow, or reference updates. Include before/after snippets when wording changes materially affect agent behavior.

## Contributor Notes
Treat `SKILL.md` as the source of truth. Update `agents/openai.yaml` only when the public skill interface changes, and update `references/` when the skill needs reusable supporting detail rather than more prompt bulk.
