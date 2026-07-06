# Lesson 10: Fixing Mistakes

> **Module D — Power Tools** · Lesson 10 of 12 · ~45 min
> Prerequisites: Lesson 9 (Rebasing)

## What you'll learn

- Why git almost never truly loses your work — and how to stay calm when something goes wrong
- A recipe for every common mistake: wrong commit message, staged the wrong file, edits you regret, a bad commit that's already on GitHub
- The difference between `git revert` (the safe public undo) and `git reset` (the local time machine)
- How `git stash` lets you drop everything mid-edit and come back later
- How to use `git reflog` to rescue commits you thought were gone forever

## Relax: git rarely loses work

Here is the most important sentence in this lesson: **once something is committed, git holds onto it far more stubbornly than you'd expect** — even after you "delete" it. A commit is a *snapshot* of the whole project, like a save point in a video game, and git keeps old save points around for weeks even when nothing points at them anymore. At the end of this lesson you'll pull a "destroyed" commit back from the beyond with your own hands.

The genuinely dangerous moments are few, and they all involve work you **never committed**. So this lesson labels every recipe with a safety level:

- **SAFE** — cannot lose anything. Run it freely.
- **SAFE-ISH** — doesn't destroy work, but rewrites history (new commit IDs) or moves things around. Fine locally; think twice if the commits were pushed.
- **DESTRUCTIVE** — can permanently erase *uncommitted* work. Read twice, type once.

One rule from Lesson 9 hangs over everything here. **The golden rule: never rewrite commits you've already pushed or shared.** Amending and resetting both rewrite history. If the mistake is already on GitHub, use `git revert` instead — it's the one undo designed for published history.

## Undo recipes

Each recipe answers one "I did X — how do I undo it?" question. Skim the headings now; come back when the situation actually happens.

### "There's a typo in my last commit message" — `git commit --amend` (SAFE-ISH)

`git commit --amend` **replaces your most recent commit with a corrected version.** To fix just the message:

```bash
git commit --amend -m "capture: packing list for Lisbon trip"
```

It also fixes the "I forgot a file" mistake. Stage the missing file, then amend without changing the message:

```bash
git add inbox/forgotten-note.md
git commit --amend --no-edit
```

Why only SAFE-ISH? Because "replaces" is literal: **the amended commit is a brand-new commit with a brand-new ID**, and the old one is quietly abandoned. That's rewriting history — exactly what the golden rule forbids on pushed commits. Amend freely *before* you push; never after.

### "I staged a file I didn't mean to" — `git restore --staged` (SAFE)

You ran `git add .` (Lesson 3 warned you about that one) and swept up a file that doesn't belong in this commit. Take it back out of the shopping cart:

```bash
git restore --staged inbox/private-thought.md
```

This only changes what the *staging area* — the "shopping cart" where you choose what goes into the next snapshot — will include. **Your file on disk is untouched.** The edits are still there; they just won't be in the next commit. Completely safe.

### "I want to throw away my edits to a file" — `git restore` (DESTRUCTIVE)

You mangled a note and just want it back the way it was at the last commit:

```bash
git restore inbox/idea.md
```

Normally this brings back your **last committed version** of the file. (The fine print: technically it restores from the staging area, so if you had *staged* edits to this file, you get those instead — a distinction that almost never matters in practice. When in doubt, run `git status` first and read what it says.) **The edits you're discarding were never committed, so git has no copy of them. They are gone. Forever.** This is the one `restore` command to respect — pause and make sure you truly don't want those edits.

Notice the pattern: these two `restore` recipes are Lesson 3's three-areas diagram running **backwards**:

```mermaid
flowchart LR
    HIST["Repository - your history"] -->|git restore --staged file| STAGE["Staging area"]
    STAGE -->|git restore file| WORK["Working directory"]
    HIST -->|git reset --hard| WORK
```

*Same three areas as Lesson 3, arrows reversed: `restore` and `reset` copy saved versions back out of history toward your files.*

