---
date: '2026-04-26T10:25:15+05:30'
lastmod: '2026-12-01T18:33:00+05:30'
title: 'The AI Command Center: Managing Multiple Projects From One Operational Layer'
categories: ["software-development", "AI"]
tags: ['software-development', 'ai', 'tools', 'productivity', 'agents', 'workflow']
description: "How a cluttered experiment to manage three inherited native codebases with a $20 AI subscription evolved into a lightweight, Markdown-first operational layer for human and agentic workflows."
ShowToc: true
cover:
  image: "/img/post-covers/ai-command-center.webp"
  alt: "Several intricate paths converging around a quiet central hub."
---

Earlier this year, a 20+ person team handed a project over to our small group of five. I ended up owning all of the native clients—iOS, Android, and Windows—mostly on my own. Multiple repositories, multiple languages, and seven years of accumulated shortcuts.

At first, the thought of it was stressful. Rather than panicking, I broke the situation down step by step: I shared platform usage metrics with my manager, got iOS and Android prioritized, and parked Windows for later since usage there was minimal. That cleared the political clutter. What remained was a much harder engineering problem.

The real bottleneck wasn't the workload—it was **cognitive overhead**. I barely remember my own code after a few months; here I was reverse-engineering three legacy codebases written by half a dozen people who had clearly rushed to ship. At the same time, I had to track what was done, what was next, and what was blocked across every platform simultaneously.

Back then, I was working on a $20 Claude subscription. Every new session started the same way: burning the first chunk of context re-explaining the codebase, re-orienting the model to where I left off, and re-answering questions the system should already know. By lunchtime I would hit the token cap and have to switch accounts with a colleague just to keep moving (thanks, Arun!).

Out of that frustration, I built what I called the **Command Center**—originally as a somewhat wild experiment. Over the past several months, that setup has evolved significantly. It started out bloated and over-engineered, and over time I stripped away almost all the heavy machinery until only what actually works survived.

This is the rewritten blueprint: what the Command Center is, what I threw out from v1, and how I run multiple independent projects with AI coding agents today.


> **Update, December 2026:** the `.ops/` folder described below has since been replaced by a tool I built, **Keel**, which keeps the same idea (plain files above your repositories that people and agents share) but checks the rules instead of only describing them. The newer write-up is [Keel: The Next Version of My Command Center, Now Running It](/posts/software-development/keel-from-folder-of-markdown-to-a-workspace-agents-can-trust/). This post stays as the original idea and the reasoning behind it.

---

## The Core Idea: An Operational Layer Above Your Code

Instead of scattering docs across Notion, tasks across issue trackers, and status across half a dozen terminal tabs, you place **one shared operational layer above your repositories**—not inside them.

```text
WorkspaceRoot/
├── AGENTS.md                 ← authoritative rules for any coding agent
├── projects.json             ← project registry (paths, branches, workflows)
├── shared/                   ← shared design tokens, templates, sync assets
├── sites/ (or platforms/)    ← independent product Git repos / submodules
│   ├── app-ios/              ← own history, own deploy, untouched by siblings
│   ├── app-android/          ← own history, own deploy, untouched by siblings
│   └── app-web/              ← own history, own deploy, untouched by siblings
└── .ops/                     ← the Command Center operational layer
    ├── now.md                ← active focus, current findings, pending checks
    ├── todo/backlog/         ← per-project Markdown task backlogs
    ├── docs/<project>/       ← stable guides & known commands per project
    ├── memo/                 ← architectural decisions, trade-offs & KT notes
    ├── changelog/            ← dated change logs linking verification & commits
    ├── diagrams/             ← architecture diagrams + explanatory notes
    ├── scripts/              ← fast status, identity & sync checks
    └── dashboard/            ← tiny, zero-dependency local Node UI
```

Keeping product repositories independent—whether as sibling folders or pinned Git submodules—is non-negotiable. Operations inside `app-ios/` never bleed into `app-android/`. Each project keeps its own branch conventions, CI/CD workflows, and repository-local Git identity (`git -C <project>`), while the parent layer holds the shared map.

