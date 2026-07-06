# Lesson 5: Branches and Tags

> **Module B — Branching & Merging** · Lesson 5 of 12 · ~40 min
> Prerequisites: Lesson 4 (History Is a Graph)

## What you'll learn

- Why branches exist — and why Claude creates one every single time it opens a pull request for you
- What a branch *really* is (hint: it's tiny, and nothing gets copied)
- How to create, switch between, list, and delete branches with `git switch` and `git branch`
- Why the files on your disk change when you switch branches — and how git protects unsaved work
- How to mark a moment in history permanently with a **tag**
- How to move or rename files so git keeps their history (`git mv`)

## Why branches? Claude uses one for every PR

Imagine you want to try a big reorganization of your notes: rename half the files in `1-projects/`, move a few things to `3-resources/`. You're not sure you'll like the result. Without git, you'd probably copy the whole folder to `notes-backup-2/` first — the exact mess from Lesson 1 that we're trying to escape.

**A branch lets you try something without disturbing `main`.** You work on a separate line of history, commit as much as you like, and `main` stays exactly where it was. If the experiment works, you merge it in (Lesson 6). If it doesn't, you throw the branch away and `main` never knew.

This is not an exotic power feature — **you benefit from branches every time you talk to claude.ai.** When you ask Claude to change a note, it never commits straight to `main`. It creates a branch with a name like `claude/add-recipe-xyz`, commits its edits there, and opens a pull request. Your `main` is untouched until *you* click Merge. By the end of this lesson, you'll be able to do the same thing by hand.

So what is this thing? Here is the definition to tattoo on your brain:

> A **branch** is a *movable sticky note* pointing at one commit; committing moves the sticky note forward. It is NOT a separate copy of the folder.

## A branch is a sticky note, not a copy

In Lesson 4 you saw that history is a **DAG (directed acyclic graph)**: commits pointing back at their parents. A branch adds almost nothing to that picture. **A branch is just a name attached to one commit ID** — inside `.git`, it's literally a 41-byte file containing a single commit hash. Creating a branch is instant and free, whether your repo has 3 commits or 300,000.

You already know the branch you've been using all along: `main`. And you know **HEAD**, the "you are here" marker, which normally points at a branch name. Put together, here's what your playground looks like when you're partway through this lesson's exercise:

```
commits:    A <--- B <--- C <--- G        (arrows point child -> parent)
                          \
                           E <--- F

sticky notes:
    main            --> G
    try-reorganize  --> F
    HEAD            --> try-reorganize    (you are here)
```

*Two sticky notes on two different commits; HEAD tells you which sticky note you're standing on.*

**When you commit, only the sticky note under HEAD moves.** Standing on `try-reorganize` and committing creates a new commit whose parent is `F`, then slides the `try-reorganize` note onto it. `main` doesn't budge. That's the entire mechanism — there is no second copy of your notes folder anywhere.

Here's the same story as a commit graph, from the moment the branch is born to the moment the two lines have **diverged** (each has commits the other doesn't):

```mermaid
gitGraph
    commit id: "seed-notes"
    commit id: "add-plan"
    commit id: "edit-idea"
    branch try-reorganize
    checkout try-reorganize
    commit id: "move-idea"
    commit id: "rename-plan"
    checkout main
    commit id: "new-capture"
```

*After branching, each line of history grows independently — the fork in the graph is the divergence.*

One naming rule: branch names can use letters, digits, hyphens, and slashes (`try-reorganize`, `claude/add-recipe-xyz`), but **no spaces**.

## Creating, switching, and deleting branches

Four commands cover 95% of daily branch work:

- `git branch` — **list** your branches; the `*` marks the one HEAD is on.
- `git switch -c <name>` — **create** a new branch *and* switch to it (`-c` = create). The new branch starts as a sticky note on your current commit.
- `git switch <name>` — **switch** to a branch that already exists.
- `git branch -d <name>` — **delete** a branch you're done with.

