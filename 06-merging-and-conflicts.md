# Lesson 6: Merging and Merge Conflicts

> **Module B — Branching & Merging** · Lesson 6 of 12 · ~45 min
> Prerequisites: Lesson 5 (Branches and Tags)

## What you'll learn

- What **merging** is: how git combines the work from two branches
- The easy case — the **fast-forward** merge, where no new commit is needed
- The general case — the **three-way merge**, which creates a **merge commit** with two parents
- What a **merge conflict** really is (spoiler: nothing is broken), how to read the conflict markers, and how to resolve one calmly
- How to bail out of a merge with `git merge --abort`
- How to clean up a branch after it has been merged

## Merging: combining two branches

In Lesson 5 you created a branch — a **movable sticky note** pointing at one commit — and made commits on it while `main` stayed put. That's great for trying things out, but eventually you want that work back in `main`. **Merging is how git combines the work of two branches into one.**

The command is `git merge <branch>`, and there's one rule that trips up almost every beginner: **direction matters.** You stand on the branch that *receives* the changes, and you pull the other branch *in*. To merge `weekend-plan` into `main`, you do this:

```bash
git switch main          # stand on the receiving branch
git merge weekend-plan   # pull the other branch in
```

Remember from Lesson 4 that **HEAD** is the "you are here" marker. Whatever branch HEAD is on when you run `git merge` is the branch that changes. The branch you name on the command line is only *read* — it is never modified by the merge.

This is also exactly what happens in your GitHub life: **when you click the Merge button on one of Claude's pull requests, GitHub performs a merge of Claude's branch into `main`** on its copy of your second brain. In this lesson you'll do the same thing by hand, so the button stops being magic. (Pull requests get their own lesson — Lesson 8.)

Depending on what happened since the branch was created, git handles a merge in one of two ways. Let's take them in order of difficulty.

## Case 1: the fast-forward merge

Suppose you branched off `main`, made a commit or two, and **`main` hasn't moved at all** in the meantime. Then there is nothing to "combine" — the branch's commits simply continue the line that `main` was already on.

```mermaid
gitGraph
  commit id: "start-plan"
  commit id: "reset-plan"
  branch packing-notes
  checkout packing-notes
  commit id: "packing-list"
```

*Before the merge: `packing-notes` is ahead of `main`, and `main` hasn't moved since the branch was created.*

In this situation git does a **fast-forward**: it just slides the `main` sticky note forward to the commit the other branch points at. **No new commit is created.** Nothing is copied. Two sticky notes end up on the same commit.

```mermaid
gitGraph
  commit id: "start-plan"
  commit id: "reset-plan"
  commit id: "packing-list"
```

*After `git merge packing-notes`: same commits, one straight line. `main` now points at `packing-list` too — no merge commit was needed.*

Here is the same before/after as a sticky-note picture (arrows point from each commit to its parent, as in Lesson 4):

```text
BEFORE                              AFTER  git merge packing-notes

A <-- B <-- C                       A <-- B <-- C
      ^     ^                                   ^
      |     |                                   |
    main   packing-notes                 main, packing-notes
      |                                   |
    HEAD                                HEAD
```

*The `main` sticky note slides forward from B to C — the commits themselves never change.*

You can recognize a fast-forward by its output — git literally tells you:

```text
Updating a1b2c3d..e4f5a6b
Fast-forward
 projects/trip/packing.md | 3 +++
 1 file changed, 3 insertions(+)
 create mode 100644 projects/trip/packing.md
```

## Case 2: the three-way merge

