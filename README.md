# Git From Zero — Course Overview

Welcome. This is a complete, self-paced git course for exactly one person:
**you, the owner of a "second brain" notes repository on GitHub.**
No programming background required, and no prior git knowledge assumed —
we define every term the first time it appears.

## Who this course is for

Here's your situation, and it's a great starting point:

- You keep your notes — a folder of Markdown files organized with the PARA
  method (`0-inbox/`, `1-projects/`, `2-areas/`, `3-resources/`,
  `4-archives/`) — in a **repository on GitHub**. A *repository* (or *repo*)
  is simply a folder whose change history is tracked; Lesson 1 unpacks this
  properly.
- You mostly work on it **through claude.ai**: you ask Claude to change some
  notes, Claude opens a **pull request** on GitHub, and you click **Merge**.
  It works, but it's a bit of a magic trick — you'd like to know what's
  actually happening.
- You now want to **also work locally**, on your own computer: edit notes in
  your favorite editor, save your changes properly, and sync with GitHub —
  without fear of breaking anything.

**By the end of this course, git will be a comfortable daily tool, not a
mystery.** You'll clone, commit, branch, merge, resolve conflicts, push and
pull, understand pull requests from the inside, do a basic rebase, and —
maybe most importantly — know how to fix your mistakes calmly.

## The big picture

This is the world you're moving into. Today, the claude.ai part of this
diagram already happens every time you talk to Claude. This course adds the
missing piece: your own laptop as a full participant.

```mermaid
flowchart LR
    C["claude.ai (Claude's temporary copy)"] -->|"opens a pull request; you click Merge"| G["GitHub (your second brain in the cloud)"]
    L["Your laptop (your local copy)"] -->|"git push (upload your changes)"| G
    G -->|"git pull (download new changes)"| L
```

*GitHub holds the shared copy; claude.ai proposes changes via pull requests,
and your laptop syncs with push and pull.*

A key idea you'll meet in Lesson 1: **all three of these are full copies of
your repository** — GitHub isn't the "real" one and the others mere shadows.
GitHub is just the agreed meeting point where everyone syncs up.

## The curriculum

Twelve lessons in five modules, plus an optional Lesson 0 for terminal
newcomers. Each builds on the previous one, so go in order.

| # | Lesson | Module | One-line description |
|---|--------|--------|----------------------|
| 0 | [Terminal Basics](00-terminal-basics.md) | Primer | Optional but recommended if the terminal is new to you: `pwd`, `ls`, `cd`, viewing and editing files, and the keys that make it all pleasant. |
| 1 | [What Are Git and GitHub?](01-what-is-git-and-github.md) | A — Foundations | What version control is, why git and GitHub are two different things, and what really happens when Claude opens a pull request. |
| 2 | [Setup and Your First Clone](02-setup-and-first-clone.md) | A — Foundations | Install git, do the one-time configuration, learn three terminal survival commands, and copy a repository to your machine. |
| 3 | [Your First Commits](03-your-first-commits.md) | A — Foundations | The working directory, the staging area, and taking your first snapshots — the heart of daily git. |
| 4 | [History Is a Graph](04-history-is-a-graph.md) | A — Foundations | What a commit really contains, how commits chain into a graph, and the "you are here" marker called HEAD. |
| 5 | [Branches and Tags](05-branches-and-tags.md) | B — Branching & Merging | Branches as movable sticky notes for trying things safely, and tags as labels that never move. |
| 6 | [Merging and Merge Conflicts](06-merging-and-conflicts.md) | B — Branching & Merging | Combining branches, fast-forward vs merge commits, and resolving a conflict without panic. |
| 7 | [Remotes — Syncing with GitHub](07-syncing-with-github.md) | C — GitHub & Syncing | What `origin` means, and the push / pull / fetch rhythm that keeps your laptop and GitHub in step. |
| 8 | [Pull Requests — the GitHub Workflow](08-pull-requests.md) | C — GitHub & Syncing | What a PR actually is, a full decode of Claude's workflow, making your own PR, and the three merge buttons. |
| 9 | [Rebasing — Rewriting History](09-rebasing.md) | D — Power Tools | Replaying commits for a tidy linear history — and the golden rule about never rewriting what you've shared. |
| 10 | [Fixing Mistakes](10-fixing-mistakes.md) | D — Power Tools | Undo recipes for every common mishap: amend, restore, stash, revert, reset, and the reflog safety net. |
| 11 | [Capstone — Daily Workflows](11-capstone-daily-workflows.md) | Capstone & Reference | No new concepts — seven ready-made playbooks for real life, from the morning sync to a full-on collision. |
| 12 | [Cheat Sheet and Glossary](12-cheatsheet-and-glossary.md) | Capstone & Reference | Every command and every term in one place, organized by situation. Keep it open while you work. |

