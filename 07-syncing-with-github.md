# Lesson 7: Remotes — Syncing with GitHub

> **Module C — GitHub & Syncing** · Lesson 7 of 12 · ~50 min
> Prerequisites: Lesson 6 (Merging and Merge Conflicts)

## What you'll learn

- What a **remote** is, and who this `origin` character is that git keeps mentioning
- The three copies of your second brain — laptop, GitHub, Claude — and why GitHub is the hub
- What `origin/main` really is (a bookmark), and why `git fetch` is the safest command in git
- The three sync verbs — `git fetch`, `git pull`, `git push` — and exactly what each one moves
- How to read "ahead 1, behind 2" in `git status`, and what to do when a push gets **rejected**
- The golden daily habit that prevents almost every sync headache

## A remote is another copy with a nickname

So far, everything has happened on one computer — git never once needed the internet. Now we connect your local world to GitHub, and the connecting concept is the **remote**:

> A **remote** is just another copy of the repository on a different computer; **origin** is the default nickname for the GitHub copy.

That's genuinely all it is: **a remote is a nickname plus a URL**, saved in your repo's configuration. When you `git clone` a repo (Lesson 2), git automatically saves the URL you cloned from under the nickname `origin` — which is why every git tutorial on earth talks about `origin` as if you'd been introduced. Now you have been.

You can see your remotes any time:

```bash
git remote -v
```

```text
origin  https://github.com/YOUR-USERNAME/second-brain.git (fetch)
origin  https://github.com/YOUR-USERNAME/second-brain.git (push)
```

One remote, listed twice: the `(fetch)` URL is where git downloads from, the `(push)` URL is where it uploads to — virtually always the same. Read it as "origin points at this GitHub repo."

Your playground repo was born with `git init`, not `git clone`, so it currently has **no remotes** — `git remote -v` prints nothing there. In the exercise you'll connect it yourself with `git remote add origin <url>`, which is exactly what "save a nickname for this URL" sounds like.

## The three copies of your second brain

Remember from Lesson 1: git is **distributed** — every clone contains the FULL history, and the copies are equals that sync. For your second brain, there are three players:

1. **GitHub's copy** — the one at `github.com`. It's always on, so everyone treats it as the meeting point: the hub.
2. **Your laptop's copy** — the clone from Lesson 2. Full history, works offline, syncs with the hub when you say so.
3. **Claude's copy** — when you ask claude.ai to edit a note, it clones the repo fresh for that session, commits on a branch, pushes the branch to GitHub, and opens a **pull request (PR)** — a "please merge this" request that lives on GitHub (PRs get their own lesson next). When the session ends, Claude's copy evaporates; GitHub keeps the branch and the PR.

```mermaid
flowchart TD
    GH["GitHub copy - the hub"]
    LT["Your laptop clone"]
    CL["Claude's session copy"]
    LT -->|git push| GH
    GH -->|git fetch or git pull| LT
    GH -->|fresh clone each session| CL
    CL -->|pushes a branch, opens a PR| GH
```

*Three full copies of the repo. Nothing syncs automatically — every arrow is an explicit action.*

Notice what's **not** in that picture: automatic syncing. **Git never moves commits between computers on its own.** If you click Merge on a Claude PR tonight, GitHub's `main` moves — and your laptop's `main` stays put until you explicitly pull. That gap between copies is normal, and managing it is this whole lesson.

## origin/main — your bookmark of GitHub

Here's the question that makes remotes click: *how does your laptop know what's on GitHub?* It can't peek across the internet every time you type `git status` — you might be offline. Instead, git keeps local notes.

For each branch on the remote, your repo keeps a **remote-tracking branch** — for example `origin/main`, meaning "the `main` branch on the remote named `origin`." Read it as: **your local, read-only bookmark of where `main` was on GitHub the last time you two talked.** It's a sticky note like any branch, but *you* never move it directly — git updates it whenever you actually contact the remote.

The command that updates the bookmarks is `git fetch`:

- It contacts the remote and **downloads any commits you don't have yet** into `.git`.
- It **moves your `origin/*` bookmarks** to match where the remote's branches are now.
- It touches **nothing else** — not your `main`, not your working directory, not your staging area.