Now the interesting case: **both branches have new commits.** You branched off, committed on the branch — and meanwhile `main` moved forward too (you committed on it, or you merged one of Claude's PRs). The two sticky notes now sit on different lines of history. Git cannot just slide a pointer forward, because neither branch contains the other's work.

Instead, git performs a **three-way merge**. It looks at three snapshots — remember from Lesson 3 that a commit is a *snapshot* of the whole project, like a save point in a video game:

1. the **tip** of your branch (`main`) — the tip is a branch's newest commit, the one its sticky note currently sits on,
2. the tip of the branch you're merging in (`weekend-plan`),
3. the **common ancestor** — the last commit both branches share, from before they went their separate ways.

By comparing each side against the common ancestor, git figures out what *each branch changed*, combines both sets of changes, and records the result as a new commit: a **merge commit**. A merge commit is a perfectly ordinary snapshot with one special property — **it has two parents**, one on each branch. This is exactly the shape you met in Lesson 4: two parents are what turn the commit graph from a simple chain into a **DAG (directed acyclic graph)**.

```mermaid
gitGraph
  commit id: "packing-list"
  branch weekend-plan
  checkout weekend-plan
  commit id: "book-hotel"
  checkout main
  commit id: "stay-with-ana"
  merge weekend-plan id: "merge-commit"
```

*A three-way merge: both branches moved after the fork, so git creates `merge-commit` with two parents — the diamond shape from Lesson 4.*

Most of the time this is fully automatic. If you edited `inbox/idea.md` on the branch and `projects/trip/plan.md` on `main`, git combines them without asking — different files, no problem. Even edits to *different lines of the same file* merge automatically, as long as there's at least a line or two of untouched text between the two edits — touching or directly adjacent edits count as "the same lines" in git's eyes. There is only one situation where git stops and asks for help.

## Merge conflicts: what they really are

Git merges text line by line. A **merge conflict** happens when **both branches changed the very same lines of the very same file** in different ways. Git has no way to know which version you want — should the hotel line say what `main` says, or what `weekend-plan` says, or some mix? Rather than guess, **git pauses the merge and asks you to decide.**

Read that again, because it's the calmest sentence in this course: **a conflict is not an error, and nothing is broken.** Your commits are all safe. Git has simply done everything it could do automatically and handed you the one decision only a human can make.

When a conflict happens, `git merge` stops with output like this:

```text
Auto-merging projects/trip/plan.md
CONFLICT (content): Merge conflict in projects/trip/plan.md
Automatic merge failed; fix conflicts and then commit the result.
```

### Reading the conflict markers

Git edits the conflicted file in your working directory and marks the disputed spot with **conflict markers**. Say both branches edited line 3 of `projects/trip/plan.md`. Opening the file, you'd see:

```text
# Trip to Lisbon
## Where to stay
<<<<<<< HEAD
Hotel: staying with Ana instead
=======
Hotel: Casa do Rio, booked for Saturday
>>>>>>> weekend-plan
```

Decoding it, line by line:

- `<<<<<<< HEAD` — everything from here down to `=======` is **your side**: the version on the branch you're standing on (HEAD is on `main`, so this is `main`'s version).
- `=======` — the divider between the two versions.
- `>>>>>>> weekend-plan` — everything from `=======` up to here is **their side**: the version from the branch you're merging in, labeled with its name.
- Everything *outside* the markers merged fine and needs no attention.

### Resolving a conflict, step by step

Resolving means turning that marked-up block into the final text you actually want. The steps:

1. **Run `git status`.** During a conflict it lists every conflicted file under "Unmerged paths" and literally prints the instructions:

   ```text
   On branch main
   You have unmerged paths.
     (fix conflicts and run "git commit")
     (use "git merge --abort" to abort the merge)

   Unmerged paths:
     (use "git add <file>..." to mark resolution)
   	both modified:   projects/trip/plan.md
   ```

