# Greeting CLI behavior contract

**Repository file:** [`specs/001-greeting-cli/spec.md`](https://github.com/shastaranch/spec-driven-rust-learning/blob/main/specs/001-greeting-cli/spec.md)  
**Mapping:** This page explains exactly this one tracked repository file.

## Purpose

Defines what the greeting program must do, including normal output, errors, exit statuses, whitespace rules, and scope.

## How to use it

Read the walkthrough below before implementing. Implementation choices belong in plan.md.

## Walkthrough of the first specification

`001` identifies the first exercise; `greeting` describes its purpose; `cli` means command-line interface. The spec describes observable behavior before we choose how to implement it in Rust.

### Three user stories

| Priority | User action | Result |
| --- | --- | --- |
| P1 | Run without arguments | `Hello, world!` |
| P2 | Supply one name, such as `Ada` | `Hello, Ada!` |
| P3 | Supply an empty name or too many arguments | A precise error message |

These priorities provide an incremental implementation order. Each story can be tested independently; the default greeting is the smallest working slice.

### Acceptance scenarios are exact promises

For `Ada`, stdout must contain `Hello, Ada!` followed by exactly one newline. Stderr must be empty and the exit status must be 0.

| Observable result | Meaning |
| --- | --- |
| stdout | Normal program output |
| stderr | Error output |
| Exit status | Numeric result returned to the calling process |

This program uses 0 for success and 2 for invalid input. Status 2 is a decision in this specification, not a rule that all Rust programs must follow.

### Names and whitespace

| One argument | Expected stdout, followed by one newline |
| --- | --- |
| `Ada` | `Hello, Ada!` |
| `Ada Lovelace` | `Hello, Ada Lovelace!` |
| `  Ada  ` | `Hello, Ada!` |
| `世界` | `Hello, 世界!` |

In a terminal, quote a full name (`"Ada Lovelace"`) to pass it as one argument. Leading and trailing Unicode whitespace is removed. Internal spaces, Unicode characters, and punctuation are preserved.

### Invalid inputs and precedence

An empty or whitespace-only name produces `error: name must not be empty` plus one newline on stderr. Two or more arguments produce `error: expected at most one name` plus one newline on stderr. Both require empty stdout and status 2.

If the first argument is empty and a second argument is present, the argument-count error wins. That removes ambiguity and tells the implementation to validate argument count before name content.

### Requirements connect the spec to tests

| Requirement | Behavior to test |
| --- | --- |
| FR-001 | Default greeting with no arguments |
| FR-002 | Personalized greeting with one nonempty name |
| FR-003 | Trim surrounding Unicode whitespace; preserve remaining characters |
| FR-004 | Empty-name error and status 2 |
| FR-005 | Too-many-arguments error and its precedence |
| FR-006 | Exact output streams, newline, and status |

For example: FR-001 → test execution with no arguments → assert exact stdout, empty stderr, and status 0 → implement the default greeting. Tests make the written promises executable.

### Scope and learning outcomes

There are no files, network requests, interactive prompts, persistence, or flags. Even `--help` and `-h` are treated as names. Non-Unicode operating-system arguments are outside this lesson's contract.

Completion requires passing acceptance checks, explaining the requirement-to-test mapping, and practicing a change through spec → failing test → implementation. The program is deliberately small so the workflow is easy to inspect.

Read the matching [implementation plan](File--specs--001-greeting-cli--plandotmd), [tasks](File--specs--001-greeting-cli--tasksdotmd), and [quickstart](File--specs--001-greeting-cli--quickstartdotmd) next. These are separate artifacts: behavior, design, work queue, and execution instructions.

[All repository files](Repository-file-map) · [Wiki home](Home)