### "I'm mid-edit but need to do something else first" — `git stash` (SAFE-ISH)

Nothing is *wrong* here — you're halfway through editing a note when something urgent comes up, and you need a clean working directory (maybe git refused to switch branches over your uncommitted changes, as you saw in Lesson 5).

**`git stash` is a drawer.** It scoops up your uncommitted changes, tucks them away, and leaves your working directory clean:

```bash
git stash
```

```text
Saved working directory and index state WIP on main: a1b2c3d capture: trip idea
```

Do the urgent thing — switch branches, pull, whatever. When you're ready, open the drawer and take your changes back:

```bash
git stash pop
```

If you forget what's in the drawer, `git stash list` shows every stash you've squirreled away, newest first (`stash@{0}` is the most recent). Decided you don't want a stashed change after all? `git stash drop` throws away the newest stash without applying it. One caveat: by default the drawer only takes files git already tracks — **brand-new untracked files stay behind** unless you stash with `git stash -u`.

### "I pushed a bad commit to GitHub" — `git revert` (SAFE)

The mistake is public: it's on GitHub, maybe Claude's next session will clone it, maybe another machine already pulled it. The golden rule says you can't rewrite it. So don't — **cancel it out instead.**

```bash
git revert a1b2c3d
```

`git revert` **creates a brand-new commit that applies the exact inverse** of the bad one — every line the bad commit added gets removed, every line it removed comes back. History stays append-only: nothing is deleted, and everyone who already has the bad commit can simply pull the fix. (Git opens an editor so you can adjust the ready-made message like `Revert "capture: bad note"` — save and close, or pass `--no-edit` to skip it. And `a1b2c3d` can be any commit ID from `git log --oneline`; `HEAD` works for "the latest commit".)

```mermaid
gitGraph
    commit id: "add-note"
    commit id: "oops"
    commit id: "revert-oops"
```

*Revert doesn't erase "oops" — it adds a new commit that undoes its changes. The history stays honest.*

**This is THE safe undo for anything pushed or shared.** When in doubt between revert and reset: revert.

### "I want to undo my last few local commits" — `git reset` (varies by mode)

`git reset` **moves your current branch's sticky note to any commit you name — usually backward, to an older one** — as if the commits after it never happened. It comes in three modes that differ only in how much else they touch. `HEAD~1` means "one commit before HEAD" (the current commit's parent), so `HEAD~2` steps back two, and so on.

| Mode | Branch pointer | Staging area | Working directory (your files) | Safety |
|------|----------------|--------------|--------------------------------|--------|
| `git reset --soft HEAD~1` | moves back | kept — undone changes sit staged, ready to recommit | untouched | SAFE-ISH |
| `git reset HEAD~1` (default, "mixed") | moves back | cleared | untouched — changes still in your files, unstaged | SAFE-ISH |
| `git reset --hard HEAD~1` | moves back | cleared | **overwritten to match the older commit** | DESTRUCTIVE |

Typical uses:

- `--soft` — "those last two commits should really be one": reset back, then commit once.
- mixed (no flag) — "let me un-commit and rethink what to stage."
- `--hard` — "burn it all down back to that commit." Any **uncommitted** edits are destroyed with no recovery, so check `git status` is clean first.

**Rule of thumb: reset for local-only mistakes, revert for pushed ones.** Resetting a pushed branch rewrites shared history — golden rule again.

## Which undo do I need?

When something goes wrong, walk this map from the top:

```mermaid
flowchart TD
    START["Something to undo?"] --> COMMITTED["Is the change committed yet?"]
    COMMITTED -->|not yet| STAGED["Is it staged?"]
    STAGED -->|yes, just unstage it| UNSTAGE["git restore --staged file - SAFE"]
    STAGED -->|no, discard the edits entirely| DISCARD["git restore file - DESTRUCTIVE"]
    COMMITTED -->|yes| PUSHED["Is it pushed to GitHub?"]
    PUSHED -->|yes| REVERT["git revert hash - SAFE"]
    PUSHED -->|no| KIND["What needs fixing?"]
    KIND -->|message or forgotten file| AMEND["git commit --amend - SAFE-ISH"]
    KIND -->|drop whole commits| RESET["git reset - pick soft, mixed or hard"]
    START -->|nothing wrong, just switching tasks| STASH["git stash - SAFE-ISH"]
```