(There's also plain `git branch <name>`, which creates a branch *without* switching to it — occasionally useful, rarely needed.)

### Switching changes the files on your disk

This is the part that surprises everyone, so let's be very clear. You have **one** working directory — the visible files in your folder. **When you switch branches, git rewrites your working directory to match the snapshot the target branch points at.** Files appear, disappear, and change contents right there on disk. Your editor's file list will visibly change.

Nothing is lost when this happens: every committed snapshot is stored safely in `.git`, and switching back restores it, byte for byte. You'll see this with your own eyes in the exercise — it's the "aha" moment of the lesson.

But what about changes you *haven't* committed yet? Two cases:

1. **No conflict:** if your uncommitted edits don't collide with the branch you're switching to, git simply carries them along. They follow you to the new branch, still uncommitted.
2. **Conflict:** if switching would overwrite your uncommitted work, **git refuses and nothing happens**:

```text
error: Your local changes to the following files would be overwritten by checkout:
	projects/trip/itinerary.md
Please commit your changes or stash them before you switch branches.
Aborting
```

That refusal is a safety rail, not a failure. Your options are exactly what it says: commit the changes, or *stash* them — a "put this in a drawer for a minute" command you'll meet properly in Lesson 10. (Don't be thrown by the word "checkout" in the message — it's the older name for switching, explained in the aside just below. The wording may vary slightly between git versions.)

### Deleting a branch deletes the sticky note, not the commits

When a branch has been merged and you're done with it, `git branch -d <name>` peels the sticky note off. The commits it pointed at are still in the graph, reachable from `main` — **you're deleting a name, not history.**

The safety check: if the branch has commits that *haven't* been merged into the branch you're standing on, `-d` refuses:

```text
error: the branch 'try-reorganize' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D try-reorganize'
```

The capital `-D` forces the deletion, abandoning those commits. It exists, and one day you'll want it for a genuinely failed experiment — but treat the `-d` refusal as information, not an obstacle. If git says "not fully merged," pause and make sure you truly don't want that work.

### A one-time aside: `git checkout`

Older tutorials, Stack Overflow answers, and colleagues will show you `git checkout` everywhere. It's the older command that did **two unrelated jobs** — switching branches (`git checkout main`) *and* discarding file changes (`git checkout -- file.md`). That double duty confused so many people that git 2.23 (2019) split it into `git switch` and `git restore`. `checkout` still works fine; when you see it in the wild, mentally translate it. **This course uses `switch` and `restore` from here on.**

### Moving files so history follows: `git mv`

While we're reorganizing notes, two small friends. `git mv <old> <new>` moves or renames a file **and stages the change** in one step, so `git status` shows a tidy `renamed:` line. Its sibling `git rm <file>` deletes a file and stages the deletion. (If you use plain `mv` or `rm` instead, git still copes — you'll just see a confusing "deleted + untracked" pair in `git status` until you `git add` both paths.)

## Tags: the sticky note that never moves

Sometimes you don't want a *line of work* — you want to bookmark a *moment*. That's a tag:

> A **tag** is the same sticky note but *glued down* — it never moves.

You attach it to a commit, and no matter how many commits come afterwards, the tag stays exactly where you put it. Software teams tag releases (`v1.0`, `v2.3.1`). For a notes repo, tags are perfect for moments like *"the state of my notes when I submitted the manuscript"* or *"before the great 2026 reorganize."*

The commands:

- `git tag <name>` — tag the current commit (a **lightweight** tag).
- `git tag -a <name> -m "message"` — an **annotated** tag, which also stores a message, who created it, and when.
- `git tag` — list all tags.

One sentence on the difference: a lightweight tag is a bare sticky note, an annotated tag is a sticky note with a written explanation on it — **use annotated (`-a -m`) for anything that matters.**

```mermaid
gitGraph
    commit id: "first-note"
    commit id: "add-plan"
    commit id: "trip-notes" tag: "before-cleanup"
    commit id: "new-capture"
```

*`main` moved on to `new-capture`, but the tag stays glued to `trip-notes` forever.*

**Tags don't move when you commit — that's the whole point.** If you ever want to look at the repo as it was at a tag, `git switch --detach <tagname>` takes you there in the detached-HEAD sightseeing mode you previewed in Lesson 4, and `git switch main` brings you home.

## The commands

| Command | What it does |
|---------|--------------|
| `git branch` | List local branches; `*` marks the one you're on |
| `git branch <name>` | Create a branch without switching to it |
| `git switch <name>` | Switch to an existing branch (rewrites working directory) |
| `git switch -c <name>` | Create a new branch and switch to it |
| `git branch -d <name>` | Delete a branch; refuses if it has unmerged commits |
| `git branch -D <name>` | Force-delete a branch, abandoning its commits — use with care |
| `git tag` | List all tags |
| `git tag <name>` | Put a lightweight tag on the current commit |
| `git tag -a <name> -m "message"` | Put an annotated tag (message, creator, date) on the current commit |
| `git mv <old> <new>` | Move/rename a file and stage the change |
| `git rm <file>` | Delete a file and stage the deletion |
| `git checkout <name>` | Older command for switching branches — prefer `git switch` |