What each module gives you:

- **Lesson 0 — Terminal Basics** (primer, optional): git lives in the
  terminal, so this teaches just enough terminal to be comfortable there —
  nothing more. Skip it if `cd` and `ls` are already old friends.
- **Module A — Foundations** (lessons 1–4): the mental model. What git and
  GitHub each are, getting set up, making commits, and seeing history as a
  graph. Everything else stands on these four.
- **Module B — Branching & Merging** (lessons 5–6): parallel lines of work.
  Branches, tags, merging, and your first (deliberately manufactured, totally
  safe) merge conflict.
- **Module C — GitHub & Syncing** (lessons 7–8): connecting your laptop to
  the cloud. Remotes, push/pull/fetch, and pull requests — including a full
  decode of what Claude does on your behalf.
- **Module D — Power Tools** (lessons 9–10): rebasing for tidy history, and
  a recipe book for undoing every common mistake.
- **Capstone & Reference** (lessons 11–12): daily-life playbooks that combine
  everything, plus the cheat sheet and glossary you'll keep forever.

## How to use this course

**Go in order.** Every lesson lists its prerequisite at the top, and the
chain matters — Lesson 6 will make no sense without Lesson 5's sticky notes.

**Budget about 30–45 minutes per lesson.** One lesson per sitting is a good
pace. Two or three per week and you're done in about a month.

**Do the exercises. Git is learned by fingers, not eyes.** Every lesson
includes a "Try it" section of exact commands and expected output, closing with a
**Checkpoint** that tells you how to confirm it worked. Reading about
`git commit` teaches you roughly nothing; typing it teaches you everything.

**You'll practice in a playground, not your real notes.** In Lesson 2 you'll
create a throwaway practice repository at `~/git-playground` (`~` is
terminal shorthand for your home folder) — a miniature
fake second brain with files like `inbox/idea.md`. All the risky-feeling
exercises (merges, conflicts, rebases, resets) happen *only* there. When a
step touches your real second-brain repo, it is explicitly read-only and
safe, and the lesson says so.

**Keep the [cheat sheet](12-cheatsheet-and-glossary.md) within reach.**
Lesson 12 is a reference, not a lesson — commands grouped by situation
("Start work", "Sync with GitHub", "Panic"), plus a glossary of every term.
It's useful from day one; bookmark it now.

If you get stuck mid-exercise: `git status` almost always tells you where
you are and what git expects next. That habit alone will carry you far.

## What the lessons look like

Every lesson follows the same shape, so you always know where you are:

1. **What you'll learn** — the goals, up front.
2. **Concept sections** — explanations with diagrams. Every lesson draws its
   pictures; git makes far more sense seen than described.
3. **The commands** — a table of exactly the commands introduced there.
4. **Try it** — the hands-on exercise, with expected output shown (sample
   commit IDs look like `a1b2c3d`; yours will differ, and that's fine).
5. **Common pitfalls** — the mistakes beginners actually make.
6. **Recap** and **Check yourself** — a summary and a short self-quiz with
   hidden answers.

Commands appear in `bash` code blocks you can copy line by line. Your main
line of work — what git calls a *branch*, properly introduced in Lesson 5 —
is always named `main` here, matching your real repo and GitHub's default.

## What this course deliberately skips

Git is a deep tool, and plenty of tutorials drown beginners in features
they'll never need. **This course covers everything a daily solo user of a
notes repository actually uses — and consciously skips the rest.**

Not covered: submodules, hooks, `git bisect`, worktrees, `git cherry-pick`
(Lesson 10 mentions it exists, nothing more), and git's internal storage
format beyond what's needed to understand commits and branches. None of
these are required for confident daily use, and every one of them is easier
to learn later *because* you'll have the foundations from this course. If
you finish all twelve lessons, you'll honestly know more practical git than
many working developers — and you'll know exactly where to look when you
someday need one of the skipped topics.

Ready? **Start here:**
[Lesson 1 — What Are Git and GitHub?](01-what-is-git-and-github.md) — or,
if you've never used a terminal before, warm up with
[Lesson 0 — Terminal Basics](00-terminal-basics.md) first.