*The undo decision tree. The first two questions — committed? pushed? — decide almost everything.*

## The safety net: git reflog

Now for the promised magic trick. Suppose you `git reset --hard` one commit too far. `git log` doesn't show the lost commit anymore. Is it gone?

No. **`git reflog` is git's diary of everywhere HEAD — your "you are here" marker — has been**, one line per move: every commit, switch, merge, rebase, reset. The commits you "deleted" are still in git's database; they've merely lost their sticky note. The reflog remembers their IDs:

```bash
git reflog
```

```text
b4d9f2a (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1
e5f6a7b HEAD@{1}: commit: capture: throwaway note
b4d9f2a (HEAD -> main) HEAD@{2}: commit: capture: packing list
...
```

Read it top-down: `HEAD@{0}` is where you are now, `HEAD@{1}` is one move ago. There's the "lost" commit `e5f6a7b`, plain as day. Point your branch back at it:

```bash
git reset --hard e5f6a7b
```

Everything is back. (You could equally write `git reset --hard HEAD@{1}` — "where I was one move ago".) By default git keeps these breadcrumbs for **roughly 30 to 90 days** before cleaning up, so even week-old "disasters" are usually recoverable. The only thing the reflog can never save is work that was **never committed** — the reflog tracks commits, not loose edits. Which brings us full circle: *commit early, commit often* is not just tidiness, it's insurance.

Two names you'll meet in the wild, mentioned here so they're not strangers: `git cherry-pick` copies a single existing commit onto your current branch, and `git bisect` hunts through your history, halving it each round, to find the commit that broke something. Both exist; look them up when you actually need them.

## The commands

| Command | What it does |
|---------|--------------|
| `git commit --amend -m "msg"` | Replace the last commit with a new message |
| `git commit --amend --no-edit` | Replace the last commit, adding newly staged files, same message |
| `git restore --staged <file>` | Unstage a file; edits on disk untouched |
| `git restore <file>` | Discard uncommitted edits to a file — destructive |
| `git stash` | Put uncommitted changes in the drawer; clean working directory |
| `git stash pop` | Take the most recent stash back out |
| `git stash list` | Show everything in the drawer |
| `git stash drop` | Throw away the most recent stash without applying it |
| `git revert <hash>` | New commit that inverses a bad one — the safe public undo |
| `git reset --soft HEAD~1` | Move branch back one commit; keep staging and files |
| `git reset HEAD~1` | Move branch back; keep files, clear staging (mixed, the default) |
| `git reset --hard HEAD~1` | Move branch back and overwrite files — destructive |
| `git reflog` | Diary of everywhere HEAD has been — the safety net |

## Try it

> **⚠️ Playground only.** Every command in this exercise runs inside `~/git-playground`. Do **not** run `reset`, `restore`, or `revert` in your real second-brain repo while learning — the playground is disposable, your notes are not.

**Where you should be:** the `git-playground` repo from Lesson 2, on branch `main`. If you deleted it, rebuild in four commands:

```bash
mkdir -p ~/git-playground/inbox && cd ~/git-playground
git init
echo "# Trip idea: Lisbon in October" > inbox/idea.md
git add . && git commit -m "capture: trip idea"
```

### Part 1 — Amend a commit

1. Make a commit with a deliberately bad message:

   ```bash
   cd ~/git-playground
   echo "- passport" >> inbox/idea.md
   git add inbox/idea.md
   git commit -m "capture: paking list"
   git log --oneline -1
   ```

   ```text
   c3d4e5f (HEAD -> main) capture: paking list
   ```

