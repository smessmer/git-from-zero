# Lesson 4: History Is a Graph

> **Module A — Foundations** · Lesson 4 of 12 · ~40 min
> Prerequisites: Lesson 3 (Your First Commits)

## What you'll learn

- The parts inside every commit — and where the strange 40-character ID comes from
- Why history's true shape is a **DAG (directed acyclic graph)**, and what each of those three words means
- How `git log`'s flat list and the real commit graph are two views of the same thing
- What **HEAD** really points at, and why a "detached HEAD" message is nothing to panic about
- The everyday tools for exploring history: `git log --oneline --graph --all` and `git show`

## Anatomy of a commit

In Lesson 3 you made three commits and saw them stack up in `git log`. Now let's open one up. Remember the key definition: a **commit** is a *snapshot* of the whole project — like a save point in a video game. But a commit carries more than the snapshot. Run `git log` in your playground and look at the newest entry:

```text
commit e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4 (HEAD -> main)
Author: Ada Notetaker <ada@example.com>
Date:   Mon Jul 6 10:21:07 2026 +0200

    capture: start trip plan
```

Every commit records exactly five things:

1. The **snapshot** — the full state of all tracked files at that moment (not shown in `git log`, but it's there).
2. The **author** — the name and email you configured in Lesson 2.
3. The **date** it was made.
4. The **message** — your explanation of the change.
5. A **parent pointer** — the ID of the commit that came right before it. This one is invisible in normal `git log` output, but it's the star of this lesson.

And at the top: the commit's **ID**, that 40-character string. Let's demystify it.

### The ID is a fingerprint

The ID is a **hash**: a fingerprint of the commit's content, computed by an algorithm called **SHA-1**. Git feeds *everything in the commit* — snapshot, author, date, message, and the parent's ID — through SHA-1, and out comes 40 characters of **hexadecimal** (the sixteen "digits" 0–9 and a–f, which is why IDs look like `a1b2c3d...` with no letters past `f`).

Two consequences follow, and both matter:

- **Change anything, and the ID changes completely.** Fix one letter in the message, and it's a different fingerprint — effectively a different commit. That's why your IDs never match the ones printed in this course: your author name and dates are different, so your fingerprints are too.
- **The parent's ID is part of the fingerprint.** So each commit's ID silently vouches for its entire past. If anyone tampered with an old commit, every ID after it would change. History can't be quietly edited — a property you'll meet again in Lesson 9.

Nobody types 40 characters. **Git accepts any prefix that's unambiguous** (4 characters minimum), and its own short form — the first 7 characters, like `e5f6a7b` in `git log --oneline` — is almost always enough. This course writes short fake IDs like `a1b2c3d` throughout.

### The parent pointer makes a chain

The fifth ingredient — the parent pointer — is what turns loose snapshots into *history*. Each commit points to the one before it. Your playground's three commits look like this:

```mermaid
flowchart LR
  C3((e5f6a7b)) -->|parent| C2((c3d4e5f)) -->|parent| C1((a1b2c3d))
```

*Each commit points back to its parent — that chain is your history. Newest on the left, just like `git log` prints newest first.*

Note the arrow direction: **commits point backward in time**, from child to parent. New commits know their past; old commits know nothing about their future. The very first commit (`a1b2c3d` here) has no parent at all — git calls it the **root commit**, and you saw `git commit` announce that word in Lesson 3.

We'll call any commit you can reach by following parent arrows an **ancestor**. In the picture above, `a1b2c3d` is an ancestor of both other commits.

## From chain to graph: the DAG

A chain is fine while you work alone on one line of history. But git was built for histories that *split* and *rejoin*. In Lesson 5 you'll create **branches** (separate lines of work), and in Lesson 6 you'll **merge** them back together — and a merge produces a commit with **two parents**: one from each line being combined.

The moment one commit has two parents, history is no longer a chain. Its true shape is a **DAG — a directed acyclic graph**. That sounds like heavy math, but each word is simple:

- **Graph** — the mathematician's word for a picture of dots connected by lines. Nothing to do with charts and axes. Here, the dots are commits.
- **Directed** — every connection is an arrow with a direction: from child to parent, pointing backward in time.
- **Acyclic** — following the arrows, you can never loop back to where you started. **A commit can never be its own ancestor.** No time loops; history only ever points to the past.

Here's a small history with a merge — the kind your second brain grows every time you merge one of Claude's pull requests with GitHub's default merge button. (Your playground doesn't have a merge yet; you'll build one yourself in Lesson 6. For now, just study the shape.)

```mermaid
flowchart LR
  M((5e6f7a8)) -->|parent 1| D((4d5e6f7))
  M -->|parent 2| C((3c4d5e6))
  D -->|parent| B((2b3c4d5))
  C -->|parent| B
  B -->|parent| A((1a2b3c4))
```

*The commit graph with a merge: commit `5e6f7a8` has TWO parents, because it combines two lines of work. Arrows point from each commit to its parent(s) — backward in time.*

Read it right to left: after `2b3c4d5`, history split. One line added a packing list (`3c4d5e6`); the other summarized a book idea (`4d5e6f7`). The merge commit `5e6f7a8` joined them — so it points to both.

Here's the same history drawn as a git-style diagram, with the branch shown as a second lane:

```mermaid
gitGraph
  commit id: "1a2b3c4"
  commit id: "2b3c4d5"
  branch add-packing-list
  checkout add-packing-list
  commit id: "3c4d5e6"
  checkout main
  commit id: "4d5e6f7"
  merge add-packing-list id: "5e6f7a8"
```

*The same five commits: work split onto a branch named `add-packing-list` and merged back into `main`. Time flows left to right here — same graph, drawn forward instead of backward.*

Keep this picture in your head. **"The commit graph" and "the DAG" both mean this: dots (commits) and arrows (parent pointers).** Lessons 5, 6, and 9 all build directly on it.

## Two views of the same history

Here's something that confuses almost every beginner: `git log` shows a *list*, but you now know history is a *graph*. Which is right?

Both. **The list is a flattened view of the graph.** For the five-commit history above, plain `git log --oneline` prints:

```text
5e6f7a8 (HEAD -> main) Merge branch 'add-packing-list'
4d5e6f7 distill: summarize book idea
3c4d5e6 capture: add packing list
2b3c4d5 organize: file recipe into resources
1a2b3c4 capture: add book idea note
```

Newest first, one straight column — the fork and rejoin are invisible. `3c4d5e6` and `4d5e6f7` sit next to each other in the list even though they happened on *different lines of work* and neither is an ancestor of the other. The list can't show that.

Add `--graph`, and git draws the true shape with text characters:

```text
*   5e6f7a8 (HEAD -> main) Merge branch 'add-packing-list'
|\
| * 3c4d5e6 capture: add packing list
* | 4d5e6f7 distill: summarize book idea
|/
* 2b3c4d5 organize: file recipe into resources
* 1a2b3c4 capture: add book idea note
```

Each `*` is a commit; the lines trace parent pointers; `|\` and `|/` are the split and the join, rotated vertically. It's exactly the DAG from the diagrams above, drawn in your terminal. **When history is linear, list and graph look the same; the moment branches enter your life (next lesson!), `--graph` starts earning its keep.**

## HEAD: the "you are here" marker

You've been seeing `(HEAD -> main)` in `git log` since Lesson 3. Time to pin it down.

**HEAD is the "you are here" marker** — it marks the commit your working directory is currently based on, and the commit that will become the *parent* of your next commit. But here's the subtle part: **HEAD normally doesn't point at a commit directly. It points at a branch name, which points at a commit.**

```text
HEAD                 the "you are here" marker
  |
  v
main                 a branch name
  |
  v
e5f6a7b              the commit main points at
```

That's literally what `HEAD -> main` in your log output means: HEAD is attached to `main`, and `main` currently sits on commit `e5f6a7b`. A **branch** is a *movable sticky note* pointing at one commit — Lesson 5 is entirely about them. For now, just know that `main` is such a sticky note on your newest commit, and committing moves the sticky note forward. HEAD tags along, because it's attached to `main`.

### A calm preview of "detached HEAD"

Git also lets you point HEAD *directly* at a commit — no branch in between. This happens when you visit an old commit to look around, and git calls it a **detached HEAD**:

```text
Normal (attached)          Detached
-----------------          --------
HEAD                       HEAD
  |                          |
  v                          v
main                       a1b2c3d    (an old commit, directly)
  |
  v
e5f6a7b
```

You'll try this on purpose in the exercise, and someday you'll land in it by accident — so hear this now: **"detached HEAD" is a location, not an error.** Nothing is broken, no work is lost; you've just parked "you are here" on an old snapshot instead of on a branch. `git switch main` (or `git switch -`, which means "back to where I was") reattaches HEAD and brings you home. One caution while you're there: **look, don't build.** If you commit while detached, no branch moves forward with you — so the moment you switch away, nothing points at that new commit anymore and it silently drops out of `git log` (rescuable, but only with Lesson 10's safety net). Sightseeing is completely safe; committing is the one thing to save for when HEAD is back on a branch.

## Exploring the graph

Three tools turn you from someone who *has* history into someone who *reads* it.

**1. `git log --oneline --graph --all`** — your history dashboard. You know `--oneline` and now `--graph`; the new flag `--all` means "show *every* branch's history, not just the line I'm standing on." Your playground has only `main` today, so `--all` changes nothing yet — but type it anyway until it's muscle memory. From Lesson 5 on, it's how you'll see all your parallel lines of work at once.

**2. `git show <commit>`** — the microscope. Give it any commit ID (or `HEAD`) and it prints that one commit's full details *plus* the changes it introduced compared to its parent:

```bash
git show e5f6a7b
```

One thing to keep straight: `git show` displays a diff, but remember from Lesson 3 that **git stores snapshots, not diffs**. Git *computes* the diff on the spot by comparing the commit's snapshot with its parent's snapshot. Same green-`+` / red-`-` reading skills as `git diff`.

**3. GitHub's commits view** — the same graph, in the browser. On your repo's page on github.com, look above the file list on the right for a small clock icon with the number of commits (something like "42 Commits"). Click it: that's `git log`, rendered as a web page. Click any single commit: that's `git show` — message, author, date, the full ID with a copy button, and the diff. (GitHub can also draw the graph itself under **Insights → Network**, but it's tucked away and easy to forget. The commits view is the daily driver.)

## The commands

| Command | What it does |
|---------|--------------|
| `git log --oneline --graph` | Compact history with the graph shape drawn in text |
| `git log --oneline --graph --all` | Same, but shows every branch, not just the current one |
| `git show <commit>` | Full details of one commit, plus the changes it introduced |
| `git show HEAD` | Same, for the commit you're currently on |
| `git switch --detach <commit>` | Moves HEAD directly onto an old commit to look around (detached HEAD) |
| `git switch main` | Reattaches HEAD to the `main` branch — takes you home |
| `git switch -` | Switches back to wherever you were before |

## Try it

**Where you should be:** in the `~/git-playground` repo, with the three commits from Lesson 3. If you deleted it, rebuild it with:

```bash
mkdir -p ~/git-playground/inbox ~/git-playground/projects/trip
cd ~/git-playground
git init
printf '# Idea: learn git properly\n\nTrack my notes with real version control.\n' > inbox/idea.md
git add inbox/idea.md
git commit -m "capture: add first idea note"
printf 'Next step: practice add, commit, and log daily.\n' >> inbox/idea.md
git add inbox/idea.md
git commit -m "capture: note next git practice step"
printf '# Trip plan\n\n- Book train tickets\n- Reserve hotel\n' > projects/trip/plan.md
git add projects/trip/plan.md
git commit -m "capture: start trip plan"
```

Everything below happens in the playground, except step 5, which only *looks at* your real second brain on GitHub — reading is completely safe.

1. Draw your first graph:

   ```bash
   cd ~/git-playground
   git log --oneline --graph
   ```

   ```text
   * e5f6a7b (HEAD -> main) capture: start trip plan
   * c3d4e5f capture: note next git practice step
   * a1b2c3d capture: add first idea note
   ```

   A single straight column of `*`s — a linear chain, so the graph is a flagpole. (Your IDs will differ from these; that's the fingerprint at work.) Try it with `--all` too and confirm the output is identical for now.

2. Look at the full anatomy of the newest commit:

   ```bash
   git log
   ```

   ```text
   commit e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4 (HEAD -> main)
   Author: Ada Notetaker <ada@example.com>
   Date:   Mon Jul 6 10:21:07 2026 +0200

       capture: start trip plan
   ...
   ```

   Find all the parts on the newest entry: the 40-character ID, the author, the date, the message, and `HEAD -> main` — HEAD attached to `main`, `main` sitting on this commit. (Press `q` to quit if git opens the log in a scrolling pager.)

3. Put the newest commit under the microscope:

   ```bash
   git show HEAD
   ```

   ```text
   commit e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4 (HEAD -> main)
   Author: Ada Notetaker <ada@example.com>
   Date:   Mon Jul 6 10:21:07 2026 +0200

       capture: start trip plan

   diff --git a/projects/trip/plan.md b/projects/trip/plan.md
   new file mode 100644
   index 0000000..8d3f2c1
   --- /dev/null
   +++ b/projects/trip/plan.md
   @@ -0,0 +1,4 @@
   +# Trip plan
   +
   +- Book train tickets
   +- Reserve hotel
   ```

   The header you know from `git log`, then the diff against the parent: this commit introduced the trip plan file, so every line is a green `+`.

4. Now inspect the *root* commit. Run `git log --oneline`, copy the ID on the **bottom** line (yours, not this course's `a1b2c3d`), and feed it to `git show`:

   ```bash
   git show a1b2c3d
   ```

   ```text
   commit a1b2c3d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3
   Author: Ada Notetaker <ada@example.com>
   Date:   Mon Jul 6 09:41:05 2026 +0200

       capture: add first idea note

   diff --git a/inbox/idea.md b/inbox/idea.md
   new file mode 100644
   index 0000000..4f8f2a1
   --- /dev/null
   +++ b/inbox/idea.md
   @@ -0,0 +1,3 @@
   +# Idea: learn git properly
   +
   +Track my notes with real version control.
   ```

   You typed only 7 characters and git found the commit — any unambiguous prefix works. This is the root commit: no parent, so the "diff against the parent" is simply "everything appeared."

5. **(Read-only, safe.)** Open your real second-brain repo on github.com. Click the commit count (the small clock icon above the file list) to open the commits view — the same list as `git log`, including commits Claude made through pull requests. Click any commit and match up what you see with step 3: message, author, date, the full ID with a copy button, and the diff. You're only looking; nothing here changes your repo.

**Checkpoint:** `git log --oneline --graph` shows three commits in one straight column with `(HEAD -> main)` on the top line, and `git show HEAD` prints the trip-plan commit followed by an all-green diff.

### Optional stretch: a detached-HEAD field trip

> **Calm note before you start:** this detour cannot hurt your work. All three commits stay safely in the repo the whole time — you're only moving the "you are here" marker to an old snapshot and back. One rule for today: just sightsee, don't commit while detached (remember why: a commit made here has no branch to keep track of it).

6. Travel to your root commit (use *your* ID from step 4):

   ```bash
   git switch --detach a1b2c3d
   ```

   ```text
   HEAD is now at a1b2c3d capture: add first idea note
   ```

7. Look around — you're standing in the past:

   ```bash
   ls
   cat inbox/idea.md
   git status
   ```

   ```text
   inbox
   ```

   ```text
   # Idea: learn git properly

   Track my notes with real version control.
   ```

   ```text
   HEAD detached at a1b2c3d
   nothing to commit, working tree clean
   ```

   The `projects` folder is *gone* from disk, and `idea.md` has lost its "Next step" line — because neither existed in this snapshot. Your working directory now shows the project exactly as it was at the root commit. And `git status` states your location plainly: `HEAD detached at a1b2c3d`. Not an error — a place.

8. Come home:

   ```bash
   git switch main
   ls
   ```

   ```text
   Previous HEAD position was a1b2c3d capture: add first idea note
   Switched to branch 'main'
   ```

   ```text
   inbox  projects
   ```

   HEAD is reattached to `main`, and your files are back to their newest state. Time travel, round trip, zero damage.

**Checkpoint:** `git status` begins with `On branch main`, and `ls` shows both `inbox` and `projects` again.

## Common pitfalls

- **Thinking `git show`'s diff means commits store diffs.** They don't — a commit is a full snapshot, and git computes the diff against the parent when you ask. This distinction will save you real confusion in Lessons 6 and 9.
- **Panicking at "detached HEAD."** It's a location, not an error. Nothing is broken and nothing is lost. Breathe, then `git switch main` (or `git switch -`) to reattach.
- **Reading the arrows the wrong way.** Commits point *backward*: child → parent. Time flows opposite to the arrows, and `git log` prints newest first. When a diagram confuses you, first ask "which way do the arrows point here?"
- **Typing all 40 characters of an ID** (or worse, retyping them wrong). Copy-paste, or just use the first 7 characters — any unambiguous prefix works.
- **Expecting your IDs to match a tutorial's.** IDs are fingerprints of content *plus* author, date, and parent — so everyone's differ. Compare messages and shapes, never raw IDs.

## Recap

- A commit holds five things: **snapshot, author, date, message, and parent pointer(s)** — plus an ID that is a **SHA-1 fingerprint** of all of it.
- Parent pointers chain commits together, and because merges have **two parents**, the true shape of history is the **commit graph — a DAG**: directed (arrows point child → parent, backward in time), acyclic (no commit can be its own ancestor), graph (dots and arrows).
- **`git log` is a flattened view of the graph**; `--graph` draws the real shape, and `--all` includes every branch.
- **HEAD is the "you are here" marker**, normally attached to a branch name (like `main`) which in turn points at a commit.
- A **detached HEAD** just means HEAD points at a commit directly — a location, not an error; `git switch main` brings you home.
- `git show <commit>` is your microscope for a single commit; GitHub's commits view is the same information in the browser.

## Check yourself

1. Besides the snapshot itself, what four things does every commit record?

   <details><summary>Answer</summary>
   The author (name and email), the date, the message, and a pointer to its parent commit (or parents, for a merge; the root commit has none). The commit's ID is then computed as a SHA-1 fingerprint of all of this content together.
   </details>

2. In the commit graph, which way do the arrows point — and which kind of commit has two of them going out?

   <details><summary>Answer</summary>
   Arrows point from child to parent — backward in time. A merge commit has two outgoing arrows, because it combines two lines of work and records both as parents.
   </details>

3. What do the three words in "directed acyclic graph" each mean for git history?

   <details><summary>Answer</summary>
   <em>Graph</em>: dots (commits) connected by arrows (parent pointers). <em>Directed</em>: every arrow has a direction, from child to parent. <em>Acyclic</em>: following arrows can never loop back to the start — a commit can never be its own ancestor.
   </details>

4. What does HEAD normally point at — a commit or a branch? And what changes in a "detached HEAD" state?

   <details><summary>Answer</summary>
   Normally HEAD points at a branch name (like <code>main</code>), which itself points at a commit — that's the <code>HEAD -> main</code> you see in <code>git log</code>. In a detached HEAD state, HEAD points directly at a commit with no branch in between. It's a location, not an error.
   </details>

5. You ran `git switch --detach a1b2c3d` to peek at an old snapshot and now feel lost. What single command gets you home, and was anything harmed?

   <details><summary>Answer</summary>
   <code>git switch main</code> (or <code>git switch -</code>) reattaches HEAD to your branch and restores your newest files. Nothing was harmed — visiting old commits only moves the "you are here" marker; all commits stayed in the repository the whole time.
   </details>

**Next:** [Lesson 5 — Branches and Tags](05-branches-and-tags.md)
