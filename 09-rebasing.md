# Lesson 9: Rebasing — Rewriting History

> **Module D — Power Tools** · Lesson 9 of 12 · ~40 min
> Prerequisites: Lesson 8 (Pull Requests)

## What you'll learn

- What **rebasing** is: replaying your commits on top of a newer starting point, so history stays a straight line
- Why rebased commits get **brand-new IDs** — and what happens to the old ones
- How to run `git rebase`, resolve conflicts one commit at a time, and bail out safely with `--abort`
- How `git pull --rebase` keeps your laptop-to-GitHub syncing tidy
- **The golden rule of rebasing** — the one safety rule that keeps rebase from ever hurting you

## The problem rebase solves

Picture a familiar situation in your playground repo. You created a branch — a **movable sticky note pointing at one commit** — to try reorganizing some trip notes. While you were working on it, `main` moved forward too (maybe you committed a quick note directly to `main`).

Now the commit graph — the **DAG (directed acyclic graph)** from Lesson 4 — has a fork in it. Your branch started from a version of `main` that is no longer the latest.

You already know one way to bring the two lines back together: **merge** (Lesson 6). That works fine, but because both sides moved, git has to create a **merge commit** — a commit with two parents — and your history grows a diamond shape:

```mermaid
gitGraph
    commit id: "b2c3d4e"
    branch rebase-practice
    commit id: "d4e5f6a"
    commit id: "e5f6a7b"
    checkout main
    commit id: "c3d4e5f"
    merge rebase-practice id: "merge-commit"
```

*Option 1 — merge: both lines are joined by a merge commit with two parents. The history is true, but it has a diamond in it.*

**Rebase is option 2.** Instead of joining the two lines, `git rebase` picks up your branch's commits and **replays them, one by one, on top of the new `main`** — as if you had started your branch today instead of last week. The result is a straight line: no fork, no merge commit.

Neither option is "more correct". Merge preserves the true shape of what happened; rebase tidies it into a simpler story. For a personal notes repo, tidy is often nicer to read.

## Rebase makes new commits — the critical mental model

Here is the single most important thing to understand about rebase, and the reason this lesson has a safety rule at the end:

**Rebase does not move your commits. It makes new copies of them.**

Remember from Lesson 4 that a commit is a **snapshot** — like a save point in a video game — and its ID is a fingerprint of everything in it, *including its parent*. Replaying a commit onto a new parent changes what gets fingerprinted — so the copy gets a **completely new ID**. The old commits are not changed (commits never change); they are simply **abandoned**: your branch sticky note is peeled off them and stuck onto the new copies.

Look at the same repo before and after a rebase. In both diagrams, **each arrow points from a commit back to its parent** — that is the direction history is recorded, as you saw in Lesson 4.

Before — `rebase-practice` forked from an older `main`:

```mermaid
flowchart LR
    E((e5f6a7b)) --> D((d4e5f6a))
    D --> B((b2c3d4e))
    B --> A((a1b2c3d))
    C((c3d4e5f)) --> B
    MAIN["main"] --> C
    BR["rebase-practice"] --> E
    HEADP["HEAD"] --> BR
```

*Before the rebase: the branch and main share ancestor b2c3d4e, then diverge. HEAD — the "you are here" marker — is on rebase-practice.*

After running `git rebase main` while standing on `rebase-practice`:

```mermaid
flowchart LR
    E2((9a8b7c6)) --> D2((f8e7d6c))
    D2 --> C((c3d4e5f))
    C --> B((b2c3d4e))
    B --> A((a1b2c3d))
    E1(("e5f6a7b (abandoned)")) --> D1(("d4e5f6a (abandoned)"))
    D1 --> B
    MAIN["main"] --> C
    BR["rebase-practice"] --> E2
    HEADP["HEAD"] --> BR
```

*After the rebase: f8e7d6c and 9a8b7c6 are new copies of the two branch commits, replayed on top of main's latest commit. The old commits still exist but nothing points at them anymore.*

Three things to notice:

- The two branch commits have **new IDs** (`d4e5f6a` became `f8e7d6c`, `e5f6a7b` became `9a8b7c6`). Same changes, same messages — new fingerprints.
- `main` did not move. Rebase only rewrites the branch you are standing on.
- The old commits are **abandoned, not deleted**. No sticky note points at them, so `git log` no longer shows them, and git eventually cleans them up. (Lesson 10 introduces the reflog, where abandoned commits linger for weeks — one more reason git rarely truly loses work.)

This is why people say rebase **rewrites history**: the commits that make up your branch are literally replaced by new ones.

## Running a rebase — and surviving conflicts

The command itself is short. You **stand on the branch you want to rebase** and name the branch to replay onto:

```bash
git switch rebase-practice
git rebase main
```

Read it as: *"take my current branch's commits and replay them on top of `main`."* Note the direction — it is the opposite of merging. With `git merge` you stand on the receiving branch and pull the other one in; with `git rebase` you stand on the branch being rewritten.

When nothing clashes, the whole thing takes a second:

```text
Successfully rebased and updated refs/heads/rebase-practice.
```

### When a replayed commit conflicts

Because rebase replays commits **one at a time**, a conflict pauses the rebase *at the commit that clashed* — you might resolve one conflict, continue, and hit another on the next commit. Each one works exactly like the merge conflicts you solved in Lesson 6: git marks the clashing lines in the file and waits for you to decide.

The rhythm is:

1. `git rebase main` stops and reports `CONFLICT (content)` in some file.
2. Open the file, look for the `<<<<<<<` / `=======` / `>>>>>>>` markers, and edit it to the final content you want (markers removed).
3. `git add <file>` to say "resolved".
4. `git rebase --continue` to replay the rest.

One trap to know about: **during a rebase, the conflict-marker sides are swapped compared to a merge.** The `<<<<<<< HEAD` side is the branch you are rebasing *onto* (`main`'s version), and the `>>>>>>>` side is *your* commit being replayed. That surprises almost everyone once. When in doubt, the commit message printed after `>>>>>>>` tells you which side is yours.

And the eject handle, always available:

```bash
git rebase --abort
```

This **completely undoes the rebase attempt** and puts your branch back exactly where it was — nothing lost, nothing half-done. It is fully safe, and there is no shame in using it. (Git's hints also mention `git rebase --skip`; ignore that one — it *drops* the current commit, which you almost never want.)

## A tidier way to sync: `git pull --rebase`

Rebase is not just for the branches you create to try out a change. Its most common everyday use — and probably the one *you* will use most — is syncing with GitHub.

Recall from Lesson 7 that a **remote** is just another copy of the repository on a different computer, `origin` is the default nickname for the GitHub copy, and `origin/main` is your **remote-tracking branch** — the local bookmark of where GitHub's `main` was last time you talked. When `git status` says you are "ahead 1, behind 2", it is comparing `main` with `origin/main`: you have a commit GitHub lacks, and GitHub has commits you lack (say, a Claude PR merged overnight).

Plain `git pull` fixes that with fetch + **merge** — that is the answer you gave to git's one-time "how should pull reconcile divergent branches?" question in Lesson 7. The merge creates a merge commit with a noisy autogenerated message like `Merge branch 'main' of https://github.com/YOUR-USERNAME/second-brain`. Harmless, but your history fills up with these little diamonds that record nothing except "I synced".

`git pull --rebase` does fetch + **rebase** instead: it replays *your* local unpushed commits on top of whatever GitHub has. Straight line, no noise commit.

```mermaid
sequenceDiagram
    participant Laptop
    participant GitHub
    Laptop->>GitHub: step 1 of pull --rebase is a fetch
    GitHub-->>Laptop: main on GitHub gained 2 commits since last sync
    Note over Laptop: step 2 replays your unpushed local commits on top of origin/main
    Laptop->>GitHub: git push now succeeds and history stays a straight line
```

*git pull --rebase = fetch, then rebase your local commits onto the updated origin/main.*

For a solo notes repo this is a lovely default, and git can make it the default for you:

```bash
git config --global pull.rebase true
```

After that, plain `git pull` behaves like `git pull --rebase`. **This is a choice, not a rule** — plenty of people happily leave `pull` as a merge. If merge commits in your sync history don't bother you, you can skip this setting entirely. (One wrinkle if you try it: Lesson 7's exercise ran `git config pull.rebase false` *inside the playground*, and a per-repo setting outranks a `--global` one — so in the playground, plain `git pull` keeps merging until you rerun that command there with `true`.)

## The golden rule: never rebase shared commits

Rebase replaces commits with new copies. That is fine — *as long as nobody else has the old copies.* Which brings us to the one rule that makes rebase safe:

> **The golden rule of rebasing: never rebase commits you have already pushed or shared.**

Why? Once a commit is on GitHub, other participants have its ID: GitHub itself, your other computer's clone, and every future Claude session (remember from Lesson 8 that Claude re-clones your repo fresh each time). If you rebase those commits locally, you now hold *new* IDs for "the same" changes while everyone else holds the *old* ones. You have created **two parallel versions of history that disagree** — the exact confusion git exists to prevent. Git will even block your next push, because your rewritten history no longer contains the commits GitHub has.

The only way past that block is a **force push**, which overwrites GitHub's history with yours. To see why that spreads the damage instead of fixing it, play out the story with your own two clones from Lesson 7: you rebase pushed commits in `git-playground` and force-push. But `git-playground-2` already pulled the *originals*. The next time it pulls, git finds histories that disagree and merges them — and now the same change sits in history **twice**, once with each ID, with a merge commit gluing the mess together. Multiply that by every clone involved (including Claude's next session reading GitHub) and you see why the rule exists. A safer force-push variant called `--force-with-lease` exists — file that phrase away for the distant future, and treat it as **"not yet, and never on `main`."**