2. Fix the typo, then look again:

   ```bash
   git commit --amend -m "capture: packing list"
   git log --oneline -1
   ```

   ```text
   f6a7b8c (HEAD -> main) capture: packing list
   ```

   The message is fixed — **and the commit ID changed** (`c3d4e5f` → `f6a7b8c`). You just watched history being rewritten. This is why amend is off-limits after pushing.

**Checkpoint:** `git log --oneline -1` shows the corrected message with a different ID than before the amend.

### Part 2 — Stash mid-edit

1. Start an edit, then check status:

   ```bash
   echo "- sunscreen" >> inbox/idea.md
   git status
   ```

   ```text
   On branch main
   Changes not staged for commit:
     ...
           modified:   inbox/idea.md
   ```

2. Something urgent! Stash, confirm you're clean, and go do the other thing:

   ```bash
   git stash
   git status
   git switch -c urgent-note
   git switch main
   ```

   ```text
   Saved working directory and index state WIP on main: f6a7b8c capture: packing list
   On branch main
   nothing to commit, working tree clean
   ...
   ```

3. Back on `main`, reopen the drawer:

   ```bash
   git stash pop
   git status
   ```

   The `sunscreen` line is back in `inbox/idea.md`, unstaged, exactly as you left it. Commit it:

   ```bash
   git add inbox/idea.md && git commit -m "capture: add sunscreen to packing list"
   ```

**Checkpoint:** `git stash list` prints nothing (the drawer is empty), and `git log --oneline -1` shows the sunscreen commit.

### Part 3 — Revert a bad commit

1. Commit something regrettable:

   ```bash
   echo "TODO: delete all my notes" >> inbox/idea.md
   git add inbox/idea.md && git commit -m "capture: bad idea"
   ```

2. Pretend it's already pushed — so no rewriting allowed. Revert it:

   ```bash
   git revert --no-edit HEAD
   git log --oneline -3
   ```

   ```text
   [main 9d8e7f6] Revert "capture: bad idea"
    Date: Mon Jul 6 10:15:00 2026 +0200
    1 file changed, 1 deletion(-)
   9d8e7f6 (HEAD -> main) Revert "capture: bad idea"
   b2c3d4e capture: bad idea
   a9b8c7d capture: add sunscreen to packing list
   ```

   Open `inbox/idea.md`: the TODO line is gone, yet **both** commits sit in history. Nothing was erased; the mistake was cancelled out.

**Checkpoint:** `git log --oneline -3` shows the bad commit *and* its revert; the file no longer contains the bad line.

### Part 4 — Destroy a commit, then rescue it with reflog

1. Make a throwaway commit and confirm it's there:

   ```bash
   echo "temporary scribble" > inbox/scratch.md
   git add . && git commit -m "capture: throwaway note"
   git log --oneline -1
   ```

   ```text
   e5f6a7b (HEAD -> main) capture: throwaway note
   ```

2. Destroy it (working directory clean — safe to hard-reset in the *playground*):

   ```bash
   git reset --hard HEAD~1
   git log --oneline -1
   ls inbox/
   ```

   ```text
   HEAD is now at 9d8e7f6 Revert "capture: bad idea"
   9d8e7f6 (HEAD -> main) Revert "capture: bad idea"
   idea.md
   ```

   The commit is out of the log and `scratch.md` is gone from disk. Looks fatal.

3. Now the rescue. Consult the diary:

   ```bash
   git reflog
   ```

   ```text
   9d8e7f6 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1
   e5f6a7b HEAD@{1}: commit: capture: throwaway note
   9d8e7f6 (HEAD -> main) HEAD@{2}: revert: Revert "capture: bad idea"
   ...
   ```

4. There it is at `HEAD@{1}`. Bring it back:

   ```bash
   git reset --hard e5f6a7b
   git log --oneline -1
   ls inbox/
   ```

   ```text
   HEAD is now at e5f6a7b capture: throwaway note
   e5f6a7b (HEAD -> main) capture: throwaway note
   idea.md  scratch.md
   ```

   The commit — and `scratch.md` — are back from the dead. Same ID, same content. **It was never really gone.**