Almost everything in `.ops/` is plain Markdown. Humans read it in any editor; AI agents read it natively without plugins, MCP servers, or cloud APIs; and Git diffs every change cleanly.

---

## What Changed Between v1 and Now (Trimming the Bloat)

![Early v1 Command Center Dashboard prototype — aggregating git status, quick links, and docs in one tab.](/img/command-center-images/cce-home.webp)

When I first published this experiment in April 2026, I bolted on everything I thought could save tokens or tab switches:
- **Local RAG via Ollama + Mistral 7B + LanceDB** wired over MCP to answer basic lookup questions offline.
- **An embedded `xterm.js` + `node-pty` terminal** running over WebSockets inside the dashboard.
- **A built-in RSS feed reader** pulling platform newsletters.
- **Fragile automation hooks**: `PostToolUse` Python loggers estimating token savings, custom doc-staleness glob watchers (`doc_sync.js`), and end-of-day `/callitaday` JSON rotation scripts.

Looking back, that v1 dashboard turned into a high-maintenance contraption. Coding agents got much better at navigating files directly, and maintaining a local vector database, PTY binaries, and ad-hoc hook scripts created its own tax.

So I stripped the Command Center down to essentials. Today's `.ops/dashboard/` has **no AI runtime, no embedded terminal, no RSS reader, no `node_modules`, and no publish endpoint**. When I actually lived with the system across real projects, I learned that clarity beats clever tooling every single time.

---

## The Five Pillars of Operational Context

The secret to making coding agents genuinely effective across multiple codebases isn't prompting tricks—it is keeping these five Markdown primitives clean and current:

### 1. Current Focus (`.ops/now.md`)

Instead of maintaining fragile daily rollover scripts (`daily_reset.sh` and `session_summary.json`), `now.md` acts as the single living anchor at the start of any session. It records:
- What is currently in flight across the workspace.
- Recent verified changes and open findings.
- Pending verification or deployment blockers.

When a fresh agent session starts, reading `.ops/now.md` and `.ops/projects.json` replaces 1,000 tokens of manual re-orientation in seconds.

### 2. Per-Project Backlogs (`.ops/todo/backlog/<project>.md`)

![Per-project Markdown backlogs — keeping priorities and interactive checkboxes close to the code.](/img/command-center-images/cce-todos.webp)

Each project gets one plain-Markdown checklist file. No Jira tickets, no context switching. Both I and any coding agent can read or check off tasks directly in the file, and the local dashboard exposes interactive checkboxes that persist straight to disk.

### 3. Stable Project Guides (`.ops/docs/<project>/README.md`)

A concise home per repository covering what the project builds, its active branch, build/test commands, deployment workflow, and known operational caveats. This isn't exhaustive API documentation—it is the onboarding cheat sheet I wish existed before touching a repo.

### 4. Memos and KT Notes (`.ops/memo/`)

This remains the most underrated layer in the entire workspace. Standard documentation describes *how* code works today; **memos** and **Knowledge Transfer (KT) notes** capture *why* it looks that way:
- **Memos** record architectural decisions, trade-offs, and constraints (for example, why a shared theme uses generated copies rather than runtime imports, or why an upstream dependency is pinned). Without that context, an AI agent treats every messy workaround as accidental debt and tries to "clean up" something that exists for a hard business or compliance reason.
- **KT notes** capture the tribal knowledge you uncover while inheriting an old codebase—quirky build flags, fragile legacy files, or non-obvious state flows. Write it down once so neither you nor an agent has to rediscover it twice.

### 5. Verifiable Changelogs (`.ops/changelog/`)

In v1, I used a bare one-line Markdown table listing PR numbers. In practice, a table isn't nearly honest enough—especially when local verification and production deployment happen in separate steps.

Modern changelogs in `.ops/changelog/YYYY-MM-DD-<slug>.md` act as structured engineering receipts:
- **What changed** across which project.
- **How it was verified** (build command, test scope, browser width checks—never extrapolated).
- **Exact status**: separating *verified locally* from *committed/pushed* from *verified live*.
- **Submodule linkage**: when a child repository ships, its commit SHA is verified before updating the pinned submodule reference in the parent workspace.