The good news: everything this course actually recommends is on the safe side of the rule.

| Safe (rewrites only unshared commits) | Unsafe (rewrites shared commits) |
|---|---|
| Rebasing a local branch you never pushed | Rebasing a branch after pushing it |
| `git pull --rebase` (replays only your unpushed commits) | Rebasing `main` — ever |
| GitHub's "Rebase and merge" button (Lesson 8) — GitHub makes the new copies on its own copy at merge time | Force-pushing rewritten history over a shared branch |

One power tool deserves a mention before we move on: `git rebase -i` (**interactive rebase**) opens an editor where you can reorder, combine ("squash"), or reword your own unpushed commits before sharing them — a way to tidy your drafts before publishing. It follows the same golden rule and is deliberately out of scope for this course; look it up when you feel the itch.

> **Merge or rebase? A rule of thumb for your second brain**
>
> - **Syncing your laptop with GitHub:** `git pull --rebase`. Your unpushed commits are exactly the ones nobody else has, so it is always within the golden rule.
> - **Merging Claude's pull requests:** any of the three buttons from Lesson 8 is fine — "Create a merge commit", "Squash and merge", or "Rebase and merge". Pick one and be consistent.
> - **When in doubt: merge.** A merge never rewrites anything, so it can never violate the golden rule.

## The commands

| Command | What it does |
|---------|--------------|
| `git rebase main` | Replay the current branch's commits on top of `main` (new IDs, straight line) |
| `git rebase --continue` | After fixing a conflict and `git add`-ing the file, resume the rebase |
| `git rebase --abort` | Cancel the rebase entirely and restore the branch exactly as it was |
| `git pull --rebase` | Fetch from the remote, then replay your unpushed commits on top of `origin/main` |
| `git config --global pull.rebase true` | (Optional) make plain `git pull` rebase instead of merge, everywhere |

## Try it

> **Warning — playground only.** Everything below happens in `~/git-playground` (and `~/git-playground-2`). Do **not** run `git rebase` in your real second-brain repository while you are learning — rebase rewrites history, and the playground is the place to make mistakes. Nothing in this exercise touches your real repo at all.

