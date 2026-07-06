# Lesson 1: What Are Git and GitHub?

> **Module A — Foundations** · Lesson 1 of 12 · ~30 min
> Prerequisites: none — though if the terminal is brand new to you, [Lesson 0 — Terminal Basics](00-terminal-basics.md) is a gentle primer (you'll need it from Lesson 2 on)

## What you'll learn

- Why "tracking changes over time" is a real problem worth solving — even for a folder of notes
- What **version control** is, and what **git** actually does
- What **GitHub** is, and why **Git ≠ GitHub**
- What a **repository** is and where its history physically lives
- What really happens when you ask claude.ai to change a note and then click **Merge**

## The problem git solves

You already know this problem, even if you've never named it. It looks like this:

```
notes.md
notes-final.md
notes-final-v2.md
notes-final-v2-REALLY-final.md
notes-final-v2-REALLY-final-USE-THIS-ONE.md
```

Copies of copies, made out of fear. Fear of losing the old version, fear of breaking the current one, fear of not remembering what changed. **The file names are doing the job of a history — badly.**

You run a "second brain": a folder of Markdown notes, organized into `0-inbox/`, `1-projects/`, `2-areas/`, `3-resources/`, and `4-archives/`. Notes get edited, moved, renamed, and archived constantly. Questions come up all the time:

- *What did this project note say last month?*
- *When did I move that recipe out of the inbox — and why?*
- *Claude changed something yesterday. What exactly?*

**Version control** is the answer. A version control system is a tool that records **snapshots of a folder over time**, so you can see what changed, when it changed, why it changed — and go back to any earlier state whenever you want. No `-final-v2` file names required. It's just as useful for notes as it is for code.

With version control, the file-name mess above collapses into **one file with a history**:

```
notes.md                        ← the one and only current version

Its history (newest first):
  2026-07-04  "add packing list for the trip"
  2026-06-28  "rewrite the intro, shorter"
  2026-06-15  "first draft"
```

Every entry answers *what* changed, *when*, and *why* — and any of them can be brought back in seconds. That history is exactly what git can show you for any file in your second brain — it falls out automatically from the snapshots you record.

*"Isn't that just Dropbox?"* Not quite. Sync services like Dropbox or iCloud continuously copy your **latest state** somewhere else, and some keep automatic per-file versions. Version control is different in two ways: **snapshots are deliberate** — you choose the moment the whole folder is worth remembering — and **every snapshot carries a message** explaining why. A history of meaningful, labeled save points beats a stream of anonymous auto-saves when you're trying to answer "what changed and why."

## Git: the time machine on your computer

**Git** is the world's most popular version control system. Three things to know about it up front:

1. **Git is a tool that runs on YOUR computer.** It's a program you install, like a text editor. It was invented in 2005 by Linus Torvalds (the creator of Linux) — and that's all the history you need.
2. **Git works offline.** Recording snapshots, viewing history, going back in time — none of it needs the internet.
3. **Git tracks one folder at a time.** You tell git "watch this folder," and from then on it can record snapshots of everything inside it.

A folder whose history git tracks is called a **repository** (or **repo** for short). Your second brain is a repository. Here's the neat part: **the entire history lives in a hidden subfolder called `.git`, inside the repository itself.** The files you see are just the current state; the `.git` folder is the time machine sitting quietly next to them. (You'll peek inside one in Lesson 2 — look, don't touch.)

Each recorded snapshot is called a **commit**. A commit is a *snapshot* of the whole project — like a save point in a video game. It is **not** a list of changes and not a diff. Git can *show* you the differences between two snapshots (that's what a **diff** is — a comparison), but what it *stores* is full snapshots. Along with the snapshot, every commit records who made it, when, and a short message saying why.

The distinction matters, so here it is as a picture:

```
Commit 1 (snapshot)      Commit 2 (snapshot)      Diff (computed on demand)
+------------------+     +------------------+
| inbox/idea.md    |     | inbox/idea.md    |     idea.md:   unchanged
| trip/plan.md     |     | trip/plan.md *   |     plan.md:   + pack sunscreen
|                  |     | trip/packing.md  |     packing.md: new file
+------------------+     +------------------+
   the WHOLE folder         the WHOLE folder       git compares the two
   as it was then           as it was then         snapshots when you ask
```

*Each commit stores the whole folder; the diff is computed only when you ask for it.*

Each save point contains everything. The green-and-red "what changed" view you'll see later is git *comparing* two save points for you — it isn't what git keeps on disk.

Over time, your commits form a timeline:

```mermaid
gitGraph
    commit id: "first-note"
    commit id: "add-recipe"
    commit id: "fix-typo"
    commit id: "move-to-resources"
```

*Each commit is a full snapshot of your notes folder at one moment — a chain of save points you can always return to.*

Read it left to right: first you captured a note, then you added a recipe, then you fixed a typo, then you moved something into `3-resources/`. At any point in the future, git can show you exactly what your whole folder looked like at any of those save points — and what changed between them.

## GitHub: the meeting point in the cloud

**GitHub** is a website (github.com) that stores a copy of your repository on its servers and wraps it in collaboration features. On top of plain git, GitHub adds:

- **A web interface** — browse your files and their history from any browser, no tools installed.
- **Pull requests** — a structured way to propose a change, look at it, discuss it, and then apply it with a button (more on these in a moment; the full treatment is Lesson 8).
- **Issues** — a built-in to-do and discussion list attached to the repository.
- **An always-on copy** — GitHub's servers never sleep, so your repository is reachable from anywhere and backed up off your machine.

This is the single most common beginner confusion, so let's kill it now: **Git and GitHub are not the same thing.** Git is the engine, GitHub is one popular garage. Git is the tool that records history; GitHub is one place — a very popular place — to park a copy of a git repository online. Other garages exist (GitLab, Codeberg), and git works the same with all of them, or with none.

Here's the part that surprises people: **git is *distributed*.** When a repository is copied — the git word for this is **cloned** — the copy contains the *full* history, every commit ever made, not just the latest files. That means:

- GitHub's copy of your second brain is a complete repository.
- The copy you'll soon have on your laptop will be a complete repository too.
- **Neither one is "the master." They are equals that sync with each other.**

GitHub isn't special because it holds a better copy — it's special because it's the **agreed meeting point**: the copy that's always online, that every other copy syncs through.

## Where you fit in: you, Claude, and the Merge button

You already use git every day — you just haven't been the one typing the commands. Here's what actually happens when you ask claude.ai to change a note:

1. **You ask** — say, "add a packing list to my trip plan."
2. **Claude gets a copy of your repository** on its own machine (a clone, with full history).
3. **Claude edits the file** — for example `1-projects/trip-planning/itinerary.md` — and records the change as one or more commits.
4. **Claude packages those commits on a *branch*** — a separate line of work with a name like `claude/add-packing-list`, kept apart from your main line (which is always called `main`). Branches get their own lesson (Lesson 5); for now, think "a labeled side track."
5. **Claude pushes (uploads) the branch to GitHub and opens a pull request (PR)** — a GitHub page that says, in effect, *"Please merge this branch into `main` — here's exactly what would change."*
6. **You review and click Merge.** GitHub applies the change to `main` — on *GitHub's copy* of the repository.

Put next to the vocabulary from this lesson, your existing routine translates line by line:

| What happens in your routine | What git/GitHub calls it |
|------------------------------|--------------------------|
| Your notes folder on GitHub | A **repository** (GitHub's copy of it) |
| Claude gets its own working copy | A **clone** — full history included |
| Claude saves a change with a description | A **commit** — snapshot + message |
| Claude keeps its work on a side track | A **branch** (Lesson 5) |
| The "please merge this" page you review | A **pull request (PR)** (Lesson 8) |
| The button you click | **Merge** — applies the branch to `main` on GitHub |

So Claude's copy and GitHub's copy have been syncing all along. By the end of this course there will be a **third participant: the clone on your laptop.** You'll edit notes locally, commit, and sync with GitHub — and Claude's PRs will keep flowing in alongside your own work.

```mermaid
flowchart TD
    C["claude.ai - Claude's temporary copy"] -->|"pull request, you click Merge"| G["GitHub - the copy in the cloud"]
    G -->|"you download changes"| L["Your laptop - your own copy, coming in Lesson 2"]
    L -->|"you upload changes"| G
```

*GitHub is the meeting point: Claude sends changes in via pull requests, and your laptop will sync with it in both directions.*

One thing this picture explains immediately: after you click Merge, **only GitHub's copy has changed.** Your future laptop copy won't know about it until you sync — which is exactly what Lessons 2 and 7 will teach you to do.

## The commands

No commands to learn yet — this lesson is all ideas. If git is already installed on your computer, there's exactly one harmless command you can try:

| Command | What it does |
|---------|--------------|
| `git --version` | Prints the installed git version, proving git is there |

## Try it

This exercise is **entirely read-only** — you'll click around github.com and change nothing. You can't break anything by looking.

1. Open a web browser, go to **github.com**, sign in, and open your second-brain repository (your profile picture → **Your repositories** → click its name).

2. **Find the file list.** The repository's front page shows the folders and files at the top level — you should recognize `0-inbox/`, `1-projects/`, `2-areas/`, `3-resources/`, `4-archives/`. This is the *current* state of GitHub's copy. Notice that next to each file and folder, GitHub shows the message of the last commit that touched it.

3. **Find the history.** Above the file list, on the right, there's a link with a little clock-arrow icon showing something like **"128 Commits"**. Click it. This is the full list of snapshots, newest first — every change ever made to your notes, each with a message, an author, and a date. Some authors will be Claude; any merges you clicked are in here too.

4. **Open one commit to see its diff.** Click any commit's title. GitHub shows the *diff*: the comparison between this snapshot and the one before it. Lines that were added are **green with a `+`**; lines that were removed are **red with a `-`**. Remember: git *stores* the snapshots and *computes* this comparison for display.

5. **Find a pull request Claude made.** Click the **Pull requests** tab at the top of the repository, then click **Closed** (merged PRs count as closed). Open one. Look at three things: the title and conversation; the branch names near the top (something like `claude/...` wanting to merge into `main`); and the **Files changed** tab, which shows the same green/red diff view. This page is the "please merge this" request from step 5 of the workflow above — and the purple **Merged** badge is the moment you clicked the button.

6. *(Optional, only if you have a terminal handy — full setup is Lesson 2.)* Open a terminal — the app where you type text commands (Terminal on macOS and most Linux systems) — and type:

   ```bash
   git --version
   ```

   If git is installed you'll see something like:

   ```text
   git version 2.43.0
   ```

   Any version 2.40 or newer is great. If instead you get "command not found," that's completely fine — installing git is the first thing Lesson 2 does.

**Checkpoint:** You found the file list, opened the commit history, viewed one commit's green/red diff, and opened a closed pull request made by Claude. If you can point at a PR and say "this is a branch of commits that got merged into `main` on GitHub's copy," you've got everything this lesson wanted to teach you.

## Common pitfalls

- **Confusing git with GitHub.** Git is the engine, GitHub is one popular garage. Git works entirely on your computer, offline; GitHub is a website that hosts a copy of a repository. You could use git forever without GitHub — it would just be lonely.
- **Thinking a commit is a diff.** A commit is a *snapshot* of the whole project — like a save point in a video game. Git shows diffs *between* snapshots when you ask, but it stores snapshots.
- **Thinking GitHub holds "the real repo" and everything else is a lesser mirror.** Every clone has the full history. GitHub's copy is the agreed meeting point, not the boss.
- **Thinking git is only for programmers.** Git tracks folders of files. A folder of Markdown notes is a perfect fit — your second brain has been living happily in git this whole time.
- **Being afraid to click around on GitHub.** Browsing files, commits, and closed PRs is read-only. The only buttons that change anything are clearly labeled (like **Merge**), and even those are recoverable — that's rather the point of version control.

## Recap

- **Version control** records snapshots of a folder over time — what changed, when, why — and lets you go back. It beats `notes-final-v2-REALLY-final.md` at its own game.
- **Git** is the version control tool. It runs on your computer, works offline, and stores a repository's entire history in a hidden `.git` folder inside it.
- A **commit** is a snapshot of the whole project — a save point — plus a message, an author, and a date.
- **GitHub** is a website hosting a copy of your repository and adding collaboration features like pull requests. **Git ≠ GitHub.**
- Git is **distributed**: every clone contains the full history. GitHub's copy, Claude's copy, and (soon) your laptop's copy are equals that sync, with GitHub as the meeting point.
- When Claude changes a note: commits on a branch → pull request on GitHub → you click **Merge** → GitHub's `main` is updated. Your laptop joins this dance in Lesson 2.

## Check yourself

**1. Your friend says "I put my notes on git." What's the more precise thing they probably mean?**

<details><summary>Answer</summary>

They probably mean they put their notes on *GitHub* (or a similar hosting website). Git itself is a tool that runs on your own computer — there's no "on git" to put things. The precise version: they made their notes folder a git *repository* and pushed a copy of it to GitHub.

</details>

**2. Is a commit a list of changes or a snapshot? And where does a repository's history physically live?**

<details><summary>Answer</summary>

A commit is a **snapshot** of the whole project — like a save point in a video game — never a list of changes. Git computes and displays diffs between snapshots on demand, but stores snapshots. The history lives in the hidden `.git` subfolder inside the repository itself.

</details>

**3. You click Merge on one of Claude's pull requests. Which copies of your repository have changed at that moment?**

<details><summary>Answer</summary>

Only **GitHub's copy**. The Merge button updates `main` on GitHub. Your laptop's clone (once you have one) knows nothing about it until you sync, and Claude starts each session with a fresh copy anyway. That's why syncing — Lessons 2 and 7 — matters.

</details>

**4. You're on a plane with no Wi-Fi. Can you still record commits and browse your notes' history with git?**

<details><summary>Answer</summary>

Yes. Git runs entirely on your computer and works offline — committing, viewing history, going back in time all work without internet. You only need a connection to *sync* with GitHub, which can wait until you land.

</details>

**5. What does it mean that git is "distributed"?**

<details><summary>Answer</summary>

Every clone of a repository contains the **full history** — every commit ever made — not just the latest files. So GitHub's copy, Claude's copy, and your laptop's copy are complete, equal repositories that sync with each other. GitHub is simply the agreed meeting point because it's always online.

</details>

**Next:** [Lesson 2 — Setup and Your First Clone](02-setup-and-first-clone.md)