---

## Scripts Over Agent Tool Loops

One insight from v1 aged remarkably well: **never burn agent reasoning and tool calls on deterministic checks.**

If you ask an AI agent for the Git status and local identity configuration across six repositories, it may spawn a loop of separate directory checks. Instead, small Node or shell scripts give an exact snapshot in one call:

```text
npm run status     → branch, short SHA, and dirty state across parent + all submodules
npm run identity   → enforces repository-local git user/email across every submodule
npm run check      → syntax validation + drift detection for shared cross-project assets
```

One script invocation replaces a dozen brittle commands, keeps output deterministic, and prevents subtle accidents like committing under the wrong email or leaving a detached submodule unnoticed.

---

## The Minimal Local Dashboard

I kept a local web dashboard, rebuilt cleanly in under ~150 lines of zero-dependency Node.js (`http`, `fs/promises`, `child_process`), served locally on `localhost:4310`:

- **Live Repo Status Panel:** Shows each registered project's branch, commit SHA, ahead/behind counts, and uncommitted changes via `git -C`.
- **Interactive Task Lists:** Renders every backlog from `.ops/todo/backlog/` with live checkboxes—toggling a task updates the underlying Markdown file using optimistic revision checks (`sha256`) so concurrent edits never silently overwrite each other.
- **Markdown Note Reader/Editor:** Quick inspection of `.ops/now.md`, memos, docs, and dated changelogs without fighting terminal pagers.
- **Strictly Local & Safe:** Bound to localhost with per-session CSRF token checks, workspace path containment (`realpath`), and **no shell execution or auto-publish endpoints**.

The rule is simple: the dashboard is a convenience lens over `.ops/`. If you never boot the server, every workflow still works 100% identically in your editor or terminal.

---

## Writing Rules for Agents (`AGENTS.md`)

In v1, I kept a `CLAUDE.md` mostly for prompt-routing rules. Today, a root `AGENTS.md` (alongside project-specific guides inside child repositories) defines hard operational guardrails for any agent working in the workspace:

1. **Read before touching:** Check `.ops/now.md`, `.ops/projects.json`, and the owning project's backlog and guide before editing.
2. **Scope Git strictly:** Always target child repositories explicitly (`git -C <path>`), never mutate sibling repos unexpectedly, and respect detached checkouts or branch conventions.
3. **Never confuse local builds with live deploys:** A parent commit only pins a child SHA—it never publishes child apps. Publish the child first, verify the live artifact, then record the reference in `.ops/`.
4. **Preserve existing work:** No destructive resets, force pushes, or unrequested cleanups.

Good operational structure makes every model and coding agent immediately sharper, regardless of which tool you open tomorrow.

---

## Setting Up Your Own (Start Small)

You don't need 1,500 lines of custom tooling or local LLMs to get the payoff. Start with four pieces in an afternoon:

1. Create a parent workspace folder above your active repositories.
2. Add `.ops/` with `now.md`, `todo/backlog/`, `memo/`, and `changelog/`.
3. Write a root `AGENTS.md` documenting workspace boundaries, Git conventions, and verification standards.
4. Add one small status script that prints branch and dirty state across every repository in one command.

Stop there until you actually feel friction. Add shared templates, drift checks, or a lightweight task viewer only when the day-to-day workflow genuinely asks for them.

---

## What Changed

**Before:** Open three IDEs, hunt through Notion, cross-reference chat threads to remember what was left half-finished, and waste the opening chunk of every AI session re-explaining how your repositories fit together.

**After:** One shared `.ops/` brain above isolated repositories. Plain Markdown, zero lock-in, deterministic status scripts, and honest records linking what was built, what was tested, and what actually shipped.

If you manage more than two repositories solo—or coordinate humans and coding agents across separate codebases—putting a quiet operational layer above them changes how every work session starts.