**Where you should be:** the `~/git-playground` repo from Lesson 2, on branch `main` with everything committed (`git status` says "working tree clean" — that phrase is git's name for a clean working directory). Phase 3 also uses the remote setup from Lesson 7 (GitHub Option A or bare-repo Option B) plus the second clone `~/git-playground-2`. If you deleted the playground, rebuild a minimal one:

```bash
mkdir -p ~/git-playground && cd ~/git-playground
git init
mkdir -p inbox projects/trip
echo "idea" > inbox/idea.md
printf "Day 1: arrive\nDay 2: museum\nDay 3: beach\n" > projects/trip/plan.md
git add .
git commit -m "capture: starter notes"
```

### Phase 1 — a clean rebase, and seeing the IDs change

1. Create a branch and make two commits on it:

   ```bash
   cd ~/git-playground
   git switch main
   git switch -c rebase-practice
   echo "- pack sunscreen" >> projects/trip/plan.md
   git add projects/trip/plan.md
   git commit -m "capture: packing reminder"
   echo "hotel: Seaside Inn" > projects/trip/hotel.md
   git add projects/trip/hotel.md
   git commit -m "capture: hotel choice"
   ```

2. Now move `main` forward too, so the graph forks:

   ```bash
   git switch main
   echo "budget: 900 total" > projects/trip/budget.md
   git add projects/trip/budget.md
   git commit -m "capture: trip budget"
   ```

3. Look at the fork, and **write down the two hashes on `rebase-practice`** — you will want them in a minute:

   ```bash
   git log --oneline --graph --all
   ```

   ```text
   * 5df91d1 (HEAD -> main) capture: trip budget
   | * 7f16680 (rebase-practice) capture: hotel choice
   | * 1ecb15c capture: packing reminder
   |/
   * 43b75e8 ...older commits from earlier lessons...
   ```

   (Your hashes and older history will differ — the fork shape is what matters.)

4. Rebase the branch onto the new `main`:

   ```bash
   git switch rebase-practice
   git rebase main
   ```

   ```text
   Successfully rebased and updated refs/heads/rebase-practice.
   ```

5. Look again:

   ```bash
   git log --oneline --graph --all
   ```

   ```text
   * 7683e39 (HEAD -> rebase-practice) capture: hotel choice
   * 1b18a57 capture: packing reminder
   * 5df91d1 (main) capture: trip budget
   * 43b75e8 ...older commits...
   ```

   Compare with the hashes you wrote down: `1ecb15c` became `1b18a57`, `7f16680` became `7683e39`. **Same messages, same changes, new IDs** — you just watched rebase make new copies. Note that `5df91d1` kept its ID: only replayed commits are rewritten.

6. Collect the payoff. Because `rebase-practice` now sits directly on top of `main`, merging it is a **fast-forward** (Lesson 6) — main's sticky note just slides forward, no merge commit:

   ```bash
   git switch main
   git merge rebase-practice
   git branch -d rebase-practice
   ```

**Checkpoint:** `git log --oneline --graph` shows one straight line — budget, packing, hotel stacked on top of each other with no fork and no merge commit — and `git status` is clean on `main`.

### Phase 2 — a conflicted rebase

1. Manufacture a conflict exactly like in Lesson 6 — two branches editing the same line:

   ```bash
   git switch -c conflict-practice
   ```

   Open `projects/trip/plan.md` in your editor and change the `Day 3: beach` line to `Day 3: hiking in the hills`. Then:

   ```bash
   git add projects/trip/plan.md
   git commit -m "organize: switch day 3 to hiking"
   git switch main
   ```

   Now change the **same line** on `main` to `Day 3: kayaking on the lake`, and:

   ```bash
   git add projects/trip/plan.md
   git commit -m "organize: switch day 3 to kayaking"
   ```

2. Rebase and hit the conflict:

   ```bash
   git switch conflict-practice
   git rebase main
   ```

   ```text
   Auto-merging projects/trip/plan.md
   CONFLICT (content): Merge conflict in projects/trip/plan.md
   error: could not apply 8f5a91f... organize: switch day 3 to hiking
   hint: Resolve all conflicts manually, mark them as resolved with
   hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
   ...
   Could not apply 8f5a91f... organize: switch day 3 to hiking
   ```

   Nothing is broken. Git replayed your commit, found both sides had edited the same line, and paused for your decision.

3. Ask `git status` what is going on — as always, it tells you your options:

   ```text
   interactive rebase in progress; onto bbd5a89
   ...
   You are currently rebasing branch 'conflict-practice' on 'bbd5a89'.
     (fix conflicts and then run "git rebase --continue")
     (use "git rebase --skip" to skip this patch)
     (use "git rebase --abort" to check out the original branch)

   Unmerged paths:
     (use "git add <file>..." to mark resolution)
   	both modified:   projects/trip/plan.md
   ```

   (Don't worry that the first line says "interactive" — modern git uses the same machinery for every rebase. You did nothing wrong.)

4. Practice the eject handle once, just to feel how safe it is:

   ```bash
   git rebase --abort
   git log --oneline --graph --all
   ```

   The fork is back, exactly as before the rebase, and `git status` is clean. Nothing was lost.

5. Now do it for real. Run `git rebase main` again, then open `projects/trip/plan.md`:

   ```text
   Day 1: arrive
   Day 2: museum
   <<<<<<< HEAD
   Day 3: kayaking on the lake
   =======
   Day 3: hiking in the hills
   >>>>>>> 8f5a91f (organize: switch day 3 to hiking)
   - pack sunscreen
   ```

   See the swap from the lesson: `HEAD` is **main's** version (kayaking), and the bottom side is **your** commit being replayed (hiking). Decide hiking wins: edit the file so the Day 3 line reads `Day 3: hiking in the hills`, delete all three marker lines, and save.

6. Mark it resolved and continue:

   ```bash
   git add projects/trip/plan.md
   git rebase --continue
   ```

   Your editor may open showing the commit message `organize: switch day 3 to hiking` — save and close it to accept. Then:

   ```text
   [detached HEAD a14ca80] organize: switch day 3 to hiking
    1 file changed, 1 insertion(+), 1 deletion(-)
   Successfully rebased and updated refs/heads/conflict-practice.
   ```

   (That "detached HEAD" is normal — git replays commits in the detached-HEAD state you glimpsed in Lesson 4, then reattaches your branch when it finishes.)

**Checkpoint:** `git log --oneline --graph --all` shows `conflict-practice` sitting one commit above `main`, in a straight line — no fork, no merge commit. Leave the branch parked; branches are free.

### Phase 3 — `git pull --rebase` with your two clones

This phase needs the remote setup from Lesson 7. If you skipped it, the offline version takes five commands:

```bash
git init --bare ~/fake-github/playground.git
cd ~/git-playground
git remote add origin ~/fake-github/playground.git
git push -u origin main
git clone ~/fake-github/playground.git ~/git-playground-2
```

1. On the "second computer", pull, then push up a new note:

   ```bash
   cd ~/git-playground-2
   git switch main
   git pull
   echo "note from the second computer" > inbox/from-computer-2.md
   git add inbox/from-computer-2.md
   git commit -m "capture: note from second computer"
   git push
   ```

2. Back on the first computer — **without pulling first** — make a local commit, so both sides have moved:

   ```bash
   cd ~/git-playground
   git switch main
   echo "one more thought" >> inbox/idea.md
   git add inbox/idea.md
   git commit -m "distill: expand idea"
   ```

3. Sync with a rebase instead of a merge:

   ```bash
   git pull --rebase
   ```

   ```text
   remote: Enumerating objects: 4, done.
   ...
   From https://github.com/YOUR-USERNAME/git-playground
      f0e1d2c..e891b0e  main       -> origin/main
   Successfully rebased and updated refs/heads/main.
   ```

   (Option B's output is shorter — the last line is the one that matters.)

4. Inspect the result:

   ```bash
   git log --oneline -6
   ```

   ```text
   9d8e7f6 (HEAD -> main) distill: expand idea
   8c7d6e5 organize: switch day 3 to kayaking
   7c6d5e4 capture: hotel choice
   6b5c4d3 capture: packing reminder
   5a4b3c2 capture: trip budget
   e891b0e (origin/main) capture: note from second computer
   ```

   Every one of your unpushed commits was replayed on top of the second computer's commit — and every one has a new ID (compare with your Phase 1 hashes). No merge commit anywhere. That is `pull --rebase` doing its quiet, tidy work — and it stayed inside the golden rule, because the only commits it rewrote were ones you had never pushed.

   (If you rebuilt the remote with the five-command fallback above, you pushed everything just moments ago — so only `distill: expand idea` was unpushed, and your log shows just that one commit above `origin/main`. Same principle, shorter list.)

5. Finish the sync:

   ```bash
   git push
   ```

**Checkpoint:** `git status` says `Your branch is up to date with 'origin/main'.`, and `git log --oneline --graph` is one straight line with your local commits stacked above `capture: note from second computer`.

## Common pitfalls

- **Rebasing from the wrong branch.** You stand *on* the branch being rewritten: `git rebase main` means "replay *my current branch* onto main." Standing on `main` and running `git rebase my-branch` rewrites `main` — the opposite of what you wanted. Check `git status` before you rebase.
- **Panicking when the hashes change.** New IDs after a rebase are not corruption — they are the whole point. Rebase makes new copies; expect every replayed commit to have a new fingerprint.
- **Misreading conflict markers during a rebase.** The sides are swapped compared to a merge: `<<<<<<< HEAD` is the branch you are rebasing *onto*, and the `>>>>>>>` side is your own commit. Read the commit message after `>>>>>>>` to orient yourself.
- **Running `git rebase --continue` before `git add`.** Git will refuse and remind you that unresolved files remain. The order is always: fix the file, `git add` it, *then* `--continue`.
- **Rebasing something you already pushed, then force-pushing to "fix" the rejected push.** That is the golden-rule violation in the wild. If the push is rejected after a rebase, stop — you probably rebased shared commits. When in doubt, merge instead; it never rewrites anything.

## Recap

- **Rebase replays your commits on top of a new base**, producing a straight-line history instead of a merge-commit diamond.
- Rebase **creates new copies with new IDs** and moves your branch's sticky note onto them; the old commits are abandoned (and recoverable for a while — see Lesson 10).
- Conflicts during a rebase arrive **one commit at a time**: fix the file, `git add`, `git rebase --continue` — and `git rebase --abort` always gets you home safely.
- `git pull --rebase` = fetch + replay your unpushed commits on top of `origin/main` — a tidy sync default for a solo notes repo, optionally made permanent with `git config --global pull.rebase true`.
- **The golden rule: never rebase commits you have already pushed or shared.** Local-only rebases, `pull --rebase`, and GitHub's "Rebase and merge" button are all safe; when in doubt, merge.

## Check yourself

1. After a successful `git rebase main` on your feature branch, do the branch's commits keep their IDs? Why or why not?

   <details><summary>Answer</summary>No. Rebase creates new copies of each commit on top of main, and since a commit's ID is a fingerprint of its content including its parent, every replayed commit gets a new ID. The old commits are abandoned — nothing points at them anymore.</details>

2. You are halfway through a rebase, conflicts are piling up, and you just want everything back the way it was. What do you run, and what do you lose?

   <details><summary>Answer</summary>`git rebase --abort`. You lose nothing — it restores the branch exactly as it was before the rebase started. It is completely safe.</details>

3. Why is rebasing commits you have already pushed to GitHub a bad idea?

   <details><summary>Answer</summary>Other copies of the repo — GitHub, your other clones, Claude's sessions — still hold the old commit IDs. Rebasing replaces them with new IDs locally, creating two disagreeing versions of history. Git rejects your next push, and forcing it through would overwrite history others depend on.</details>

4. What two operations does `git pull --rebase` combine, and how does its result differ from plain `git pull`?

   <details><summary>Answer</summary>It combines `git fetch` (update the remote-tracking branch `origin/main`) with `git rebase` (replay your unpushed local commits on top of it). Plain `git pull` fetches then merges, which creates a merge commit when both sides have moved; `pull --rebase` leaves a straight line with no merge commit.</details>

5. During a rebase conflict, which version of the file sits under `<<<<<<< HEAD`?

   <details><summary>Answer</summary>The version from the branch you are rebasing onto (for example, main's version) — the opposite of a merge conflict, where HEAD is your own branch. Your commit's version is on the `>>>>>>>` side, labeled with its commit message.</details>

**Next:** [Lesson 10 — Fixing Mistakes](10-fixing-mistakes.md)