**Checkpoint:** `git log --oneline` shows `capture: throwaway note` on top again and `inbox/scratch.md` exists. You have now recovered from the scariest command in git. Breathe easy.

## Common pitfalls

- **Mixing up the two restores.** `git restore --staged <file>` is harmless bookkeeping; `git restore <file>` erases uncommitted edits permanently. Read the flag before you press Enter.
- **Expecting the reflog to save uncommitted work.** The reflog tracks commits only. Edits destroyed by `git restore <file>` or a `--hard` reset over a dirty working directory are unrecoverable. Commit early — it's free insurance.
- **Amending or resetting a pushed commit.** Both rewrite history and break the golden rule from Lesson 9. If it's on GitHub, `git revert` is your tool.
- **Reaching for `reset --hard` as a reflex.** Most "broken" states need only `git status` and one of the gentler recipes. Hard reset is the last resort, not the first.
- **Losing new files in a stash round-trip.** Plain `git stash` skips untracked files; use `git stash -u` if brand-new files should go in the drawer too.

## Recap

- Committed work is nearly indestructible; **uncommitted work is the only thing git can truly lose** — so commit often.
- The first two questions decide the recipe: *committed yet?* and *pushed yet?*
- Before pushing: `--amend` for the last commit, `reset` (soft/mixed/hard) to step back further. After pushing: **`revert` only** — it undoes by adding, never by rewriting.
- `git restore --staged` unstages safely; `git restore <file>` destroys uncommitted edits — respect it.
- `git stash` / `git stash pop` is the drawer for "not now, but don't lose it".
- `git reflog` is the diary of HEAD — your safety net for rescuing "deleted" commits for roughly 30–90 days.

## Check yourself

1. You merged a Claude PR into your second brain, pulled it, and then noticed a bad commit that's on GitHub. Reset or revert — and why?

   <details><summary>Answer</summary>
   Revert. The commit is pushed (shared), and <code>git reset</code> would rewrite published history, breaking the golden rule. <code>git revert &lt;hash&gt;</code> adds a new commit that inverses the bad one, so everyone — GitHub, Claude's next session, other machines — can simply pull the fix.
   </details>

2. What's the difference between `git restore --staged inbox/idea.md` and `git restore inbox/idea.md`?

   <details><summary>Answer</summary>
   <code>--staged</code> only removes the file from the staging area (the shopping cart); your edits stay in the file on disk — SAFE. Without <code>--staged</code>, git overwrites the file in your working directory with the last staged/committed version, permanently destroying your uncommitted edits — DESTRUCTIVE.
   </details>

3. You ran `git reset --hard HEAD~1` and vaporized a commit you actually needed. Is it gone? What do you do?

   <details><summary>Answer</summary>
   Almost certainly not gone. Run <code>git reflog</code>, find the lost commit's ID in the diary of HEAD movements (it'll be a line like <code>HEAD@{1}: commit: ...</code>), then <code>git reset --hard &lt;that-id&gt;</code> to point your branch back at it. Git keeps such commits for roughly 30–90 days.
   </details>

4. Why does `git commit --amend` fall under the golden rule from Lesson 9?

   <details><summary>Answer</summary>
   Because amend doesn't edit the commit in place — it creates a replacement commit with a new ID and abandons the old one. That's rewriting history. If the original was already pushed, others still hold the old ID, and you'd create the same parallel-realities mess as a rebase of shared commits.
   </details>

5. What goes into the drawer when you run plain `git stash` — and what stays behind?

   <details><summary>Answer</summary>
   It saves your uncommitted changes to files git already tracks (both staged and unstaged) and leaves the working directory clean. Brand-new untracked files stay behind unless you use <code>git stash -u</code>.
   </details>

**Next:** [Lesson 11 — Capstone — Daily Workflows](11-capstone-daily-workflows.md)