**That makes `git fetch` 100% safe, always.** It's the "check the mailbox" command: the mail is now in the house, but nothing is opened and nothing on your desk has moved. When in doubt, fetching is never the wrong move.

### Reading "ahead" and "behind"

Once the bookmark exists, `git status` compares your `main` against `origin/main` and reports the gap. There are only three possible answers, and each has one obvious move:

| `git status` says | What it means | Your move |
|--------------------|---------------|-----------|
| `ahead of 'origin/main' by 1 commit` | You have local commits GitHub doesn't | `git push` |
| `behind 'origin/main' by 2 commits, and can be fast-forwarded` | GitHub has commits you don't, and you've added nothing — pulling just slides you forward | `git pull` |
| `and 'origin/main' have diverged, and have 1 and 1 different commits each` | **Both** happened: you committed *and* GitHub moved. That's the fork shape from Lesson 6, so a pull will merge | `git pull`, resolve if asked, then `git push` |

You'll see all of these live in the exercise — including the slightly alarming-sounding "diverged," which is just git saying "both sides have news."

Here's the trap every beginner falls into once: **`git status` never contacts GitHub.** It compares two local sticky notes — `main` and the `origin/main` bookmark. If you haven't fetched since Tuesday, status is comparing against Tuesday's bookmark and will cheerfully say "up to date" while GitHub is three Claude-merges ahead. **Fresh answer = fetch first, then status.**

## fetch, pull, push — the three sync verbs

### `git pull` = fetch + merge

`git pull` is not a third fundamental thing — **it's `git fetch` followed immediately by `git merge origin/main` into your `main`**. Check the mailbox, then open the mail. Everything from Lesson 6 applies directly:

- If your `main` hasn't moved since you last synced (the usual case), the merge is a **fast-forward**: your `main` sticky note slides up to where `origin/main` now is, files update, no new commit.
- If both sides have new commits, it's a real merge — possibly with a merge commit, possibly (rarely, for a solo notes repo) with a conflict, which you now know how to resolve.

