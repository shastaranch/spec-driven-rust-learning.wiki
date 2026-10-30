# Spec-driven vs prompt-driven development

Spec-driven development starts with a written, reviewable definition of behavior. Prompt-driven development starts with instructions given to an AI. The difference is where requirements live and how consistently you check them.

“Prompt-driven development” is an informal term. Here it means building software mainly through successive chat instructions. These approaches can overlap: prompts can be detailed and version-controlled, and specifications can be created through conversation.

## Comparison

| Aspect | Prompt-driven development | Spec-driven development |
| --- | --- | --- |
| Starting point | “Build me a greeting CLI.” | A document defining greetings, inputs, errors, and scope |
| Requirements | Often spread across chat messages | Stored in version-controlled files |
| Ambiguity | AI makes assumptions; you correct them | Resolve important questions before coding |
| Verification | Review output and request fixes | Check implementation against acceptance scenarios |
| Changes | “Also handle empty names.” | Update the spec, tests, and implementation together |
| Continuity | Depends heavily on conversation context | Another person or agent can read the artifacts |

These are typical working patterns, not guarantees. A specification only helps when it stays current and the implementation is actually checked against it.

## Our Rust greeting example

A prompt could say:

> Create a Rust program that greets someone by name.

That leaves several questions unanswered:

- What happens without a name?
- Is an empty name allowed?
- What happens with two arguments?
- Should errors go to stdout or stderr?

Our [greeting specification](File--specs--001-greeting-cli--specdotmd) makes those decisions explicit:

| Input | Expected behavior |
| --- | --- |
| No arguments | `Hello, world!` plus one newline on stdout; empty stderr; status 0 |
| One nonempty name | Personalized greeting plus one newline on stdout; empty stderr; status 0 |
| Empty or whitespace-only name | `error: name must not be empty` plus one newline on stderr; empty stdout; status 2 |
| Two or more arguments | `error: expected at most one name` plus one newline on stderr; empty stdout; status 2 |

The spec also defines whitespace trimming and error precedence. Those decisions become tests, allowing us to judge whether the program meets its requirements.

## Prompts still have a role

You still use prompts in spec-driven development. For example:

> Implement story 1 from spec.md and verify its acceptance scenario.

The prompt directs the work; the spec provides the durable contract. Spec Kit supplies templates, scripts, and agent workflows to organize that process. You can practice spec-driven development without Spec Kit.

For a quick experiment, a prompt may be enough. For this learning repo, a small spec makes decisions visible and helps explain why each test and piece of Rust code exists. Specifications can evolve as you learn; update the relevant acceptance examples and tests when changing behavior.

## Try it while learning

1. Read the default-greeting acceptance scenario.
2. Predict stdout, stderr, and exit status before writing code.
3. Turn that expectation into a failing test, then implement the behavior.
4. Change the default greeting in the spec, update the test, observe it fail, and update the code.

This exercise connects the requirement, test, and implementation instead of relying on whether the generated program looks plausible.

[Spec Kit and repository folders](Spec-Kit-and-repository-folders) · [Wiki home](Home)
