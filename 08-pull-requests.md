# Lesson 8: Pull Requests — the GitHub Workflow

> **Module C — GitHub & Syncing** · Lesson 8 of 12 · ~45 min
> Prerequisites: Lesson 7 (Remotes — Syncing with GitHub)

## What you'll learn

- What a **pull request (PR)** actually is — and why it's a GitHub feature, not a git one
- What really happens, step by step, when you ask claude.ai to change a note and click **Merge**
- How to open a pull request yourself, from your own terminal
- What the three GitHub merge buttons — **Create a merge commit**, **Squash and merge**, **Rebase and merge** — each do to your commit graph
- How to clean up after a merged PR, on GitHub and on your laptop

## A pull request is a GitHub feature, not a git one

You've been merging pull requests for months — every time Claude changes a note and you click the green button. Time to open the hood. A **pull request (PR)** is a request, hosted on GitHub, that says: **"Please merge branch X into `main`. Here's exactly what would change — let's look at it, discuss it, and then click Merge."**

Here's the part that surprises people: **a pull request is not part of git.** Nothing you've learned in Lessons 1–7 knows what a PR is; it isn't stored in your `.git` folder, and no everyday git command creates one. A PR lives on GitHub's servers, alongside the copy of your repository that GitHub hosts. GitLab calls the same thing a "merge request" — arguably a clearer name, since merging is what you're being asked to approve.

What *is* ordinary git is the branch underneath. Remember from Lesson 5 that a **branch** is a *movable sticky note* pointing at one commit. A PR simply wraps a pushed branch in a nice package:

- a **title** and **description** — why this change exists
- the **base** branch (usually `main`, the branch the changes would go *into*) and the **compare** branch (the branch the changes come *from*)
- the **"Files changed" tab** — the **diff**, the line-by-line comparison: red `-` lines removed, green `+` lines added
- a **Conversation tab** for comments
- and the **Merge button**, which performs a real merge on GitHub's copy of the repo — the same operation you did by hand in Lesson 6

Strip the PR away and you could do all of it yourself with `git merge`. The PR adds the review step, the discussion, and a permanent record of *why* the change happened.

## Decoding your claude.ai workflow

Let's replay your normal routine — "hey Claude, add that recipe to my inbox" — with everything you now know. Recall from Lesson 7 that a **remote** is just another copy of the repository on a different computer, and **origin** is the default nickname for the GitHub copy. Here is what actually happens:

1. **You ask claude.ai** to change a note in your second brain.
2. **Claude clones the repository** from GitHub into its own temporary workspace — a full copy with all history, like any clone.
3. **Claude creates a new branch** (you've seen the names: `claude/add-recipe-xyz`) and makes one or more ordinary commits on it. Each commit is a *snapshot* of the whole project — like a save point in a video game.
4. **Claude pushes that branch to GitHub** — the same `git push` you learned in Lesson 7.
5. **Claude opens a pull request**: branch `claude/add-recipe-xyz` into base `main`.
6. **You read the "Files changed" tab** — that's you reviewing the diff.
7. **You click Merge.** GitHub performs the merge *on its own copy* of the repository. GitHub's `main` sticky note moves forward.
8. **Your laptop clone knows nothing about any of this** until you run `git pull`. GitHub's `main` moved; your local `main` and your remote-tracking branch `origin/main` are still where they were.
9. **Claude's workspace is thrown away.** Next session, Claude clones fresh from GitHub — so it always starts from whatever `main` is *now*.

```mermaid
sequenceDiagram
  participant You
  participant Claude as claude.ai
  participant GitHub
  participant Laptop as Your laptop
  You->>Claude: Please add the recipe to my inbox
  Claude->>GitHub: Clone the repository
  Claude->>Claude: Commit on branch claude/add-recipe-xyz
  Claude->>GitHub: Push branch and open a pull request
  GitHub->>You: PR appears with the diff
  You->>GitHub: Review Files changed and click Merge
  GitHub->>GitHub: Merge the branch into main
  Laptop->>GitHub: git pull
  GitHub->>Laptop: New commits arrive on local main
```

*The full life of one Claude PR. Notice the last two arrows: your laptop only learns about the merge when you pull.*

Steps 8 and 9 are why the whole system stays consistent. **GitHub is the single meeting point**; Claude always re-clones from it, and your laptop syncs with it. This is also why the golden habit from Lesson 7 — *pull before you start* — matters so much for you specifically: Claude merges PRs into GitHub's `main` while your laptop sleeps, so your laptop is often behind.

## Opening a pull request yourself

You can do exactly what Claude does, from your terminal. The recipe has only three git steps, and you already know all of them:

```mermaid
flowchart LR
  A["git switch -c my-branch"] --> B["edit files and commit"]
  B --> C["git push -u origin my-branch"]
  C --> D["open the PR link from the push output"]
  D --> E["review and merge on GitHub"]
  E --> F["git switch main, then git pull"]
```

*Your own PR pipeline: three terminal commands, then a short visit to the browser.*

Branch, commit, push — and here's the delightful part. **When you push a new branch to GitHub, git's output includes a ready-made link for creating the PR:**

```bash
git push -u origin add-packing-list
```

```text
Enumerating objects: 8, done.
...
remote:
remote: Create a pull request for 'add-packing-list' on GitHub by visiting:
remote:      https://github.com/YOUR-USERNAME/git-playground/pull/new/add-packing-list
remote:
To https://github.com/YOUR-USERNAME/git-playground.git
 * [new branch]      add-packing-list -> add-packing-list
branch 'add-packing-list' set up to track 'origin/add-packing-list'.
```

The `remote:` lines are messages from GitHub itself, relayed through git. Open that URL in your browser and you land on the **"Open a pull request"** page: base `main` ← compare `add-packing-list`, a title box (pre-filled from your branch or commit), and a description box. Write a sentence about *why*, click **Create pull request**, and you've done what Claude does every day.

(For later: the GitHub CLI you may have installed in Lesson 2 can do this without a browser — `gh pr create` walks you through it. Nice to know, not needed.)

## The three merge buttons

When you click the arrow next to the green merge button on a PR, GitHub offers three strategies. They all get your changes into `main`, but **they draw different shapes in your commit graph** — the DAG from Lesson 4. Start from this situation, the one every PR is in just before you merge:

```mermaid
gitGraph
  commit id: "trip-plan"
  commit id: "packing-v1"
  branch add-packing-list
  checkout add-packing-list
  commit id: "P1"
  commit id: "P2"
```

*Before merging: the PR branch `add-packing-list` carries two commits, `P1` and `P2`, that `main` doesn't have yet.*

### Create a merge commit

This is the merge you did by hand in Lesson 6: GitHub creates a **merge commit** with two parents, joining the branch into `main`. (GitHub always creates one here, even when a fast-forward would have been possible.)

```mermaid
gitGraph
  commit id: "trip-plan"
  commit id: "packing-v1"
  branch add-packing-list
  checkout add-packing-list
  commit id: "P1"
  commit id: "P2"
  checkout main
  merge add-packing-list id: "M"
```

*After "Create a merge commit": `P1` and `P2` are kept exactly as they were, plus a new merge commit `M` — the diamond shape.*

**True history, nothing rewritten.** Every commit from the PR survives, IDs intact, as real ancestors of `main`. The cost: after many PRs, your history fills with merge-commit diamonds, which makes `git log` busier.

### Squash and merge

**Squash and merge crushes all the PR's commits into ONE brand-new commit on `main`.** GitHub takes the final state of the branch, applies it to `main` as a single snapshot, and pre-fills the message with the PR title and number, like `Add packing list items (#7)`.

```mermaid
gitGraph
  commit id: "trip-plan"
  commit id: "packing-v1"
  commit id: "S"
```

*After "Squash and merge": `main` gains one new commit `S` containing everything from `P1` and `P2` combined. `P1` and `P2` themselves are nowhere in `main`'s history.*

Tidy, readable history — one PR, one commit. The trade-off: you lose the step-by-step granularity of the branch's individual commits. And note something subtle that will matter in a few minutes: because `S` is a *new* commit, **the PR branch's original commits are NOT ancestors of `main`**. That's precisely why deleting the branch after a squash is fine — its content lives on in `S` even though its commit IDs don't.

### Rebase and merge

**Rebase and merge replays the PR's commits one by one on top of `main`** — no merge commit, no squashing, just a straight line, as if the branch had been written on top of today's `main` all along.

```mermaid
gitGraph
  commit id: "trip-plan"
  commit id: "packing-v1"
  commit id: "P1-copy"
  commit id: "P2-copy"
```

*After "Rebase and merge": each commit is replayed onto `main` as a copy with a NEW ID — a straight line, no diamond.*

The replayed commits are **copies with new IDs**, even when their content is unchanged. Why replaying creates copies — and when rewriting history is safe versus dangerous — is exactly what Lesson 9 is about; this button is the gentle preview.

### Which one should you use?

For a personal notes repo, **any of the three is genuinely fine** — this is a style choice, not a correctness one. **Squash and merge** keeps history tidiest (one commit per PR, easy to read in `git log`), and it suits Claude's PRs well since you usually care about *what changed*, not Claude's internal commit steps. Whatever you pick, **be consistent** — a history that's half diamonds and half squashes is the hardest kind to read. GitHub remembers your last choice on the green button, which helps.

## After the merge: tidy up everywhere

A merged PR leaves leftovers in three places. Cleaning them up takes under a minute.

**On GitHub:** right after merging, the PR page shows a **Delete branch** button. Click it. The branch's job is done — and if you squashed, its commits aren't even ancestors of `main`, so keeping the branch buys you nothing.

**On your laptop, get the merge:**

```bash
git switch main
git pull
```

**Then prune your remote-tracking branches.** From Lesson 7, `origin/add-packing-list` is your local, read-only bookmark of where that branch was on GitHub. Deleting the branch on GitHub does *not* delete your bookmark — over time, stale `origin/claude/...` bookmarks pile up. **`git fetch --prune` fetches and also deletes every remote-tracking branch whose real branch is gone from GitHub:**

```bash
git fetch --prune
```

```text
From https://github.com/YOUR-USERNAME/git-playground
 - [deleted]         (none)     -> origin/add-packing-list
```

**Finally, delete the local branch — with one wrinkle.** `git branch -d` is the safe delete from Lesson 5: it refuses to delete a branch whose commits aren't merged anywhere. But after **Squash and merge** (or **Rebase and merge**), `main` contains *copies* of your work, not the original commits — so as far as git can tell, the branch is unmerged, and `-d` refuses:

```text
error: the branch 'add-packing-list' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D add-packing-list'
```

This is the one legitimate everyday use of the force-delete you were warned about in Lesson 5. **You** know the content made it into `main` — you watched GitHub merge it — so `git branch -D add-packing-list` is safe *here*. (Only after **Create a merge commit** are the original commits true ancestors of `main`, letting plain `-d` succeed.) When in doubt, check the PR on GitHub says "Merged" before using `-D`.

## The commands

| Command | What it does |
|---------|--------------|
| `git fetch --prune` | Fetch, and delete remote-tracking branches whose branch was deleted on GitHub |
| `git branch -D <branch>` | Force-delete a local branch — legitimate after a squash-merged PR you've verified on GitHub |
| `gh pr create` | (Optional, GitHub CLI) open a pull request from the terminal instead of the browser |

## Try it

**This exercise needs real GitHub** — pull requests are a GitHub feature, and a bare repo on your disk has no web pages and no Merge button. If you used Option B (the fake GitHub) in Lesson 7, read along here and come back after creating a real scratch repo; nothing later depends on skipping this.

**Where you should be:** the `~/git-playground` repo, connected to a GitHub repo as `origin` (Lesson 7, Option A). If it isn't connected yet: create a free repo named `git-playground` on github.com (green **New** button, no README), then:

```bash
cd ~/git-playground
git remote add origin https://github.com/YOUR-USERNAME/git-playground.git
git push -u origin main
```

### Part A — branch, push, open the PR

1. Start clean and in sync on `main`:

   ```bash
   cd ~/git-playground
   git switch main
   git pull
   git status
   ```

   `git status` should end with `nothing to commit, working tree clean`.

2. Create the PR branch and make **two** commits on it (two, so the squash later has something to squash):

   ```bash
   git switch -c add-packing-list
   printf -- '- sunscreen\n' >> projects/trip/packing.md
   git add projects/trip/packing.md
   git commit -m "capture: add sunscreen to packing list"
   printf -- '- travel adapter\n' >> projects/trip/packing.md
   git add projects/trip/packing.md
   git commit -m "capture: add travel adapter to packing list"
   ```

   (The `printf` lines each append one line of text to the end of `projects/trip/packing.md` — that's what `>>` does — creating the file first if it doesn't exist yet. The `--` just tells `printf` that `- sunscreen` is text to write, not an option.)

3. Write down your two commit IDs — you'll go looking for them after the squash:

   ```bash
   git log --oneline -2
   ```

   ```text
   b2c3d4e (HEAD -> add-packing-list) capture: add travel adapter to packing list
   a9b8c7d capture: add sunscreen to packing list
   ```

4. Push the branch and watch for the gift in the output:

   ```bash
   git push -u origin add-packing-list
   ```

   ```text
   Enumerating objects: 8, done.
   ...
   remote:
   remote: Create a pull request for 'add-packing-list' on GitHub by visiting:
   remote:      https://github.com/YOUR-USERNAME/git-playground/pull/new/add-packing-list
   remote:
   To https://github.com/YOUR-USERNAME/git-playground.git
    * [new branch]      add-packing-list -> add-packing-list
   branch 'add-packing-list' set up to track 'origin/add-packing-list'.
   ```

5. Open that URL in your browser. On the **Open a pull request** page, check the top line reads base: `main` ← compare: `add-packing-list`. Title it `Add packing list items`, write one sentence of description, and click **Create pull request**.

6. Review your own work like you review Claude's: open the **Files changed** tab and find your two green `+` lines. Peek at the **Commits** tab too — both commits are there.

**Checkpoint:** the PR page is open on GitHub, shows "wants to merge 2 commits into `main` from `add-packing-list`", and **Files changed** shows `- sunscreen` and `- travel adapter` as added lines.

### Part B — squash-merge it, then watch what squash did

1. On the PR page, click the arrow on the green button and choose **Squash and merge**, then click it. GitHub pre-fills the message as `Add packing list items (#1)` — keep it and click **Confirm squash and merge**.

2. Click the **Delete branch** button that appears.

3. Back in the terminal, sync `main`:

   ```bash
   git switch main
   git pull
   ```

   ```text
   remote: Enumerating objects: 5, done.
   ...
   From https://github.com/YOUR-USERNAME/git-playground
      9c8d7e6..9f8e7d6  main       -> origin/main
   Updating 9c8d7e6..9f8e7d6
   Fast-forward
    projects/trip/packing.md | 2 ++
    1 file changed, 2 insertions(+)
   ```

4. Now the detective work — look for your branch commits:

   ```bash
   git log --oneline -3
   ```

   ```text
   9f8e7d6 (HEAD -> main, origin/main) Add packing list items (#1)
   9c8d7e6 Merge branch 'main' of https://github.com/YOUR-USERNAME/git-playground
   1a2b3c4 capture: gift idea
   ```

   **Neither `a9b8c7d` nor `b2c3d4e` is there.** The squash created one brand-new commit, `9f8e7d6`, containing both changes. Your two originals are not part of `main`'s history — seen with your own eyes.

5. Prune the stale remote-tracking bookmark:

   ```bash
   git fetch --prune
   ```

   ```text
   From https://github.com/YOUR-USERNAME/git-playground
    - [deleted]         (none)     -> origin/add-packing-list
   ```

6. Try the safe delete on the local branch — and meet the expected refusal:

   ```bash
   git branch -d add-packing-list
   ```

   ```text
   error: the branch 'add-packing-list' is not fully merged
   hint: If you are sure you want to delete it, run 'git branch -D add-packing-list'
   ```

   Git can't see your commits inside `main` (the squash commit is a different commit), so it protects you. You verified the PR says "Merged" on GitHub, so force-delete is safe here:

   ```bash
   git branch -D add-packing-list
   ```

   ```text
   Deleted branch add-packing-list (was b2c3d4e).
   ```

**Checkpoint:** `git log --oneline -3` shows `Add packing list items (#1)` at the top of `main`; `git branch` no longer lists `add-packing-list`; `git branch -r` (same listing, but of your remote-tracking bookmarks — the `origin/...` ones) no longer lists `origin/add-packing-list`; `git status` says your branch is up to date with `origin/main`.

### Part C (bonus) — your next real Claude PR, with new eyes

Entirely **read-only and safe** — this is your normal routine, done consciously. Next time you ask claude.ai to change something in your real second brain:

1. On the PR page, identify the **compare branch** (a `claude/...` name) and the **base** (`main`).
2. Read the **Files changed** tab before merging — you now know you're reviewing a diff between two snapshots.
3. Click the arrow on the merge button and **choose your merge method on purpose** instead of taking the default. Squash and merge is a fine standing choice for a notes repo.
4. If you cloned your second brain in Lesson 2: afterwards, run `git pull` in it and watch the merge arrive on your laptop.

**Checkpoint:** you can name, for a real PR, its branch, its base, the merge method you chose, and why.

## Common pitfalls

- **Expecting the laptop to know about a merged PR.** Clicking Merge changes *GitHub's* copy only. Nothing on your laptop moves until you sync: `git fetch` updates the `origin/main` bookmark (but leaves your local `main` alone), and `git pull` brings your local `main` forward too. If a note you merged "isn't there", you probably just haven't pulled.
- **Committing on `main` and then looking for a PR button.** A PR needs a branch that differs from the base. If you commit straight to `main` and push, there's nothing to request — the change is simply in. Branch first when you want the review step.
- **Panicking when `git branch -d` refuses after a squash.** That refusal is expected, not a sign you broke something: `main` holds a *copy* of your work, so git can't prove the branch is merged. Confirm the PR shows "Merged" on GitHub, then `git branch -D` it.
- **Reusing an old PR branch for new work.** After the merge, that sticky note points at stale history. Delete it and start every new piece of work with a fresh `git switch -c` from a freshly pulled `main`.
- **Mixing merge buttons at random.** All three are correct, but alternating between them makes `git log` needlessly confusing. Pick one — squash is a good default here — and stick with it.

## Recap

- A **pull request** is a GitHub feature wrapped around an ordinary git branch: the diff, a discussion, and a Merge button that performs a real merge on GitHub's copy.
- Your claude.ai routine is: clone → branch → commit → push → PR → you review the diff → Merge on GitHub → your laptop catches up via `git pull`.
- To make your own PR: `git switch -c`, commit, `git push -u origin <branch>`, then open the **Create a pull request** link that git prints.
- The three merge buttons: **Create a merge commit** (true history, diamond shape), **Squash and merge** (one new commit per PR, tidy, originals not ancestors of `main`), **Rebase and merge** (replayed copies, straight line — Lesson 9 explains).
- Clean up after merging: **Delete branch** on GitHub, then locally `git pull`, `git fetch --prune`, and delete the branch — expect to need `-D` after a squash.

## Check yourself

1. True or false: `git merge` and clicking a PR's Merge button on GitHub are completely unrelated operations.

   <details><summary>Answer</summary>
   False. The Merge button performs a real git merge on GitHub's copy of the repository — the same operation you ran by hand in Lesson 6. The PR itself (title, discussion, review) is the GitHub-only wrapper around it.
   </details>

2. You click Merge on one of Claude's PRs, then run `git log` on your laptop — the change isn't there. What happened, and what do you run?

   <details><summary>Answer</summary>
   Nothing is wrong. The merge happened on GitHub's copy of the repo; your laptop clone doesn't learn about it until you sync. Run `git pull` on `main` (or `git fetch` first if you want to look before merging it in).
   </details>

3. A PR contains commits `a9b8c7d` and `b2c3d4e`. You click **Squash and merge**. What lands on GitHub's `main`, and are those two commits ancestors of `main` afterwards?

   <details><summary>Answer</summary>
   One brand-new commit containing the combined changes (with a message like the PR title plus the PR number). The two original commits are not ancestors of `main` — their content survives in the squash commit, but their IDs appear nowhere in `main`'s history.
   </details>

4. After squash-merging your PR and pruning, `git branch -d add-packing-list` refuses with "not fully merged". Is something broken, and what should you do?

   <details><summary>Answer</summary>
   Nothing is broken. Because the squash created a new commit, git can't see the branch's original commits inside `main`, so the safe delete refuses. Verify the PR shows "Merged" on GitHub, then run `git branch -D add-packing-list`.
   </details>

5. Which merge button produces the diamond shape from Lesson 6, and which produces a perfectly straight line without combining commits?

   <details><summary>Answer</summary>
   **Create a merge commit** produces the diamond — a merge commit with two parents. **Rebase and merge** produces the straight line, by replaying each PR commit onto `main` as a copy with a new ID.
   </details>

**Next:** [Lesson 9 — Rebasing — Rewriting History](09-rebasing.md)
