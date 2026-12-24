---
title: "OpenSpec + Claude Code: Build Your Own Spec-Driven Workflow in Three Files"
seoTitle: "OpenSpec + Claude Code: Your Own Spec-Driven Workflow"
seoDescription: "Build a spec-driven workflow with OpenSpec and Claude Code: test plans, TDD and automatic reviews by fresh agents, in three small files."
datePublished: 2026-12-24T07:24:06.068Z
cuid: cmy18k09d000402nx8v2jgtlw
slug: openspec-claude-code-spec-driven-workflow
cover: https://cdn.hashnode.com/uploads/covers/649161dbb3d658f7e8f31d6c/0a2da257-e7ac-4301-a28e-41344c7b31da.png
tags: ai, react-native, testing, claude-code, spec-driven-development, openspec

---

AI agents write code fast. The hard part is agreeing on *what* they should write, and checking that they really did it.

I use [OpenSpec](https://github.com/Fission-AI/OpenSpec) for the first part. It works well, but I kept missing a few things: a clear test plan, a review I didn't have to ask for, and a way to change my mind without the plan and the code drifting apart. So I built a small workflow on top of it, using tools that Claude Code already includes.

In this article we'll cover:

- What OpenSpec is and the problem it solves
- Its default workflow, and where it falls short for me
- The Claude Code tools that fill those gaps
- How to build your own version with three files you can copy
- What happened when I used the full version on a bigger React Native feature

---

## The Problem: The Agreement Lives in the Chat

You ask an agent for a feature. You discuss the details, it writes the code, and it looks fine.

A week later you want to change something. What did you agree on? What should happen when the request fails? The answers are in a chat you already closed. The next session starts from zero and has to guess from the code.

The code tells you what the app *does*. It doesn't tell you what it *should* do.

---

## What Is OpenSpec?

OpenSpec is an open source tool that keeps that agreement in your repo, as plain Markdown. It works with many coding agents, not only Claude Code.

There are two main folders:

```text
openspec/
  specs/      How the system behaves today
  changes/    What you want to change, one folder per change
```

Each change has a few files:

- `proposal.md`: what changes and why
- `specs/`: what the system must do, written as concrete scenarios
- `design.md`: the technical decisions, when they are needed
- `tasks.md`: the steps to build it

A scenario looks like this:

```markdown
#### Scenario: Unknown code
- **WHEN** the customer enters a discount code that does not exist
- **THEN** it fails with an error saying the code is unknown
```

You read this *before* any code is written. Fixing a sentence is much cheaper than fixing a feature.

### The Default Workflow

| Step | What it does |
| --- | --- |
| `/openspec-explore` | Think about the idea (optional) |
| `/openspec-propose` | Write the plan |
| `/openspec-apply-change` | Write the code, task by task |
| `/openspec-archive-change` | Merge the new specs into the main ones and close the change |

There are two more: one updates the plan and one syncs the specs without closing the change. That's it. It's light, and it works with existing projects.

---

## Where It Falls Short for Me

OpenSpec is flexible on purpose, and that's a good thing. But flexible also means that some decisions are left to you:

| By default | What I was missing |
| --- | --- |
| Every task says how to verify it | Which test covers each scenario, and what to do when a test fails |
| Each group of tasks brings its own tests, but nothing says to write them first | TDD: write the tests, see them fail, then write the code |
| There is a `verify` step, but it's optional and you have to turn it on | A review that always runs |
| The `update` step changes the plan, never the code | One step that keeps both in sync |
| Archiving recommends syncing the specs, but you can skip it | Specs that are synced every time |
| Every change follows the same process | More care for risky changes, less for simple ones |

The good news is that you don't need to fork anything. OpenSpec lets you add your own rules, and actions that run before or after a step.

---

## The Claude Code Tools We'll Use

- `CLAUDE.md`: project instructions that Claude reads at the start of every session. Good for short rules.
- **Skills**: instructions for one kind of task. Claude loads the full text only when it needs it. OpenSpec's own steps are skills, and we'll write one too.
- **Subagents**: separate agents that start with a clean context. They haven't seen your conversation, your code or your specs.
- `/code-review`: looks for bugs in your changes. You choose the effort, from `low` to `max`.
- `/simplify`: cleans up the changed code. It doesn't look for bugs.
- `/security-review`: looks for security problems in your changes.

They all come with Claude Code. The workflow just decides *when* to use each one.

---

## The Workflow

![The full workflow: explore, propose, apply and archive, with adjust available at both review points](https://cdn.hashnode.com/uploads/covers/649161dbb3d658f7e8f31d6c/4a232ccd-686f-40df-b126-a08689c255b1.png align="center")

Blue steps are commands. Yellow is you. Purple is what happens when you want something different.

The ideas behind it:

1. **The plan says how each scenario is tested.** If a scenario has no test, the plan says why.
2. **The spec decides.** When a test fails, we don't ask "how do I make it pass?". We ask "what does the spec say?".
3. **The effort depends on the risk.** Every change is Normal or High complexity, and that decides how deep the code review goes.
4. **The review starts by itself, with fresh eyes.** The agent that wrote the code doesn't review it alone. Each reviewer is a new agent that has never seen your code or your specs: it reads them for the first time, like a teammate who just opened your pull request. It doesn't know how the code was written or why, so it isn't biased in favor of it.
5. **A finding is a claim, not a fact.** The agent must check it in the code before fixing it or discarding it.
6. **There is one way to change your mind**: `adjust`. It always goes spec, then test, then code.

### Complexity Decides the Review

A small text change and a payment flow don't need the same review. So the agent estimates the complexity early, while you **explore** the idea. If you skip that step, it does it when it writes the plan. The result and its reason go in the proposal, so you can disagree before any code exists.

A change is **High** if at least one of these is true:

- It changes stored data, or an API that others use.
- It has many cases or states, or things that happen at the same time.
- It affects several parts of the system, or its architecture.
- It depends on something new to you.
- It's hard to undo.

Everything else is **Normal**. Size doesn't count: a long change can be simple, and a short one can be dangerous.

There is a second question: is the code **sensitive**? That means access, personal data, payments, outside input, secrets or new dependencies. It doesn't change the complexity, but it adds a security review.

Together, they decide what happens at the end of `apply`:

| Change | `/simplify` first | `/code-review` | Plan and tests review | `/security-review` |
| --- | --- | --- | --- | --- |
| Normal | No | `low` | Yes | No |
| Normal and sensitive | No | `low` | Yes | Yes |
| High | Yes | `high` | Yes | Yes |

If the code turns out to be harder than expected, the agent can raise the complexity to High, but only you can lower it.

### Inside `apply`

This is the most important part of the workflow, from the first test to the final report.

It also brings a kind of **TDD** (test-driven development) into spec-driven development. The spec says what must happen, and the tests come from its scenarios. For each part of the change, the agent:

1. Writes the tests first.
2. Runs them and sees them fail, for the right reason.
3. Writes the code until they pass.

Step 2 is easy to skip, but it matters: a test that has never failed may not be testing anything. It isn't strict TDD, because the agent writes the tests in small groups instead of one by one.

This is the whole process:

![Inside apply: write the tests, implement, review according to the risk, check each finding, fix, and report](https://cdn.hashnode.com/uploads/covers/649161dbb3d658f7e8f31d6c/8a7172d7-367d-4373-900f-f5f1be035858.png align="center")

---

## Build Your Own in Three Files

My full version has more pieces, because I share it between many projects. You don't need them to start. This is a smaller version with the same ideas.

You need Claude Code, Node.js 22.20 or later, a git repo with at least one commit, and OpenSpec 2.4.2 or later, the version I tested:

```bash
npm install -g @fission-ai/openspec@latest
cd your-project
openspec init --tools claude --scope project
```

### File 1: `openspec/config.yaml`

`openspec init` creates this file. Replace its content with this (if you had already customized it, just add the `rules` and `lifecycle` parts):

```yaml
schema: spec-driven
skillsScope: project

rules:
  proposal:
    - End with a "Complexity" section, Normal or High, and the reason. It is High when the change touches stored data or a public API, has many cases or states, or is hard to undo.
  specs:
    - Write the failure scenarios too, not only the happy path.
  tasks:
    - Start with a "Test plan" table. One row per scenario, with the test that covers it, its type (unit, integration, end-to-end or none) and the reason.
    - Put the task that writes a test, and sees it fail, before the task that writes the code to make it pass.

lifecycle:
  actions:
    save-review-base:
      title: Save the starting point
      instructions: |
        If `<changeRoot>/.review-base` does not exist, save the output of
        `git rev-parse HEAD` in it.
    independent-review:
      title: Independent review
      instructions: |
        Read `openspec/review.md` and follow it for the whole change.
        The work is not finished until you show its report.
  triggers:
    - on: change.apply.before
      action: save-review-base
      mode: auto
    - on: change.apply.completed
      action: independent-review
      mode: auto
```

`rules` are added to the instructions when the agent writes each file of the plan. `lifecycle` says what runs before and after the implementation. Here, it saves the starting commit and launches the review at the end.

Check that OpenSpec understands it:

```bash
openspec lifecycle actions
```

You should see both actions in the list.

### File 2: `openspec/review.md`

This is the review itself. It's plain English, so change whatever you want:

```markdown
# Independent review

The user wants these subagents: launch them without asking.

## 1. Scope

Review everything that changed since the commit in the change's `.review-base` file, including
uncommitted and new files. Ignore the rest of the code.

## 2. Reviewers

Give each reviewer the scope, but not your reasoning. Reviewers never edit files.

- **Code:** the `code-review` skill, level `low` if the complexity is Normal, `high` if it is High.
- **Plan and tests:** a new subagent that reads the proposal, specs and tasks. Is every scenario
  met? Does every planned test exist? Would it fail if the behavior broke?
- **Security:** a new subagent that uses the `security-review` skill. Only if the complexity is
  High, or the change touches access, personal data, payments, outside input, secrets or new
  dependencies.

If the complexity is High, run the `simplify` skill and the tests before the reviewers start.

Every finding needs a concrete case: what happens, and what should happen. Leave style out.

## 3. Findings

A finding is a claim, not a fact. Check it in the code before you act.

- **False:** discard it and say why.
- **Major** (breaks something, a security risk, or not what the plan says): fix it and run the tests.
- **Minor, or not proven:** leave it for the user.

## 4. Fixes

Ask a new subagent to review only the fixes: is the problem solved, and did the fix break anything?
If it is still wrong after two attempts, stop and ask the user.

## 5. Report

Show what was fixed, what was discarded and why, which reviews ran, and what the user has to decide.
Save it as `review.md` in the change's folder. Add later reviews at the end.
```

These are the review steps from the `apply` diagram above, written as instructions.

One detail: `/security-review` compares your branch with `origin`, so your repo needs a remote. Without one, in my test, the agent did the security review by hand and said so in the report.

### File 3: `.claude/skills/adjust/SKILL.md`

This skill is for the moment you say "actually, I'd prefer...":

```markdown
---
name: adjust
description: Change anything about an OpenSpec change that is not archived yet, before or after implementing it, keeping plan, tests and code in sync. Use whenever the user asks to fix, change, add or remove something in it, even if they do not name this skill.
---

# Adjust

1. Find the change with `openspec list --json`. If several fit, ask which one.
2. Read its plan and the code involved.
3. Decide what the request affects. If the code does not do what the plan says, it is a bug: fix
   only the code. If the request changes what was agreed, the plan changes too.
4. Update in this order: **spec, test, code**. If there is no code yet, stop at the plan.
5. Run `openspec validate "<name>" --strict` and the project's tests.
6. If code changed, follow `openspec/review.md`, only for what you just changed.
7. Tell the user what changed: plan, tests, code, or only one of them.

Ask first only if the request is ambiguous or removes something already agreed.
```

### And a Few Lines in `CLAUDE.md`

```markdown
## OpenSpec

- While exploring an idea, estimate its complexity, Normal or High, and say why. Use the rule in `openspec/config.yaml`.
- To change something in a change that is not archived, use the `adjust` skill. Never edit the code and leave the plan behind.
- When archiving a change, always sync its specs first. Do not ask.
- If a test fails, the spec decides who is right. Never weaken a test to make it pass.
```

### Try It

Commit those files, open a new Claude Code session, and start with something small:

```text
/openspec-propose Add discount codes to the cart
```

Read the plan. If you like it:

```text
/openspec-apply-change
```

If you want something different, just say it: "no code may take off more than 50%". When you're happy, ask Claude to archive the change.

I tried these exact files on a tiny cart project with a very similar request. This is what happened:

- The plan had 10 scenarios, and each one had its test.
- The review started by itself. It found no bugs, but it did find a weak test: with a small change in the formula, a price could be one cent wrong and every test would still pass.
- I asked for the 50% limit without naming any skill. Claude used `adjust` and updated the spec, the tests and the code, and then reviewed only that.
- When I archived the change, the specs were synced without asking me.

---

## A Bigger Example: A 3D Model Viewer in React Native

I used the full version on a React Native sample app. The feature: open a 3D model, change its shapes and colors, play its animations, and activate or delete models. The viewer is a web page inside a `WebView` that talks to the app.

**The plan** marked it as High complexity, because of the many combinations of options. It had 51 scenarios:

| Type | Scenarios |
| --- | --- |
| Unit | 30 |
| Integration | 16 |
| No test, with a reason | 5 |

That doesn't mean 46 tests. Scenarios that belong together share one, so there were 25.

**The review** found real bugs. These are my favorites:

- If you switched to another model and came back before it loaded, the wrong model stayed on the screen, under the first one's name. You could **delete the wrong model**.
- After deleting a model, an old response that was still on its way **brought it back**.
- On iOS, VoiceOver couldn't reach the play button.

Three tests also had to be corrected. They passed, but they would have missed the bug they were written for.

**What the review didn't find** matters too. On a foldable phone, the delete button covered the options. On Android, the menu labels were cut off. Those only showed up when the app ran on devices and simulators.

**Changing my mind** was the other big test. In a redesign of the same app, I made three rounds of adjustments after the first review. Each one updated what it needed and got its own small review.

---

## The Limits

- **These are instructions, not guarantees.** The agent usually follows them, but nothing forces it to. If something must always happen, put it in your CI.
- **Better code and better delivery come with a price.** Depending on the change, one agent or several agents could review it, and that takes more tokens and more time.
- **You still have to test your app.** Especially on real devices.

I wouldn't use it for a typo, a quick prototype, or code you'll throw away. For a feature you'll maintain, I think it's worth it.

---

## Final Thoughts

OpenSpec gives you the agreement. Claude Code gives you the tools to check it. The workflow is just a few text files that connect them.

Start with the three files and change them as you go. If the review is too strict, edit `review.md`. If a step annoys you, remove it. The best workflow is the one you'll actually use.

What would you add to yours? Let me know in the comments.