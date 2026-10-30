# Spec Kit, agent skills, and dot folders

## What Spec Kit provides

[GitHub Spec Kit](https://github.com/github/spec-kit) provides reusable templates, scripts, and agent workflows for describing behavior, planning a solution, breaking it into tasks, and implementing and verifying it. This repo uses version 1.2.5 with Codex skills mode.

For the greeting exercise:

```text
spec.md  → Passing Ada should print Hello, Ada!
plan.md  → Use a Rust CLI and standard-library argument handling.
tasks.md → Write a test, implement the greeting, verify it.
Rust code → The working program (not yet implemented).
```

## What .agents/skills/ contains

Each subfolder holds one reusable workflow, described in a SKILL.md file. For example, `.agents/skills/speckit-specify/SKILL.md` tells the agent how to create a specification; `$speckit-specify` invokes that skill in Codex chat. Skills can include scripts or references as supporting resources. See the [official skills explanation](https://developers.openai.com/plugins/concepts/skills).

These files guide the coding agent. Cargo does not compile them. The `.specify/` folder supplies shared templates, helper scripts, workflows, configuration, and the project constitution.

## Why names start with a dot

On macOS and Linux, a leading dot makes a name hidden in ordinary directory listings. Developers often use it for tool configuration and support files. `.agents/` contains agent skills, `.specify/` contains Spec Kit infrastructure, and `.git/` contains Git internals.

The dot does not make content private or secure and does not automatically exclude it from Git. Ignore rules control which untracked files are omitted from normal staging. Shared skills and most Spec Kit files are committed; `.specify/feature.json` is machine-local and ignored.

Use `ls -a` in a terminal or Command + Shift + . in macOS Finder to show hidden files.

[Browse every repository file and its matching explanation](Repository-file-map).
