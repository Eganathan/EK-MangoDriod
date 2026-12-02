---
title: "Action Search: Turning the Search Bar Into a Shortcut to the Whole App"
date: 2026-11-26T23:48:00+05:30
draft: true
categories: ["Android", "Software Development", "AI"]
tags: ["Android", "Search", "On-Device AI", "ML Kit", "AICore", "Jetpack Compose", "UX", "Architecture"]
description: "How I turned an Android app's most-used search bar into a keyboard-free command launcher using a 22-language deterministic matcher, on-device EmbeddingGemma as a silent second layer, and strict privacy boundaries."
ShowToc: true
---

In any complex productivity app, features quietly pile up behind nested menus. Reaching something like your organization's templates or a specific workspace preference often means three or four deliberate taps: *Settings → Organization → Templates*. Nobody remembers where half of those rows live.

Meanwhile, there is one screen in the team-inbox Android app I work on that everyone already knows how to open without thinking: **Search**.

Instead of inventing a separate "command palette" UI and asking users to learn a new shortcut, I asked a simpler question: **what if the search box could navigate the entire app?**

Type `"create team"`, `"templates"`, `"dark mode"`, `"trash"`, or the name of one of your teams, and an action card appears right at the top—taking you there in a single tap. And if you phrase things differently—say `"add a colleague"` instead of `"Invite members"`—a second, optional on-device AI layer bridges the gap without sending a single character to the cloud.

Here is the design, the engineering trade-offs, and what actually broke along the way—along with an honest look at what is working today and what is still blocked.

---

## Two Layers: Deterministic for Everyone, On-Device AI as an Option

When adding AI to search, the temptation is to replace classic matching with embeddings everywhere. I deliberately went the other way: **build a rock-solid keyword layer that works on 100% of devices first, and treat semantic AI as an optional second layer.**

### Layer 1: Fast Keyword Matching (Zero AI, Works Everywhere)

Every typed query first runs against a local matcher covering roughly **65 built-in actions and destinations**—creating items, Settings and its sub-pages, mail folders, notifications, feedback, profile, and sign-out—alongside the user's own **teams, inboxes, tags, and saved views** (even ones hidden from the sidebar).

To make Layer 1 genuinely helpful across a global user base, it handles:

- **Dual-locale matching:** Searches the app's active language **and** English simultaneously, so users on localized builds can still search technical or familiar English terms.
- **Forgiving normalization:** Case-insensitive, accent-insensitive, prefix-aware, and tolerant of single-letter typos.
- **Non-Latin script awareness:** Treats space-less scripts (Chinese, Japanese) and complex Indic scripts carefully rather than splitting blindly on ASCII whitespace.

### Layer 2: On-Device Semantic Matching (Optional, Silent Fallback)

When the words don't match literally—for example, searching `"add a colleague"` when the screen is titled **"Invite members"**—Layer 2 steps in using **Google's ML Kit Embeddings API** (`EmbeddingGemma`) running locally through Android's **AICore**.

- **Fully private on-device:** Both the user's query and the action definitions are embedded on the phone. Nothing leaves the device, and no giant model weights are bundled inside the APK.
- **Strictly secondary:** Semantic matches never outrank an exact keyword match from Layer 1.
- **Silent degradation:** Layer 2 only executes when AI is enabled and AICore + the model are ready on the device. If anything fails or is unavailable, the failure is completely silent—the user simply sees Layer 1 results with zero error banners or broken states.

---

## Seven Architectural Decisions That Kept It Small and Safe

### 1. A Single Action Registry, Not Hard-Coded Screens

Instead of scattering search rules across fragments and ViewModels, every built-in action is registered as a declarative entry holding three things:
1. Its title (pointing directly to an existing string resource)
2. Its destination target
3. Who is allowed to use it

Because the titles reuse string resources already translated across **22 languages**, localization came nearly free, and the exact same registry can drive automated UI tests later.

### 2. Cards That Ask One Question

Sometimes a single keyword legitimately maps to multiple places. Searching `"templates"` could mean Team templates, Organization templates, or Personal templates.

Rather than bloating the screen with three near-identical result rows, the action card renders inline **disambiguation chips** (*Team / Organization / Personal* or *Shared / Personal*). Tap the scope you meant, and it launches immediately.

### 3. Respecting Real Permissions and Plan Boundaries

Search shortcuts must never become a backdoor around access control. Each registry entry delegates directly to the app's **existing** permission and plan-check logic—called as-is, never duplicated:

- Actions the caller cannot perform are hidden cleanly.
- Plan-gated features explain the plan limit rather than silently doing nothing.
- Personal actions require the personal-space plan.

### 4. Land Near, Not Guessing Wrong

What if a user searches `"team settings"`, and belongs to four teams? Guessing a team arbitrarily is worse than making them tap once.