(There's also `git pull --rebase`, which replays *your* new commits on top of what GitHub has instead of merging — hold that thought until Lesson 9.)

```mermaid
sequenceDiagram
    participant Laptop
    participant GitHub
    Laptop->>GitHub: git fetch
    GitHub-->>Laptop: here are the new commits
    Note over Laptop: bookmark origin/main updated - your files untouched
    Laptop->>GitHub: git pull
    GitHub-->>Laptop: here are the new commits
    Note over Laptop: fetch happens first, then merge into main - your files update
```

*Fetch stops after updating the bookmark; pull continues on to merge the new commits into your `main`.*

### `git push` — publish your commits

`git push` is the opposite direction: **upload your new commits and move the remote's branch forward** to match yours. Before a push, your local picture looks like this (Lesson 4 reminder: arrows point from child commit to parent):

```mermaid
flowchart LR
    N(("e4f5a6b")) --> O(("a1b2c3d"))
    M["main"] --> N
    OM["origin/main"] --> O
```

*Circles are commits (the arrow between them points to the parent); boxes are sticky notes pointing at commits. Your `main` is one commit ahead of the `origin/main` bookmark — status says "ahead by 1".*

After `git push`, the commit exists on GitHub, GitHub's `main` points at it, and your bookmark updates to match:

```mermaid
flowchart LR
    N(("e4f5a6b")) --> O(("a1b2c3d"))
    M["main"] --> N
    OM["origin/main"] --> N
```

*After the push, GitHub's `main` — and your bookmark of it — has caught up to your `main`. Status: "up to date".*

### When a push is rejected — git protecting you

A push only succeeds if the remote branch can **fast-forward** to your commit — that is, if your history simply *extends* what GitHub already has. If GitHub's `main` has commits you don't (say, you merged a Claude PR from your phone this morning), git refuses:

```text
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/YOUR-USERNAME/git-playground.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. ...
```

(Depending on whether you've fetched recently, the label in parentheses is `fetch first` or `non-fast-forward` — same situation, same cure. And "refs" is git-speak for branch and tag pointers — the ref git refused to move here is `main`.)

**This is not git failing — it's git protecting you**: blindly accepting your push would throw away GitHub's newer commits. The cure is always the same three-step dance:

1. `git pull` — bring GitHub's commits into your `main` (fast-forward or merge).
2. Resolve a conflict if one appears (Lesson 6 skills).
3. `git push` — now your history extends GitHub's, so it sails through.

### `-u`: introducing a branch to the remote

The very first time you push a branch the remote has never seen, use:

```bash
git push -u origin main
```

The `-u` (long form `--set-upstream`) does the push **and** links your local branch to the remote one — the remote branch becomes your local branch's **upstream** (the branch your work flows up into). That link is also what powers the ahead/behind line: it's how `git status` knows *which* remote branch to measure your `main` against. From then on, plain `git push` and `git pull` on that branch need no arguments. You do this once per branch; cloning sets up the link automatically, which is why your second-brain clone never needed it.

One honesty note carried over from Lesson 5: **`git push` does not send tags by default.** Push one with `git push origin <tagname>`, or all with `git push --tags`.

## The golden habit

Everything above compresses into one daily rule:

> **Pull before you start. Push when you stop.**

This matters *extra* for you, because you're never really working alone — **Claude merges PRs into GitHub's `main` while your laptop is asleep**, so a laptop that just woke up is almost always behind. Pull first and you start from the latest notes; push when you stop and GitHub (and Claude's next session) sees your edits. Follow the habit and rejected pushes become rare; skip it and the three-step dance is your safety net — annoying, never dangerous.

## The commands

| Command | What it does |
|---------|--------------|
| `git remote -v` | List remotes: each nickname and its URL |
| `git remote add origin <url>` | Save `<url>` under the nickname `origin` in this repo |
| `git fetch` | Download new commits and update `origin/*` bookmarks — changes no files, always safe |
| `git pull` | `fetch` + merge `origin/main` into `main` (fast-forward when possible) |
| `git push` | Upload your new commits; move the remote branch forward |
| `git push -u origin <branch>` | First push of a branch; `-u` links local and remote branch for future push/pull |
| `git push origin <tagname>` | Push one tag — tags don't travel with a normal push (`git push --tags` sends all) |
| `git log --oneline main..origin/main` | Show commits `origin/main` has that your `main` doesn't |
| `git log --oneline origin/main..main` | The mirror image: list *your* unpushed commits — exactly what a push would send |
| `git config pull.rebase false` | Tell git: when a pull needs reconciling, merge (Lesson 9 covers the alternative) |

## Try it

**Where you should be:** in `~/git-playground` from Lessons 2–6, on `main`, with a clean `git status`. The exact commit history doesn't matter. If you deleted the playground, rebuild a close-enough version:

```bash
mkdir -p ~/git-playground && cd ~/git-playground && git init
mkdir -p inbox projects/trip
echo "Idea: a field guide to city birds" > inbox/idea.md
echo "Day 1: arrive, drop bags, walk the old town" > projects/trip/plan.md
git add . && git commit -m "capture: seed the playground"
```

(Your hashes and messages will differ from the samples below — that's fine.) First, pick your remote:

> **Option A (recommended): real GitHub.** Create a free scratch repo to practice against. On github.com: click the **+** in the top-right corner → **New repository** → name it `git-playground` → public or private, your call → **leave "Add a README file" UNCHECKED** (the repo must be empty) → **Create repository**. GitHub then shows setup commands — the box titled *"…or push an existing repository from the command line"* is exactly what we're about to do. (It includes `git branch -M main`, which renames your branch to `main`; yours already is, so skip that line.) Pushing requires login: if you haven't yet, run `gh auth login` from Lesson 2.

> **Option B (offline): fake GitHub.** Run `git init --bare ~/fake-github/playground.git`. A **bare** repo is a repo with no working folder — just the history database — which is exactly what GitHub keeps server-side. Then use the path `~/fake-github/playground.git` everywhere the steps below use the GitHub URL. No account, no login, everything else works identically (your output just won't include the `remote:` progress lines).

### Phase 1 — connect and first push

1. **Add the remote and check it.**

   ```bash
   cd ~/git-playground
   git remote add origin https://github.com/YOUR-USERNAME/git-playground.git
   git remote -v
   ```

   ```text
   origin  https://github.com/YOUR-USERNAME/git-playground.git (fetch)
   origin  https://github.com/YOUR-USERNAME/git-playground.git (push)
   ```

2. **First push, with `-u`.**

   ```bash
   git push -u origin main
   ```

   ```text
   ...
   To https://github.com/YOUR-USERNAME/git-playground.git
    * [new branch]      main -> main
   branch 'main' set up to track 'origin/main'.
   ```

   Two things happened: your entire `main` history went up (`* [new branch]`), and the last line confirms the `-u` link — future pushes and pulls need no arguments.

3. **Admire it.** Option A: refresh the repo page on github.com — your files and full commit history are there. Option B: `ls ~/fake-github/playground.git` shows `HEAD`, `objects`, `refs`… the innards of `.git` with no working files. That's "bare."

4. **(Optional) Send a tag.** If your playground still has the `before-cleanup` tag from Lesson 5, run `git push origin before-cleanup` — the output ends with `* [new tag]  before-cleanup -> before-cleanup`.

**Checkpoint:** `git status` says `Your branch is up to date with 'origin/main'.` — the bookmark exists and matches your `main`.

### Phase 2 — the "second computer"

5. **Clone the remote again, into `~/git-playground-2`.** To practice syncing you need two clones, so we'll simulate a second computer with a second folder.

   ```bash
   cd ~
   git clone https://github.com/YOUR-USERNAME/git-playground.git git-playground-2
   ```

   You'll see the familiar `Cloning into 'git-playground-2'...` output from Lesson 2. From now on, pretend `~/git-playground` is your desk computer and `~/git-playground-2` is your travel laptop.

6. **Commit on the "second computer" and push.**

   ```bash
   cd ~/git-playground-2
   echo "Check out the botanical garden - heard it is great at dusk" > inbox/pocket-note.md
   git add inbox/pocket-note.md
   git commit -m "capture: pocket note"
   git push
   ```

   ```text
   ...
   To https://github.com/YOUR-USERNAME/git-playground.git
      e5f6a7b..c7d8e9f  main -> main
   ```

   Plain `git push` worked with no arguments because cloning set up the upstream link automatically. The `e5f6a7b..c7d8e9f` line is the remote's `main` moving from the old commit to the new one.

**Checkpoint:** Option A: `inbox/pocket-note.md` is visible on github.com. Option B: the push reported `main -> main` with no errors.

### Phase 3 — fetch, inspect, pull

7. **Back at the "desk computer" — notice the stale bookmark.**

   ```bash
   cd ~/git-playground
   git status
   ```

   ```text
   On branch main
   Your branch is up to date with 'origin/main'.
   ...
   ```

   "Up to date"?! The remote has a commit this clone has never seen — but `git status` doesn't call GitHub, it compares against the unrefreshed bookmark. Let's fix that.

8. **Fetch, then look again.**

   ```bash
   git fetch
   git status
   ls inbox
   ```

   ```text
   ...
   From https://github.com/YOUR-USERNAME/git-playground
      e5f6a7b..c7d8e9f  main       -> origin/main
   On branch main
   Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
     (use "git pull" to update your local branch)
   ```

   The fetch line says the `origin/main` bookmark moved from `e5f6a7b` to `c7d8e9f`; your `main` did not. And `ls inbox` shows **no** `pocket-note.md` — the new commit is safely inside `.git`, but fetch changed nothing in your working directory. That's the safety guarantee in action.

9. **Peek at what's new before taking it.**

   ```bash
   git log --oneline main..origin/main
   ```

   ```text
   c7d8e9f (origin/main) capture: pocket note
   ```

   The two-dot range `main..origin/main` means "commits `origin/main` can reach that `main` can't" — in plain words, *what do they have that I don't?* A handy pre-pull ritual.

10. **Pull.**

    ```bash
    git pull
    ```

    ```text
    Updating e5f6a7b..c7d8e9f
    Fast-forward
     inbox/pocket-note.md | 1 +
     1 file changed, 1 insertion(+)
     create mode 100644 inbox/pocket-note.md
    ```

    A **fast-forward**: your `main` sticky note slid up to `origin/main`, no merge commit needed. `ls inbox` now shows `pocket-note.md`.

**Checkpoint:** `git status` says up to date with `'origin/main'`, and `inbox/pocket-note.md` exists on disk in `~/git-playground`.

### Phase 4 — two-sided divergence and the rejected push

Now the main event: both "computers" commit before either syncs.

11. **On the "second computer": commit and push.**

    ```bash
    cd ~/git-playground-2
    echo "Also: the garden has evening hours on Fridays" >> inbox/pocket-note.md
    git add inbox/pocket-note.md
    git commit -m "capture: garden evening hours"
    git push
    ```

12. **On the "desk computer": commit something different — without pulling first.**

    ```bash
    cd ~/git-playground
    echo "Idea: print a mini field guide as a gift" > inbox/gift-idea.md
    git add inbox/gift-idea.md
    git commit -m "capture: gift idea"
    ```

13. **Try to push. Watch the rejection — calmly.**

    ```bash
    git push
    ```

    ```text
    To https://github.com/YOUR-USERNAME/git-playground.git
     ! [rejected]        main -> main (fetch first)
    error: failed to push some refs to 'https://github.com/YOUR-USERNAME/git-playground.git'
    hint: Updates were rejected because the remote contains work that you do not
    hint: have locally. ...
    ```

    Nothing is broken: the remote has a commit you don't, so git refuses to let you overwrite it. Begin the dance.

14. **Fetch, and see the divergence.**

    ```bash
    git fetch
    git status
    ```

    ```text
    From https://github.com/YOUR-USERNAME/git-playground
       c7d8e9f..f8a9b0c  main       -> origin/main
    On branch main
    Your branch and 'origin/main' have diverged,
    and have 1 and 1 different commits each, respectively.
      (use "git pull" if you want to integrate the remote branch with yours)
    ```

    Exactly the two-branches-diverged picture from Lesson 6 — except one "branch" lives on GitHub.

15. **Pull — and answer git's one-time question.** On modern git, a pull that finds divergence stops to ask how you want to reconcile — every time, until you set an answer:

    ```bash
    git pull
    ```

    ```text
    hint: You have divergent branches and need to specify how to reconcile them.
    hint: You can do so by running one of the following commands sometime before
    hint: your next pull:
    hint:
    hint:   git config pull.rebase false  # merge
    hint:   git config pull.rebase true   # rebase
    hint:   git config pull.ff only       # fast-forward only
    ...
    fatal: Need to specify how to reconcile divergent branches.
    ```

    Choose merge — the option you already understand (Lesson 9 makes the case for rebase; decide then). Note there's no `--global` here, so the choice applies to the playground only:

    ```bash
    git config pull.rebase false
    git pull
    ```

    Git opens your editor with a pre-written merge message like `Merge branch 'main' of https://github.com/YOUR-USERNAME/git-playground` — save and close to accept it.

    ```text
    Merge made by the 'ort' strategy.
     inbox/pocket-note.md | 1 +
     1 file changed, 1 insertion(+)
    ```

    (`ort` in that output is just the name of git's built-in merge engine — trivia, nothing you need to act on.) The two commits touched different files, so the merge was automatic. If both sides had edited the same lines, you'd get the conflict markers from Lesson 6 — resolve, `git add`, `git commit`, same as ever.

16. **Push — it sails through now.**

    ```bash
    git push
    ```

    ```text
    To https://github.com/YOUR-USERNAME/git-playground.git
       f8a9b0c..9c8d7e6  main -> main
    ```

17. **Look at the shape you made.**

    ```bash
    git log --oneline --graph -4
    ```

    ```text
    *   9c8d7e6 (HEAD -> main, origin/main) Merge branch 'main' of https://github.com/YOUR-USERNAME/git-playground
    |\
    | * f8a9b0c capture: garden evening hours
    * | 1a2b3c4 capture: gift idea
    |/
    * c7d8e9f capture: pocket note
    ```

    The diamond from Lesson 6 — this time built across two "computers." Optionally sync the second clone too: `cd ~/git-playground-2 && git pull` (a simple fast-forward).

**Checkpoint:** `git log --oneline --graph` in `~/git-playground` shows a merge commit with two parents, `git status` says up to date with `'origin/main'`, and both clones contain `inbox/gift-idea.md` and the two-line `inbox/pocket-note.md`.

## Common pitfalls

- **Trusting `git status` to know what's on GitHub.** It never touches the network — "ahead/behind" compares against the `origin/main` bookmark from your *last* fetch. Want the truth? `git fetch` first.
- **Being nervous about `git fetch`.** It changes no files, ever — it only downloads commits and moves `origin/*` bookmarks. It's the one git command you can run at any moment with zero risk.
- **Reacting to a rejected push with force.** The internet will suggest `git push --force`; it overwrites the remote's history — the exact thing the rejection protects you from. The right response is always pull, resolve, push. You won't need force anywhere in this course.
- **Forgetting `-u` on a brand-new branch's first push.** Plain `git push` stops with `fatal: The current branch <name> has no upstream branch.` — and prints the exact `git push --set-upstream origin <name>` command to run. Copy, paste, done.
- **Expecting tags to ride along with a push.** They don't. `git push origin <tagname>` (or `git push --tags`) sends them explicitly.

## Recap

- A **remote** is a nickname + URL for another copy of the repo; `origin` is the conventional nickname for the GitHub copy you cloned from. `git remote -v` shows yours.
- **`origin/main` is a remote-tracking branch** — your local, read-only bookmark of where `main` was on GitHub last time you talked. Status's "ahead/behind" compares your `main` against this bookmark, not against live GitHub.
- **`git fetch`** updates the bookmarks and downloads new commits without touching your files — always safe. **`git pull`** is fetch + merge into your `main`. **`git push`** uploads your commits and moves the remote's branch.
- A **rejected push** means GitHub has commits you don't. It's protection, not failure: pull, resolve if needed, push again.
- `git push -u origin <branch>` for a branch's first push; `-u` links local and remote so future syncs need no arguments.
- The golden habit: **pull before you start, push when you stop** — especially because Claude merges PRs into GitHub while your laptop sleeps.

## Check yourself

1. In your own words: what exactly is `origin`?

   <details><summary>Answer</summary>A nickname. It's the default name git gives to the remote you cloned from — a label saved in your repo's config that points at the GitHub copy's URL, so you can say <code>git push</code> instead of typing the URL every time.</details>

2. What's the difference between `git fetch` and `git pull`, and which one can never change your files?

   <details><summary>Answer</summary><code>git fetch</code> downloads new commits and updates the <code>origin/*</code> bookmarks but touches nothing else — it can never change your files. <code>git pull</code> is fetch <em>plus</em> merging <code>origin/main</code> into your <code>main</code>, which does update your working directory.</details>

3. `git status` says "Your branch is up to date with 'origin/main'", but you merged a Claude PR on github.com an hour ago. How can both be true?

   <details><summary>Answer</summary><code>git status</code> only compares your <code>main</code> against the local <code>origin/main</code> bookmark, which hasn't been updated since before the merge. Run <code>git fetch</code> and status will correctly report "behind".</details>

4. Your push is rejected with `! [rejected] main -> main (fetch first)`. What happened, and what are the next two commands?

   <details><summary>Answer</summary>GitHub's <code>main</code> has commits your clone doesn't (someone — maybe you, via a merged PR — updated it), so git refuses to overwrite them. Run <code>git pull</code> to integrate the remote commits (resolving a conflict if one appears), then <code>git push</code> again.</details>

5. Why does the *first* push of a new branch use `git push -u origin <branch>`, while later pushes are just `git push`?

   <details><summary>Answer</summary>The remote has never seen the branch, so you name the destination once; <code>-u</code> (<code>--set-upstream</code>) also links your local branch to the new remote branch — its upstream. After that link exists, plain <code>git push</code> and <code>git pull</code> know where to go.</details>

**Next:** [Lesson 8 — Pull Requests — the GitHub Workflow](08-pull-requests.md)
