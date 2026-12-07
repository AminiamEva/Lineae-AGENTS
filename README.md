# Lineae Agents

**Simplify the problem before simplifying the code.**

An `AGENTS.md` for AI coding agents working on [Lineae](https://github.com/AminiamEva/Lineae), a WYSIWYG LaTeX editor. Inspired by [Ponytail](https://github.com/DietrichGebert/ponytail), it favours minimal, complete changes, evidence-driven debugging and explicit invariants across editing, typesetting and presentation.

## Why

A rendering flicker survived repeated debugging attempts until a familiar graphics technique — double buffering — was identified as a solution. The lesson is not to use double buffering everywhere. It is to recognise familiar problem structures before pursuing increasingly elaborate project-specific fixes, and to distinguish a correct result from a correct transition.

The rules require research before non-trivial work, discussion of consequential choices and external reuse rights, falsifiable hypotheses, a reset after two distinct unsuccessful repairs, and verification of the actual failure. They protect native LaTeX source, TeX-derived fidelity and a quiet interface. Every agreed requirement must be completed and verified or explicitly reported as outstanding; questionable requirements must be challenged rather than silently ignored.

## Use

Read [AGENTS.md](AGENTS.md). Review it against the target checkout, then merge it into the root `AGENTS.md` of Lineae. Preserve any current, narrower repository or directory instructions and local build requirements that remain applicable. The file is plain Markdown, not an executable plugin. It does not install or enforce itself.

## Scope and provenance

This is a standalone instruction set, not a fork of the editor. It draws on the upstream Ponytail instructions and Lineae's existing development conventions; the debugging and rendering rules are project-specific additions. The original Ponytail project is MIT-licensed (Copyright (c) 2026 DietrichGebert). This instruction set is distributed under MIT; Lineae itself remains AGPL-3.0-only unless otherwise indicated by its repository.

## Licence

[MIT](LICENSE).
