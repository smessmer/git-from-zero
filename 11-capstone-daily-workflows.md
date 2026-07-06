# Lesson 11: Capstone — Daily Workflows

> **Capstone & Reference** · Lesson 11 of 12 · ~45 min
> Prerequisites: Lesson 10 (Fixing Mistakes)

There are **no new concepts in this lesson.** Everything here is a replay of Lessons 1–10, packaged as seven playbooks — the exact command sequences you'll run week in, week out with your second brain. Bookmark this page; it's the one you'll come back to.

## What you'll learn

- The seven situations that cover 95% of real daily git use — and the exact steps for each
- How to start every session so collisions and rejected pushes almost never happen
- When committing straight to `main` is fine, and when a branch and pull request (PR) is smarter
- How to untangle the two classic snags — "your local changes would be overwritten" and "push rejected"
- How to investigate *what changed, when, and by whom*, plus a five-minute weekly ritual that keeps your repository tidy

## Playbook 1: Morning sync

**Situation:** Your laptop was asleep overnight. From your phone you asked claude.ai for two changes and clicked **Merge** on both PRs. GitHub's copy of `main` has moved; your laptop's copy hasn't. Time to catch up before you touch anything.

**Steps:**

```bash
git fetch
git status
git pull
```

`git fetch` updates your **remote-tracking branch** `origin/main` — your local, read-only bookmark of where `main` was on GitHub last time you talked. Without it, `git status` compares against a *stale* bookmark and may claim you're up to date when you aren't. After the fetch, status tells the truth:

```text
On branch main
Your branch is behind 'origin/main' by 2 commits, and can be fast-forwarded.
  (use "git pull" to update your local branch)

nothing to commit, working tree clean
```

Then `git pull` brings the commits in:

```text
Updating a1b2c3d..e4f5a6b
Fast-forward
 0-inbox/2026-07-05-book-idea.md       | 9 +++++++++
 1-projects/trip-planning/itinerary.md | 4 ++--
 2 files changed, 11 insertions(+), 2 deletions(-)
```

```mermaid
sequenceDiagram
    participant You
    participant Laptop as Laptop clone
    participant GitHub as GitHub copy
    You->>Laptop: git fetch
    Laptop->>GitHub: anything new on main?
    GitHub-->>Laptop: two commits from merged PRs
    You->>Laptop: git status
    Laptop-->>You: behind origin/main by 2 commits
    You->>Laptop: git pull
    Laptop->>Laptop: fast-forward main
    Laptop-->>You: files updated, ready to work
```

*The morning sync: fetch refreshes the bookmark, status reads it, pull moves you forward.*

**Why it works:** You made no local commits overnight, so your `main` is an ancestor of GitHub's — the merge is a **fast-forward**: git just slides your `main` sticky note forward along the existing chain. No new commit, no conflict possible. (If you set `pull.rebase true` in Lesson 9, `git pull` behaves identically here — with nothing local to replay, a rebase is a fast-forward too.)

**Pull before you start, push when you stop** — this one habit prevents almost every snag in Playbooks 4 and 5.

## Playbook 2: Quick local edit, straight to main

**Situation:** You want to fix a typo in a note, or jot one line into `0-inbox/`. Small, sure, done in a minute.

**Steps:**

```bash
git pull
# ...edit the note in your editor...
git status
git diff
git add 0-inbox/2026-07-06-quick-thought.md
git commit -m "capture: quick thought about the book idea"
git push
```

`git diff` is the ten-second self-review before you commit — `-` lines are removed, `+` lines are added. Then add, commit, push, and GitHub's copy matches yours again.

**Why it works:** For a **solo notes repository, committing straight to `main` is perfectly fine** for small, certain changes — a branch would be ceremony without benefit. Reach for a branch (Playbook 3) when the change is bigger: something you might abandon halfway, something spanning several commits, or something you'd like to review as one tidy diff before it lands.

## Playbook 3: Bigger local change via PR

**Situation:** You're reorganizing several recipe notes — multiple files, multiple commits, and you'd like to see the whole change as one diff (and keep the option to bail out) before it touches `main`.

**Steps:**

```bash
git switch main
git pull
git switch -c reorganize-recipes
# ...edit, then commit as you go, as many times as you like...
git push -u origin reorganize-recipes
```

Remember: a branch is a *movable sticky note* pointing at one commit — creating one is instant and copies nothing. The push output hands you a ready-made link:

```text
remote: Create a pull request for 'reorganize-recipes' on GitHub by visiting:
remote:      https://github.com/you/second-brain/pull/new/reorganize-recipes
```

Open it, write a title, create the PR, read your own diff in **Files changed**, then click **Squash and merge** and delete the branch on GitHub. Back on the laptop, clean up:

```bash
git switch main
git pull
git fetch --prune
git branch -D reorganize-recipes
```

One care point from Lesson 8: after a squash merge, `git branch -d` refuses with "not fully merged" — the squash created a *new* commit on `main`, so your branch's original commits are not ancestors of it. **`-D` is safe here only because you just watched the PR merge on GitHub.** `git fetch --prune` deletes the stale remote-tracking branch (`origin/reorganize-recipes`) that no longer exists on GitHub.

```mermaid
flowchart LR
    A["git switch -c reorganize-recipes"] --> B["edit and commit"]
    B --> C["git push -u origin reorganize-recipes"]
    C --> D["open PR on GitHub"]
    D --> E["Squash and merge"]
    E --> F["git switch main and git pull"]
    F --> G["git fetch --prune, git branch -D"]
```

*The PR loop: branch, commit, push, merge on GitHub, then sync and tidy locally.*

**Why it works:** This is **exactly the loop Claude runs for you** — you're just driving it by hand. The PR is GitHub's "please merge branch X into main, here's the diff" feature (Lesson 8); the squash keeps `main`'s history to one clean snapshot per change.

## Playbook 4: The classic collision

**Situation:** You're mid-edit in `2-areas/reading-list.md` on the laptop — nothing committed yet. Meanwhile, from your phone, you merged a Claude PR that touched *the same file*. Now you `git pull` and:

```text
Updating e4f5a6b..a7b8c9d
error: Your local changes to the following files would be overwritten by merge:
        2-areas/reading-list.md
Please commit your changes or stash them before you merge.
Aborting
```

Nothing is broken. **Git is refusing to bulldoze your uncommitted work** — a commit is a snapshot, and it can't bring in GitHub's new snapshot while your working directory holds unsaved changes to the same file. The message even lists your two options.

**Steps — Route A (your edits are keepable):** commit first, then pull.

```bash
git add 2-areas/reading-list.md
git commit -m "organize: add two books to reading list"
git pull --no-rebase
```

Your commit and GitHub's now *diverge*. If you answered git's one-time "how should pull reconcile?" question back in Lesson 7 (or set `pull.rebase` in your config), plain `git pull` just works. If instead git stops with `Need to specify how to reconcile divergent branches`, rerun as `git pull --no-rebase` — the flag answers the question up front, choosing merge (`--rebase` is the Lesson 9 alternative). Two outcomes:

- **Different lines changed** → git merges silently. Done — `git push`.
- **Same lines changed** → a conflict, exactly like Lesson 6:

```text
Auto-merging 2-areas/reading-list.md
CONFLICT (content): Merge conflict in 2-areas/reading-list.md
Automatic merge failed; fix conflicts and then commit the result.
```

Open the file, pick or combine the versions between the `<<<<<<<`/`=======`/`>>>>>>>` markers, delete the markers, then `git add 2-areas/reading-list.md`, `git commit`, `git push`.

