# Coding Boot

[简体中文](README.md) · **English**

> **Boot your AI coding environment with one skill.**<br>
> People get distracted. Let AI keep track of the process.<br>
> Trust the model. Check its context first.<br>
> Write less. Keep less in your head.

Coding Boot is an **AI coding skill** that helps you start a project and pick up where you left off. It reads the codebase, asks about missing requirements, and helps you agree on working rules and acceptance criteria. In a fresh chat, it reads three Markdown files to find the last checkpoint and the next decision you need to make.

[Quick start](#quick-start) · [Three files](#three-files) · [Workflow](#workflow) · [View the skill](SKILL.md)

## Pick up where you left off

Yesterday you tested what happens when 20 people claim the last voucher at once. Today you open a fresh chat. Do you remember which case you still need to test?

> **You**　`$coding-boot Resume this project.`
>
> **AI**　The last test recorded one order from 20 simultaneous claims. We haven’t tested repeated submissions from the same user yet.
>
> **You**　How about adding a recommendation engine while we’re here?
>
> **AI**　We can park that idea in the backlog. The duplicate submission case is still open.
>
> **P3 · Voucher claims | REVIEW | Awaiting acceptance**<br>
> Go back to execution to test it, or stay in review and inspect the results first?

This example uses progress saved in the project. You don’t have to paste the previous conversation into a new chat.

## Quick start

This example uses [Codex](https://developers.openai.com/codex/skills/) on macOS or Linux.

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Fuweiqing27/coding-boot.git "$HOME/.agents/skills/coding-boot"
```

Open a new chat in **the root of the project you want to work on** and try one of these prompts. If the skill doesn’t appear, restart your client.

| Goal | Prompt |
| --- | --- |
| Preview without writing files | `$coding-boot Preview setup only. Do not write files.` |
| Start a project or take over an existing one | `$coding-boot Initialize this project. Read the repo first and ask about anything missing.` |
| Resume in a new chat | `$coding-boot Resume this project.` |

Setup starts with a read-only check. The agent asks up to three focused questions at a time and skips questions the project already answers. It creates or updates the files after you confirm the plan. **Permission to write documentation and permission to change code are separate decisions.**

Other AI coding tools may load skills differently. Check [SKILL.md](SKILL.md) and confirm that your client can read the templates and project instructions. The current instructions and templates are written in Chinese.

## Three files

An operating system loads its working environment at boot. Coding Boot does the same for project context, collaboration rules, and task state. The rules stay in the project so future chats can read them.

| Project file | What the next chat needs to know |
| --- | --- |
| [AGENTS.md](assets/AGENTS.md) | Which constraints matter here? Who decides when to change phases? |
| [README.md](assets/README.md) | Who is this for? Where should I start reading? How do I run and verify it? |
| [TODO.md](assets/TODO.md) | What’s the current task? What’s been tested? What still needs approval? |

Suppose your project uses MyBatis and the agent introduces another data access library. Check whether the agent could see the existing convention. A single line like “Use the existing MyBatis mappers” gives it more direction than a page of advice about writing good code.

Before adding a rule, ask **would deleting this change the next decision or give someone one more thing to remember?** If neither applies, leave it out.

## Workflow

**PLAN → EXECUTE → REVIEW**. The agent prompts you. You decide when to switch.

| Phase | What the agent does | What you might say |
| --- | --- | --- |
| PLAN | Reads the project, clarifies scope, exclusions, and acceptance criteria | “I approve the plan. Start execution.” |
| EXECUTE | Implements, tests, fixes, and reports gaps | “Move to review.” |
| REVIEW | Shows changes, evidence, and risks, then waits for acceptance | “Accepted. Hold off on the next task.” |

Each reply should end with the current task, phase, and next decision. Passing tests don’t count as user acceptance. Go back to execution for fixes or planning for a change in scope. You can pause at any time.

**Limits.** The skill relies on the agent following project instructions. It has no background process or tool-level enforcement. On resume, it checks the files against the code and available test evidence. It doesn’t install project dependencies or recover decisions that were never recorded.

**Updates.** Run `git -C "$HOME/.agents/skills/coding-boot" pull --ff-only`. Rules in projects you already initialized stay unchanged.