2. **Edit the file** in any text editor. Replace the whole marked block — markers included — with the content you want to keep. That can be your side, their side, or something new that combines both. You are just editing a text file.
3. **Delete every marker line.** No `<<<<<<<`, `=======`, or `>>>>>>>` may survive — they are not git syntax, just text git typed into your file, and they will be committed as-is if you leave them in.
4. **`git add <file>`** — this tells git "this file is resolved." (Same `git add` as always: you're putting the fixed file in the staging area, your shopping cart for the next snapshot.)
5. **`git commit`** — this finishes the merge and creates the merge commit. Plain `git commit` opens your editor with a pre-filled message like `Merge branch 'weekend-plan'`; using `-m` with your own message works too.

```mermaid
flowchart TD
  A["git merge weekend-plan"] -->|"changes do not overlap"| B["git makes the merge commit automatically"]
  A -->|"both sides edited the same lines"| C["CONFLICT - git pauses and marks the file"]
  C -->|"edit file, delete the markers"| D["git add projects/trip/plan.md"]
  D --> E["git commit"]
  E --> F["merge commit created - done"]
  C -->|"changed your mind"| G["git merge --abort"]
  G --> H["repo exactly as it was before the merge"]
```

*The two exits from a conflict: resolve and commit, or abort. Either way you end in a clean, known state.*

### The eject handle: `git merge --abort`

Mid-conflict and overwhelmed? **`git merge --abort` cancels the merge completely** and puts your branch, your files, and your staging area back exactly as they were before you typed `git merge`. Nothing is lost; you can retry whenever you like. This works best when you start merges with a clean `git status` — one more reason to commit before you merge, which is a good habit anyway.

## After the merge: clean up the branch

Once `weekend-plan` is merged, its sticky note has done its job — the commits it pointed at are now reachable from `main`. Delete the branch:

```bash
git branch -d weekend-plan
```

**This deletes only the sticky note, never the commits.** The snapshots are part of `main`'s history now and show up in `git log` like any others. As you saw in Lesson 5, `-d` is the safe delete: it refuses to remove a branch whose commits aren't merged anywhere yet, so you can't lose work by accident.

Leftover merged branches are clutter — like sticky notes still stuck to pages you finished months ago. Deleting them right after merging keeps `git branch` short and honest.

## The commands

| Command | What it does |
|---------|--------------|
| `git merge <branch>` | Merge `<branch>` into the branch you are standing on (fast-forward if possible, otherwise a merge commit) |
| `git merge --abort` | Cancel an in-progress conflicted merge and restore everything to the pre-merge state |

## Try it

**Where you should be:** the `~/git-playground` repo from Lesson 2, with the files from Lessons 3–5. If you deleted it, rebuild enough of it:

```bash
mkdir -p ~/git-playground && cd ~/git-playground && git init
mkdir -p inbox projects/trip
echo "Capture: book about habit building?" > inbox/idea.md
printf '# Trip to Lisbon\n## Where to stay\nHotel: not booked yet\n' > projects/trip/plan.md
git add . && git commit -m "capture: rebuild playground notes"
```

### Part A — a fast-forward merge

1. Go to the playground and make sure you're on `main` (if `git branch` still shows `try-reorganize` from Lesson 5, that's fine — leave it):

   ```bash
   cd ~/git-playground
   git switch main
   ```

2. Put `projects/trip/plan.md` into a known state so your file matches this lesson exactly, and commit it. (If git says `nothing to commit`, your file already matched — carry on.)

   ```bash
   printf '# Trip to Lisbon\n## Where to stay\nHotel: not booked yet\n' > projects/trip/plan.md
   git add projects/trip/plan.md
   git commit -m "organize: reset trip plan for merge practice"
   ```

3. Create a quick branch and commit a packing list on it:

   ```bash
   git switch -c packing-notes
   printf -- '- passport\n- charger\n- walking shoes\n' > projects/trip/packing.md
   git add projects/trip/packing.md
   git commit -m "capture: start packing list"
   ```

   (The `--` after `printf` just means "what follows is text, not options" — needed because our text itself starts with a dash.)