**Steps — Route B (edits aren't ready to be a commit):** stash, pull, unstash.

```bash
git stash
git pull
git stash pop
```

`git stash` puts your half-finished edits in the drawer (Lesson 10), leaving the working directory clean so the pull sails through; `pop` takes them back out on top of the fresh files. If `pop` itself hits the same-lines case, you get the same conflict markers — resolve them, `git add` the file, and then run `git stash drop` (on a conflicted pop, git keeps the stash entry as a safety net; you remove it yourself once you're happy).

```mermaid
flowchart TD
    A["git pull refused: local changes would be overwritten"] --> B["Are the edits ready to keep as a commit?"]
    B -->|yes| C["git add, then git commit"]
    B -->|"not yet"| D["git stash"]
    C --> E["git pull"]
    D --> F["git pull, then git stash pop"]
    E --> G["Conflict markers in a file?"]
    F --> G
    G -->|no| H["done - push when ready"]
    G -->|yes| I["edit file, remove markers, git add, commit if merging"]
    I --> H
```

*The collision decision tree: commit-then-pull or stash-pull-pop — both end in the same place.*

**Why it works:** Both routes turn "loose edits on the floor" into something git can reason about — a snapshot or a stash entry — so the incoming changes have a clean working directory to land in. Any overlap surfaces as an ordinary, fixable conflict instead of silent data loss.

## Playbook 5: Push rejected

**Situation:** You committed locally and ran `git push` — but a Claude PR merged an hour ago, so GitHub has a commit you don't:

```text
To https://github.com/you/second-brain.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/you/second-brain.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. ...
```

**Steps:** the non-fast-forward dance from Lesson 7, condensed:

```bash
git pull --no-rebase   # or --rebase for a linear history (Lesson 9)
# resolve a conflict here if git reports one (see Playbook 4)
git push
```

**Why it works:** An ordinary `git push` may only **fast-forward** GitHub's branch — it will never make the remote discard commits. Since GitHub's `main` has a commit yours lacks, you must weave the two histories together locally (merge or rebase), *then* push the combined result. **This is git protecting you, not failing.** The choice is the same as in Playbook 4: `--no-rebase` makes a small merge commit; `--rebase` replays your commits on top for a straight line. For a solo notes repo, either is fine — pick one and stay consistent.

## Playbook 6: "What just changed?" forensics

**Situation:** A note doesn't read the way you remember. Was it you last Tuesday, or a Claude PR you merged half-awake? All of these commands are **read-only and 100% safe — run them anywhere, including your real second brain.**

**Steps:**

```bash
git log --oneline -10                  # the last ten commits, one line each
git log -p 2-areas/reading-list.md     # this file's history, with each commit's diff
git blame 2-areas/reading-list.md      # who last touched every line, and when
git fetch
git diff main origin/main              # what a pull would bring in right now
```

`git log -p` (`-p` for *patch*) walks backward through every commit that touched the file, showing the exact `-`/`+` changes each one made. `git blame` labels each line of the file with the commit, author, and date that last changed it:

```text
a1b2c3d (you    2026-06-28 08:15:02 -0700  1) # Reading list
e4f5a6b (Claude 2026-07-02 09:12:44 -0700  2) - The Left Hand of Darkness
a1b2c3d (you    2026-06-28 08:15:02 -0700  3) - Thinking, Fast and Slow
```

Despite the name, blame is an audit trail, not an accusation — it answers "which commit do I read to understand this line?" And `git diff main origin/main` (right after a `git fetch`) previews exactly what would land on your `main` if you pulled — the calm way to inspect before syncing.

**Why it works:** Every commit is a snapshot with an author, date, message, and parent pointer — the history *is* the audit log. These four commands are just four different lenses on the same commit graph.

## Playbook 7: Recovering from "I have no idea what state I'm in"

**Situation:** The terminal is full of messages. You might be mid-merge. You're not sure which branch you're on or whether something is half-done.

**Steps:**

```bash
git status
git log --oneline --graph --all -15
git stash list
```

1. **Read `git status` slowly — it literally tells you what to do.** "You have unmerged paths" plus a `git merge --abort` hint means a merge is waiting on you; "interactive rebase in progress" points at `git rebase --continue` or `--abort` (git says "interactive" even for the plain `git rebase` from Lesson 9 — don't let that word worry you); a list of modified files just means uncommitted edits.
2. The graph view shows where HEAD — your "you are here" marker — actually is, and how the branches relate.
3. If loose edits are in the way, make them safe: `git commit` them if they're good, or `git stash` them if you're unsure. Both are reversible.
4. **When in doubt, do NOT `git reset --hard`.** It's the one everyday command that destroys uncommitted work. The gentle eject handles — `git merge --abort`, `git rebase --abort`, `git stash` — get you to safety without losing anything, and Lesson 10's `git reflog` can rescue nearly anything committed in the last 90 days.

**Why it works:** Git's scary-looking states are almost all *paused* states, waiting politely for a decision. Status names the state and prints the way out. Breathe, read, choose.

## A weekly hygiene ritual — and where to go next

Once a week — Friday afternoon, say — spend five minutes in your second-brain clone:

```bash
git status                             # clean? nothing forgotten?
git fetch --prune                      # refresh bookmarks, drop deleted PR branches
git branch                             # any leftover local branches to delete?
git stash list                         # empty is healthy
git log --oneline --graph --all -20    # admire the week's history
```

That's the whole ritual. If status is clean, the stash is empty, and the branch list is just `main`, your repository is in perfect order. And with that: **you now know more git than most working developers.** Clone, commit, branch, merge, resolve a conflict, sync with GitHub, open a PR, rebase, undo mistakes — that's the entire daily toolkit, and you've done every one of them with your own hands. When you want more depth, the *Pro Git* book is free online at git-scm.com/book, and `git help <command>` (for example `git help push`) opens the full manual for any command, offline.

## The commands

| Command | What it does |
|---------|--------------|
| `git log --oneline -10` | Show only the last ten commits, one line each |
| `git log -p <file>` | Walk a file's history, showing each commit's diff to it |
| `git blame <file>` | Label every line with the commit, author, and date that last changed it |
| `git diff main origin/main` | Preview what a pull would bring in (run `git fetch` first) |

Everything else in this lesson was taught in Lessons 2–10 — see the [cheat sheet](12-cheatsheet-and-glossary.md) for the full table.

## Try it

**Where you should be:** you need the Lesson 7 setup — `~/git-playground` with your GitHub scratch repo as `origin`, plus the second clone `~/git-playground-2` ("the other computer"). If it's gone, redo the setup phase of Lesson 7's exercise first. One leveling step: Lesson 10's exercise left unpushed practice commits in `~/git-playground`, so run `cd ~/git-playground && git push` once now — then both clones start in step with GitHub. **Option B (bare-repo) users:** exercises 1 and 2 work as-is; in exercise 3, skip the PR clicks and merge the branch locally with `git merge` before pushing. Exercise 4 uses your **real second brain, read-only** — every command in it is safe.

### Exercise 1 — Morning sync (Playbook 1)

1. Play the part of "Claude overnight": make a change on the second computer and push it.

```bash
cd ~/git-playground-2
git pull
echo "- pack sunscreen" >> projects/trip/plan.md
git add projects/trip/plan.md
git commit -m "add sunscreen to trip plan"
git push
```

2. Now be "you in the morning" on computer one:

```bash
cd ~/git-playground
git fetch
git status
```

Status now reports `Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.` — exactly the Playbook 1 morning message.

3. Catch up:

```bash
git pull
```

```text
Updating a1b2c3d..b2c3d4e
Fast-forward
 projects/trip/plan.md | 1 +
 1 file changed, 1 insertion(+)
```

**Checkpoint:** `git log --oneline -3` in `~/git-playground` shows `add sunscreen to trip plan` at the top, and `git status` says `Your branch is up to date with 'origin/main'.`

### Exercise 2 — Quick edit straight to main (Playbook 2)

1. Still in `~/git-playground`:

```bash
echo "Check flight prices on Tuesdays." >> inbox/idea.md
git status
git diff
git add inbox/idea.md
git commit -m "capture: tuesday flight price tip"
git push
```

```text
[main c3d4e5f] capture: tuesday flight price tip
 1 file changed, 1 insertion(+)
To https://github.com/you/git-playground.git
   b2c3d4e..c3d4e5f  main -> main
```

**Checkpoint:** `git status` shows `nothing to commit, working tree clean` and `up to date with 'origin/main'`.

### Exercise 3 — The full PR loop (Playbook 3)

*The PR clicks need real GitHub (Option A). Option B users: after step 2, run `git switch main && git merge weekend-checklist && git push`, then continue at step 5 — for you the prune finds nothing to delete, plain `git branch -d weekend-checklist` works (your merge was real, so the branch IS fully merged), and the checkpoint shows your own `add packing checklist` commit instead of a squash commit.*

1. Branch and commit:

```bash
git switch main
git pull
git switch -c weekend-checklist
echo "Packing list:" > projects/trip/packing.md
echo "- passport" >> projects/trip/packing.md
echo "- chargers" >> projects/trip/packing.md
git add projects/trip/packing.md
git commit -m "add packing checklist"
```

2. Push and grab the PR link:

```bash
git push -u origin weekend-checklist
```

```text
remote: Create a pull request for 'weekend-checklist' on GitHub by visiting:
remote:      https://github.com/you/git-playground/pull/new/weekend-checklist
To https://github.com/you/git-playground.git
 * [new branch]      weekend-checklist -> weekend-checklist
branch 'weekend-checklist' set up to track 'origin/weekend-checklist'.
```

3. Open that URL, create the PR, read your diff under **Files changed**.
4. Click **Squash and merge**, confirm, then **Delete branch** on GitHub.
5. Local cleanup:

```bash
git switch main
git pull
git fetch --prune
git branch -D weekend-checklist
```

The prune reports `- [deleted]  (none)  -> origin/weekend-checklist`, and the delete prints `Deleted branch weekend-checklist (was d4e5f6a).`

**Checkpoint:** `git log --oneline -3` shows one new squash commit (GitHub titles it like `add packing checklist (#2)` — the number counts PRs in this repo, and Lesson 8's exercise was #1), and `git branch` lists only `main`.

### Exercise 4 — Forensics on your real second brain (Playbook 6, read-only)

*Nothing here changes any file or any history — it's all looking.*

1. Go to your real clone from Lesson 2 (adjust the path to wherever you cloned it):

```bash
cd ~/second-brain
git fetch
git status
```

2. Investigate:

```bash
git log --oneline -10
git log -p 2-areas/followups.md
git blame 2-areas/followups.md
git diff main origin/main
```

3. In the log output, find a commit that came from a merged Claude PR, and in the blame output, find one line you wrote yourself and one that arrived via a PR.

**Checkpoint:** you can say out loud which commit last touched `followups.md` and when — and whether your laptop's `main` currently matches `origin/main` (an empty `git diff main origin/main` right after a fetch means they're in sync).

## Common pitfalls

- **Skipping the morning sync.** Nearly every collision (Playbook 4) and rejected push (Playbook 5) starts with a laptop that didn't pull first. Fetch-status-pull takes ten seconds.
- **Trusting `git status` without fetching.** Status compares against your remote-tracking branch — the bookmark — which only updates when you fetch or pull — a stale bookmark happily reports "up to date" while GitHub is two PRs ahead.
- **Reaching for `git reset --hard` when confused.** It erases uncommitted work with no undo. Status plus stash gets you to safety; hard reset is for deliberate, eyes-open moments only (Lesson 10).
- **Reflexive `git branch -D`.** After a squash merge it's the right tool — but only after you've confirmed on GitHub that the PR actually merged. On an unmerged branch, `-D` throws away real commits.
- **Forgetting `git fetch` before `git diff main origin/main`.** Against a stale bookmark the diff comes back empty, and empty looks like "in sync" when it isn't.

## Recap

- **Pull before you start, push when you stop** — the one habit that prevents most trouble.
- Small certain edits can go straight to `main` in a solo notes repo; bigger or riskier work gets a branch and a PR, exactly like Claude's changes do.
- "Your local changes would be overwritten" has two clean exits: **commit-then-pull** or **stash-pull-pop** — both may end in an ordinary Lesson 6 conflict, and that's fine.
- A rejected push means GitHub has commits you don't: pull (merge or rebase), resolve if needed, push again. Protection, not failure.
- `git log -p`, `git blame`, and `git diff main origin/main` answer "what changed, when, by whom" — all read-only, all safe anywhere.
- Lost? `git status` names the state and prints the way out. Read it before touching anything.

## Check yourself

1. `git pull` refuses with "Your local changes to the following files would be overwritten by merge". Name both ways forward.

<details><summary>Answer</summary>
Route A: commit the edits (git add, git commit), then pull — your commit and GitHub's get merged, possibly with a conflict to resolve. Route B: git stash, git pull, git stash pop — your edits wait in the drawer while the pull lands, then come back on top.
</details>

2. Why does git reject a push when GitHub has a commit you don't have — and why is that a feature?

<details><summary>Answer</summary>
A push may only fast-forward the remote branch; accepting yours as-is would make GitHub discard the commit you're missing. Git forces you to fetch/pull and combine the histories locally first, so nobody's work is ever silently thrown away.
</details>

3. After squash-merging a PR on GitHub, `git branch -d` refuses to delete your local branch. Why, and when is `-D` okay?

<details><summary>Answer</summary>
The squash created one brand-new commit on main, so the branch's original commits are not ancestors of main — to -d, the branch looks unmerged. -D is safe once you've confirmed on GitHub that the PR merged, because the content already lives in the squash commit.
</details>

4. What does `git blame <file>` show, and does it modify anything?

<details><summary>Answer</summary>
For every line of the file, the commit, author, and date that last changed that line. It modifies nothing — like git status, git log, and git fetch, it is a read-only lens on existing history, always safe to run.
</details>

**Next:** [Lesson 12 — Cheat Sheet and Glossary](12-cheatsheet-and-glossary.md)