Where a destination stands cleanly on its own (like *Organization Templates*), tapping opens that page directly. Where a destination depends on a choice the user hasn't made yet (like *which team*), the card drops them at the closest parent screen (*Settings → Team*) where the missing choice is one tap away.

### 5. Pressing Back Returns to Search

Navigating deep into Settings normally drops users on top of Settings' own internal back stack—meaning pressing Back forces them through Settings root and back to Home.

When launched from an Action Search card, I push the target Settings destination as a **standalone entry** on that stack. Pressing Back returns straight to Search with the typed query still sitting there, ready for a second pick.

### 6. Reusing the App's Own Launch Paths

Navigating to a folder, team, inbox, or tag from Search reuses the exact same launch path the home-screen widget already uses; opening feedback triggers the exact same flow as the Settings row. Reusing proven navigation pipes kept the new code isolated to its own small package (`registry`, `matcher`, `launcher`, `card UI`, `named targets`) with minimal hooks in Search and Settings.

### 7. Privacy-Preserving Analytics (And Skipping Voice Search)

Tuning an AI similarity threshold requires real telemetry—but logging what users type into a workspace inbox search box is unacceptable from a privacy standpoint.

The analytics intentionally avoid capturing typed words or customer team/tag names:
- **What gets recorded:** Whether action cards appeared, which built-in `action_id` was tapped (never dynamic team/tag names), zero-match counts, how close the AI's top similarity score was, and whether an offline state or plan limit blocked a launch.
- **Why the closeness score matters:** Logging the best candidate score gives me an empirical distribution in production to tune the semantic threshold without ever seeing a user's query.
- **What I skipped:** I deliberately omitted voice input inside Search due to the privacy trade-offs around system and cloud speech-recognition pipelines.

---

## What Went Wrong, and What It Taught Me

Shipping most of this in a focused working session didn't go smoothly from start to finish. Four real-world snags shaped the code and my assumptions:

### 1. Excluding a Build Dependency Created a Silent Runtime Crash

Google's embeddings dependency pulled in two coroutine-related modules that weren't available in the configured repositories. Excluding them got the build green—until runtime, when the AI layer crashed with a missing-class error caught silently and surfaced only as *"unavailable."*

My initial hunch was *"maybe AICore rejects builds not installed from the Play Store."* Checking the actual device logs immediately disproved that first-order guess and pointed straight to the missing classes. The permanent fix is a repository configuration decision, now tracked separately.

**Lesson:** Read the actual log before testing theories around distribution channels.

### 2. Always Check the Test Device Hardware First

The physical test phone sitting on the desk didn't have Android AICore installed at all. Regardless of my code, Layer 2 would have reported *"unavailable"* on that hardware.

**Lesson:** Verify device capability and system prerequisites before blaming application code.

### 3. Testing in English Hid an Indic Text-Splitting Bug

The Layer 1 text normalizer initially split strings in a way that severed several **Indic scripts at their vowel signs**. Everything looked flawless in English unit checks; the bug only surfaced the moment I ran the matcher against real localized strings across all 22 languages.

**Lesson:** Always run text normalization tests against actual multilingual strings, never just ASCII English.

### 4. Tightening Claims and Commit Discipline

Early drafts of my notes made claims that didn't hold up under scrutiny—for example, describing Layer 2 embeddings as making search *"much faster"* or implying Layer 1 *"would miss matches."* In reality, the on-device AI layer trades a bit of compute for **semantic accuracy on differently worded queries**, not speed. Even an early commit message accidentally overstated what was in that specific commit and had to be corrected before pushing.

---

## Current Status (Honest Snapshot)

To be completely transparent about where this stands today:

- **Built and committed:** Layer 1 keyword matching (with dual-locale, typo, CJK, and Indic support), the ~65-action registry, chip disambiguation UI with spring transitions (replacing an abrupt fixed-time animation), permission checks, launch routing, and privacy-safe analytics.
- **Built, not yet running:** Layer 2 semantic matching via ML Kit `EmbeddingGemma` / AICore (currently blocked on resolving the repository dependency, and targeted initially at testers with an AI-preview Google account rather than general customers).
- **Still pending:**
  - Full end-to-end device verification across phone, tablet, and foldable layouts.
  - Testing across all 22 languages on real devices, plus native-speaker review for a couple of rough strings (a machine-translated *"Shared"* label, a feedback synonyms string, and a Simplified/Traditional mix in the Chinese translation).

---

## Takeaways

If you are thinking about adding smart shortcuts or on-device AI to an existing mobile app:

1. **Meet users where they already are.** Turning the search box into an action launcher beats asking users to adopt a new gesture or shortcut UI—and reusing the app's own permissions keeps it safe.
2. **Ship the deterministic version for everyone first.** Treat AI as a strictly optional second layer that enriches phrasing mismatches and degrades silently when unavailable.
3. **Reuse existing strings and deep-link pipes.** One registry wired to existing translations and widget launchers keeps the implementation remarkably small.