4. Switch back to `main` — notice `packing.md` vanishes from the folder, just like in Lesson 5 — and merge:

   ```bash
   git switch main
   git merge packing-notes
   ```

   ```text
   Updating a1b2c3d..e4f5a6b
   Fast-forward
    projects/trip/packing.md | 3 +++
    1 file changed, 3 insertions(+)
    create mode 100644 projects/trip/packing.md
   ```

   The word `Fast-forward` is the tell: `main` didn't have any commits of its own, so git just slid the sticky note forward. `packing.md` is back on disk.

5. Look at the history, then delete the merged branch:

   ```bash
   git log --oneline
   git branch -d packing-notes
   ```

   ```text
   e4f5a6b (HEAD -> main) capture: start packing list
   9c8d7e6 organize: reset trip plan for merge practice
   ...
   Deleted branch packing-notes (was e4f5a6b).
   ```

**Checkpoint:** `git log --oneline` is one straight line with no merge commit, the newest commit is `capture: start packing list`, and `git branch` no longer lists `packing-notes`.

### Part B — manufacture a real conflict, then resolve it

1. Branch off and change line 3 of the plan (the hotel line):

   ```bash
   git switch -c weekend-plan
   printf '# Trip to Lisbon\n## Where to stay\nHotel: Casa do Rio, booked for Saturday\n' > projects/trip/plan.md
   git add projects/trip/plan.md
   git commit -m "organize: book Casa do Rio for Saturday"
   ```

2. Back on `main`, change the **same line** differently, and commit:

   ```bash
   git switch main
   printf '# Trip to Lisbon\n## Where to stay\nHotel: staying with Ana instead\n' > projects/trip/plan.md
   git add projects/trip/plan.md
   git commit -m "organize: stay with Ana instead"
   ```

3. Now merge — and meet your first conflict on purpose:

   ```bash
   git merge weekend-plan
   ```

   ```text
   Auto-merging projects/trip/plan.md
   CONFLICT (content): Merge conflict in projects/trip/plan.md
   Automatic merge failed; fix conflicts and then commit the result.
   ```

4. Ask git what's going on:

   ```bash
   git status
   ```

   ```text
   On branch main
   You have unmerged paths.
     (fix conflicts and run "git commit")
     (use "git merge --abort" to abort the merge)

   Unmerged paths:
     (use "git add <file>..." to mark resolution)
   	both modified:   projects/trip/plan.md

   no changes added to commit (use "git add" and/or "git commit -a")
   ```

5. Practice the eject handle once. Abort, confirm everything is back to normal, then start the merge again:

   ```bash
   git merge --abort
   git status
   cat projects/trip/plan.md
   git merge weekend-plan
   ```

   After the abort, `git status` says `nothing to commit, working tree clean` and the file shows `main`'s version ("staying with Ana") with no markers — as if the merge never happened. The second `git merge` hits the same conflict again; this time you'll resolve it.

6. Look at the conflict markers:

   ```bash
   cat projects/trip/plan.md
   ```

   ```text
   # Trip to Lisbon
   ## Where to stay
   <<<<<<< HEAD
   Hotel: staying with Ana instead
   =======
   Hotel: Casa do Rio, booked for Saturday
   >>>>>>> weekend-plan
   ```

7. Resolve by writing the final version you actually want — here, a combination of both sides. Edit the file in your text editor, or use:

   ```bash
   printf '# Trip to Lisbon\n## Where to stay\nHotel: staying with Ana (Casa do Rio as backup)\n' > projects/trip/plan.md
   ```

8. Mark it resolved, check status, and finish the merge:

   ```bash
   git add projects/trip/plan.md
   git status
   git commit -m "merge: combine hotel decisions"
   ```

   ```text
   On branch main
   All conflicts fixed but you are still merging.
     (use "git commit" to conclude merge)

   Changes to be committed:
   	modified:   projects/trip/plan.md

   [main f7a8b9c] merge: combine hotel decisions
   ```

