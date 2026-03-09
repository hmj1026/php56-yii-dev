# php56-yii-dev

`php56-yii-dev` is a Codex skill package for legacy Yii 1.x backend work on PHP 5.6 codebases that need to remain compatible with future PHP 7 upgrades.

## What This Repository Contains

- `SKILL.md`: the main skill definition, workflow, and output contract
- `agents/openai.yaml`: published skill metadata and default prompt
- `references/`: supporting guidance for PHP compatibility, Yii backend patterns, PHPUnit 5.7, TDD, DDD-lite, and Context7 usage
- `AGENTS.md`: contributor guide for updating this repository

## Purpose

This skill is designed for backend implementation, debugging, refactoring, hardening, and review tasks in legacy Yii 1.x applications. It emphasizes:

- PHP 5.6 runtime compatibility
- PHP 7-safe coding choices
- thin controllers and pragmatic service/domain boundaries
- TDD and characterization tests for risky legacy changes
- Context7 as the primary knowledge refresh source

It is not intended for frontend-only work, generic documentation tasks, or non-PHP stacks.

## Typical Usage

Prompt Codex with the packaged skill directly:

```text
Use $php56-yii-dev to implement this Yii 1.x bugfix with PHP 5.6 compatibility, PHP 7-safe style, and TDD.
```

Use the reference docs when updating the skill so `SKILL.md`, `agents/openai.yaml`, and `references/` stay aligned.

## Maintaining The Skill

1. Update `SKILL.md` when workflow or behavioral guidance changes.
2. Update `agents/openai.yaml` when the public interface text changes.
3. Add or revise files in `references/` when supporting detail should live outside the main prompt.
4. Review changes with `git diff -- SKILL.md agents/openai.yaml references/ README.md`.