## Try it

**Where you should be:** in the `~/git-playground` repo from Lessons 2–3, on `main`, with a clean `git status` and at least 3 commits containing `inbox/idea.md` and `projects/trip/plan.md`. If you deleted the playground, rebuild a close-enough version:

```bash
mkdir -p ~/git-playground && cd ~/git-playground && git init
mkdir -p inbox projects/trip
echo "Idea: a field guide to city birds" > inbox/idea.md
echo "Day 1: arrive, drop bags, walk the old town" > projects/trip/plan.md
git add . && git commit -m "capture: seed the playground"
```

(The `&&` glues commands together on one line: it runs the next command only if the previous one succeeded. These rebuild blocks use it so you can paste each line whole. Your commit messages and hashes will differ from the samples below — that's fine.)

1. **See where you are.**

   ```bash
   cd ~/git-playground
   git branch
   ```

   ```text
   * main
   ```

2. **Create the experiment branch and switch to it.**

   ```bash
   git switch -c try-reorganize
   ```

   ```text
   Switched to a new branch 'try-reorganize'
   ```

   Run `git branch` again — the `*` has moved.

3. **First commit on the branch: move a note with `git mv`.**

   ```bash
   mkdir resources
   git mv inbox/idea.md resources/book-idea.md
   git status
   ```

   ```text
   On branch try-reorganize
   Changes to be committed:
     (use "git restore --staged <file>..." to unstage)
   	renamed:    inbox/idea.md -> resources/book-idea.md
   ```

   Notice `git mv` already staged the rename. Commit it:

   ```bash
   git commit -m "organize: move book idea to resources"
   ```

   ```text
   [try-reorganize a1b2c3d] organize: move book idea to resources
    1 file changed, 0 insertions(+), 0 deletions(-)
    rename inbox/idea.md => resources/book-idea.md (100%)
   ```

4. **Second commit on the branch: another rename.**

   ```bash
   git mv projects/trip/plan.md projects/trip/itinerary.md
   git commit -m "organize: rename trip plan to itinerary"
   ```

5. **The aha moment: switch back to `main` and watch your disk.** First look around:

   ```bash
   ls inbox resources
   ```

   ```text
   inbox:

   resources:
   book-idea.md
   ```

   Now switch and look again:

   ```bash
   git switch main
   ls inbox
   ```

   ```text
   Switched to branch 'main'
   idea.md
   ```

   The file is back in `inbox/`, and `resources/book-idea.md` is gone from disk. Nothing was lost — the renamed versions live safely in the snapshots on `try-reorganize`, inside `.git`. **Switching branches rewrites your working directory.** If that moment ever disorients you, the reflex from Lesson 2 applies: run `git status` —

   ```text
   On branch main
   nothing to commit, working tree clean
   ```

   — you're on `main`, everything matches `main`'s latest snapshot, and the "missing" file is just living on the other branch.

6. **Tag this moment on `main`.**

   ```bash
   git tag -a before-cleanup -m "Notes as they were before the reorganize experiment"
   git tag
   ```

   ```text
   before-cleanup
   ```

7. **Prove the tag stays glued: make a new commit on `main`.**

   ```bash
   echo "Idea: tag my notes before every big cleanup" > inbox/tagging-idea.md
   git add inbox/tagging-idea.md
   git commit -m "capture: tagging idea"
   git log --oneline -2
   ```

   ```text
   f6e5d4c (HEAD -> main) capture: tagging idea
   e5f6a7b (tag: before-cleanup) capture: seed the playground
   ```

   Read those decorations carefully: `main` (a movable sticky note) slid forward onto the new commit, while `before-cleanup` (glued down) stayed on the old one.

8. **Switch back to the experiment and take inventory.**

   ```bash
   git switch try-reorganize
   git branch
   git tag
   ```

   ```text
   Switched to branch 'try-reorganize'
     main
   * try-reorganize
   before-cleanup
   ```

   `ls` will show `resources/book-idea.md` and `projects/trip/itinerary.md` are back — the working directory now matches this branch's latest snapshot again.

9. **Look at the whole graph.**

   ```bash
   git log --oneline --graph --all
   ```

   ```text
   * f6e5d4c (main) capture: tagging idea
   | * b2c3d4e (HEAD -> try-reorganize) organize: rename trip plan to itinerary
   | * a1b2c3d organize: move book idea to resources
   |/
   * e5f6a7b (tag: before-cleanup) capture: seed the playground
   ```

   There's your fork: two lines of history growing from one shared commit, plus a tag marking the split point.

10. **(Optional) Feel the delete safety rail.** Try to delete the unmerged branch — from `main`, since git won't let you delete the branch you're standing on:

    ```bash
    git switch main
    git branch -d try-reorganize
    ```

    ```text
    error: the branch 'try-reorganize' is not fully merged
    hint: If you are sure you want to delete it, run 'git branch -D try-reorganize'
    ```

    **Don't force it** — switch back with `git switch try-reorganize`. You'll learn how to merge branches like this in Lesson 6; until you decide this experiment's fate, it can simply stay parked — branches are free.

**Checkpoint:** `git log --oneline --graph --all` shows two diverged lines — two commits on `try-reorganize`, one new commit on `main` — meeting at a shared ancestor tagged `before-cleanup`, and `git branch` lists both branches with `*` on `try-reorganize`.

## Common pitfalls

- **Committing on the wrong branch** because you forgot where you were. Make it a reflex: the first line of `git status` (and of `git branch`) always tells you. If it happens anyway, don't panic — Lesson 10 shows how to undo it safely; nothing is lost.
- **Expecting a branch to be a separate folder.** There is only ever one working directory. Branches are sticky notes in the graph; switching swaps which snapshot fills your one folder.
- **Reflexively reaching for `-D` when `-d` refuses.** The refusal means "this branch has work that isn't merged into the branch you're on." Read it as information first, force second (if ever).
- **Expecting a tag to move forward** as you keep committing. It won't — tags are glued down. If you want a moving pointer, you want a branch. Also, a heads-up for later: `git push` does *not* send tags to GitHub by default (Lesson 7 covers pushing).
- **Renaming files with plain `mv`** and then being confused when `git status` shows one file `deleted:` and another untracked. Either use `git mv`, or `git add` both old and new paths and git will figure out it was a rename.

## Recap

- A **branch** is a *movable sticky note* pointing at one commit — creating one is instant and copies nothing.
- Committing moves only the sticky note HEAD is standing on; every other branch and every tag stays put.
- `git switch -c <name>` creates and switches; `git switch <name>` moves between branches — and **rewrites the files on your disk** to match, refusing if it would destroy uncommitted work.
- `git branch -d` deletes the name, not the commits, and refuses if unmerged work would be abandoned (`-D` forces).
- A **tag** is a glued-down sticky note for marking moments (`git tag -a <name> -m "..."` for ones that matter).
- `git checkout` is the older command you'll see in tutorials; it's `switch` + `restore` in one — prefer the modern pair.

## Check yourself

1. You create a branch in a repo with 5,000 commits. What gets copied?

   <details><summary>Answer</summary>Nothing. A branch is just a tiny file containing one commit ID — a sticky note pointing at your current commit. Creating it is instant regardless of repo size.</details>

2. You're on `try-reorganize` and run `git commit`. Which of these move: `main`, `try-reorganize`, `HEAD`, the `before-cleanup` tag?

   <details><summary>Answer</summary>Only <code>try-reorganize</code> slides forward onto the new commit. HEAD comes along for the ride only because it points at <code>try-reorganize</code> — it keeps pointing at the same branch name. <code>main</code> stays put, and tags never move.</details>

3. After switching from `try-reorganize` to `main`, `resources/book-idea.md` vanished from your disk. Is it gone?

   <details><summary>Answer</summary>No. It lives in the snapshots committed on <code>try-reorganize</code>, stored inside <code>.git</code>. Switching back to that branch restores it exactly. Switching rewrites the working directory; it never deletes committed history.</details>

4. `git branch -d weekend-experiment` responds "not fully merged." What is git protecting, and what are your choices?

   <details><summary>Answer</summary>The branch points at commits that haven't been merged into your current branch — deleting the sticky note could abandon that work. You can merge the branch first (Lesson 6) and then <code>-d</code> succeeds, or use <code>git branch -D</code> if you're certain the work should be thrown away.</details>

5. In one sentence: branch vs. tag?

   <details><summary>Answer</summary>Both are sticky notes on a commit — a branch moves forward as you commit on it, while a tag is glued down and marks one moment forever.</details>

**Next:** [Lesson 6 — Merging and Merge Conflicts](06-merging-and-conflicts.md)