9. Admire the diamond, then clean up the branch:

   ```bash
   git log --oneline --graph
   git branch -d weekend-plan
   ```

   ```text
   *   f7a8b9c (HEAD -> main) merge: combine hotel decisions
   |\
   | * c3d4e5f organize: book Casa do Rio for Saturday
   * | d6e7f8a organize: stay with Ana instead
   |/
   * e4f5a6b capture: start packing list
   * 9c8d7e6 organize: reset trip plan for merge practice
   ...
   Deleted branch weekend-plan (was c3d4e5f).
   ```

**Checkpoint:** `git log --oneline --graph` shows the diamond — a merge commit at the top with two lines forking below it and rejoining at `capture: start packing list`. `cat projects/trip/plan.md` shows your combined hotel line with zero `<<<<<<<` markers, and `git status` is clean.

## Common pitfalls

- **Merging in the wrong direction.** `git merge` changes the branch you're *standing on*. If you meant to bring `weekend-plan` into `main` but ran the merge while on `weekend-plan`, you updated the wrong branch. Always `git switch main` first — and check with `git status` (its first line names your branch).
- **Committing the conflict markers.** If you forget to delete a `<<<<<<<` / `=======` / `>>>>>>>` line, git will happily commit it — the markers are just text in your file. Before `git add`, search the file for `<<<` one last time.
- **Panicking at CONFLICT.** The all-caps word looks alarming, but nothing is damaged and no work is lost. `git status` tells you exactly which files need attention and how to finish or abort. Conflicts are a normal Tuesday, not an emergency.
- **Picking one side without reading the other.** Resolving isn't about making the markers go away fastest — read both versions. Often the right answer keeps something from each side (like our hotel-plus-backup line).
- **Fearing that deleting a merged branch deletes work.** `git branch -d` removes only the sticky note. The commits live on in `main`'s history — that was the whole point of merging.

## Recap

- `git merge <branch>` combines another branch into the one you're standing on — **you stand on the receiver**.
- If `main` never moved, git does a **fast-forward**: the sticky note slides forward, no new commit.
- If both branches moved, git makes a **three-way merge** using the common ancestor and creates a **merge commit with two parents** — the diamond in your DAG.
- A **merge conflict** just means both branches edited the same lines; git pauses so *you* can decide. Fix the file, delete the markers, `git add`, `git commit`.
- `git merge --abort` cancels a conflicted merge and restores the exact pre-merge state.
- After merging, delete the branch with `git branch -d` — the commits stay.

## Check yourself

1. You're standing on `weekend-plan` and run `git merge main`. Which branch ends up with new commits on it?

   <details><summary>Answer</summary>
   `weekend-plan` — the branch you're standing on always receives the merge. `main` is only read and doesn't change. To merge `weekend-plan` into `main`, you must first `git switch main`.
   </details>

2. When does git do a fast-forward instead of creating a merge commit?

   <details><summary>Answer</summary>
   When the receiving branch has no commits of its own since the other branch forked off — the other branch simply continues the receiver's line. Git slides the receiver's sticky note forward and creates no new commit at all.
   </details>

3. In a conflicted file, what's between `<<<<<<< HEAD` and `=======`, and what's between `=======` and `>>>>>>> weekend-plan`?

   <details><summary>Answer</summary>
   Between `<<<<<<< HEAD` and `=======` is your side — the version from the branch you're standing on. Between `=======` and `>>>>>>> weekend-plan` is their side — the version from the branch being merged in.
   </details>

4. You're mid-conflict, it's late, and you want everything back the way it was before the merge. What do you run?

   <details><summary>Answer</summary>
   `git merge --abort`. It cancels the merge and restores your branch, files, and staging area to their pre-merge state. Nothing is lost, and you can retry the merge any time.
   </details>

5. True or false: after a successful merge, `git branch -d weekend-plan` deletes the commits you made on that branch.

   <details><summary>Answer</summary>
   False. It deletes only the branch pointer — the sticky note. The commits are reachable from `main` now and remain in your history forever.
   </details>

**Next:** [Lesson 7 — Remotes — Syncing with GitHub](07-syncing-with-github.md)
