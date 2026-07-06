# Lesson 3: Your First Commits

> **Module A — Foundations** · Lesson 3 of 12 · ~45 min
> Prerequisites: Lesson 2 (Setup and Your First Clone)

## What you'll learn

- The three places your changes live: working directory, staging area, and history
- How to read `git status` and instantly know what state every file is in
- How to stage changes with `git add` and take a snapshot with `git commit`
- How to review history with `git log` and inspect changes with `git diff`
- What makes a good commit message (and the convention your second brain already uses)
- How `.gitignore` keeps junk files out of your history

## The three places your changes live

In Lesson 2 you created the playground repo and cloned your second brain. Now comes the heart of git: **saving your work as commits**. To get there, you need one mental picture — arguably the most important diagram in this whole course.

Every change in a git repository passes through **three places**:

1. The **working directory** — the ordinary files and folders you see on disk and edit with any app. (Official git documentation also calls this the *working tree* — same thing; this course says working directory.)
2. The **staging area** — a waiting room where you assemble the *next* snapshot. (Docs also call it the *index* — again, same thing.)
3. The **repository history** — the permanent record of snapshots, stored inside the hidden `.git` folder you met in Lesson 2.

```mermaid
flowchart LR
  W["Working directory (files you edit)"] -->|git add| S["Staging area (the next snapshot, in progress)"]
  S -->|git commit| H["Repository history (permanent snapshots)"]
  H -->|git restore| W
```

*Changes flow right with `git add` and `git commit`; `git restore` can bring old versions back left (full details in Lesson 10).*

Two commands move your work to the right:

- **`git add`** copies a file's current state from the working directory into the staging area. Nothing is saved permanently yet — you're just saying "include this in the next snapshot".
- **`git commit`** takes everything in the staging area and turns it into a **commit**: a permanent snapshot in history.

And here is the key definition, worth memorizing: a **commit** is a *snapshot* of the whole project — like a save point in a video game. It is **not** a diff. Git shows you diffs (differences) *between* snapshots when you ask, but what it stores is the snapshot. The arrow pointing back left — `git restore` — is how you pull an old version out of history back into your working directory; we'll only tease it here, since Lesson 10 covers undoing things properly.

### Why a staging area at all?

At first the staging area feels like bureaucracy. Why not save files directly? Because it lets you **compose each snapshot deliberately**.

The **staging area** is the "shopping cart" / "photo framing" step: **you choose what goes into the next snapshot before you take it**. Suppose you spent the morning expanding a project note in `1-projects/`, and along the way you also fixed a typo in an unrelated file in `3-resources/`. Those are two different thoughts. With the staging area, you can stage just the project note and commit it, then stage the typo fix and commit that separately — two clean, focused snapshots instead of one muddled "changed some stuff" blob. That's a feature, not a hurdle, and you'll use it in this lesson's exercise.

## Reading git status like a pro

`git status` is the command you'll run more than any other. It tells you, for every file, **which of the three places it currently differs in**. A file can be in one of three interesting states:

- **Untracked** — the file exists in your working directory, but git has never been told about it. It's invisible to history until you `git add` it.
- **Modified** — git is tracking the file, and you've changed it since the last commit, but you haven't staged the change yet.
- **Staged** — the change has been `git add`ed and will be included in the next commit.

Let's look at real output for each state. Imagine you just created a new note, `0-inbox/2026-07-05-book-idea.md`, in your cloned second brain:

```text
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	0-inbox/2026-07-05-book-idea.md

nothing added to commit but untracked files present (use "git add" to track)
```

Reading it line by line: you're on the branch `main`; the file is listed under **Untracked files**, meaning git sees it but isn't tracking it; and git even prints the exact command to fix that. (Ignore the `'origin/main'` line for now — it's about syncing with GitHub, which is Lesson 7's topic.)

Now suppose instead you *edited* a note git already tracks:

```text
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   0-inbox/2026-07-05-book-idea.md

no changes added to commit (use "git add" and/or "git commit -a")
```

**"Changes not staged for commit" means modified**: the working directory differs from the last snapshot, and the change is not in the staging area yet. If you committed right now, this change would *not* be included.

One hint in that output deserves a word: `git commit -a` is a shortcut that stages every *tracked* modified file and commits in one step. It never picks up untracked files, and it skips the deliberate-composing step this lesson is about — so ignore it for now.

Finally, after running `git add 0-inbox/2026-07-05-book-idea.md`:

```text
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   0-inbox/2026-07-05-book-idea.md
```

**"Changes to be committed" means staged**: this is the exact content the next `git commit` will snapshot. Notice how `git status` always suggests the command to move a file the *other* way, too. **When in doubt, run `git status` and read it slowly — it literally tells you what to do next.**

### Staging: one file or everything

```bash
git add 0-inbox/2026-07-05-book-idea.md   # stage one specific file
git add .                                 # stage EVERYTHING changed in this folder and below
```

`git add .` is convenient, but it's a shotgun: it stages every modified and untracked file, including things you didn't mean to save — a half-finished note, an accidental download sitting in the folder. **Prefer naming files explicitly until checking `git status` first is a reflex.** If you do over-stage, `git restore --staged <file>` (shown in the status output above) takes a file back out of the staging area without touching your work.

## Taking the snapshot: git commit

Once the staging area holds what you want, take the snapshot:

```bash
git commit -m "capture: add book idea note"
```

The `-m` flag ("message") attaches a short description. If you forget `-m`, git opens a text editor and waits for you to type a message there — which surprises many beginners (see Common pitfalls).

Every commit permanently records five things:

- the **snapshot** — the full state of all tracked files at that moment
- a **message** — your human explanation of the change
- the **author** — the name and email you configured in Lesson 2
- the **date**
- a **pointer to its parent** — the commit that came before it

That last one is how history forms a chain: each new commit points back to the previous one. Lesson 4 explores this chain in depth.

To see the chain, use `git log`. (One heads-up: once you have more commits than fit on the screen, `git log` opens in a scrolling viewer called the **pager** — scroll with Space or the arrow keys, and **press `q`** to get back to your prompt. Nothing is frozen.)

```text
commit a1b2c3d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3 (HEAD -> main)
Author: Ada Notetaker <ada@example.com>
Date:   Mon Jul 6 09:12:45 2026 +0200

    capture: add book idea note
```

The long string of letters and digits is the commit's unique ID (Lesson 4 explains where it comes from). `HEAD -> main` marks where you are — **HEAD** is the "you are here" marker, and `main` is the branch you're on. For a compact view, most people reach for:

```bash
git log --oneline
```

```text
a1b2c3d (HEAD -> main) capture: add book idea note
```

One line per commit, with a shortened 7-character ID. You'll use `git log --oneline` constantly.

```mermaid
gitGraph
  commit id: "first-idea"
  commit id: "expand-idea"
  commit id: "trip-plan"
```

*Each commit is a full snapshot pointing back to the one before it — a growing chain of save points.*

### What makes a good commit message

A commit message is a note to your future self scrolling `git log` and wondering "what was this?". Three habits make messages useful:

- **Say what the change does, in imperative mood**: "add packing list", not "added packing list" or "adding stuff". Read it as "if applied, this commit will… *add packing list*".
- **One topic per commit.** Small, focused commits with clear messages beat one giant "lots of changes" commit. The staging area exists precisely to make this easy.
- **Follow your repo's convention if it has one.** Your second brain already does: its instructions define prefixes like `capture: ...` for new inbox notes, `organize: ...` for filing, `distill: ...` for summarizing, and `archive: ...` for archiving. A message like `capture: add book idea note` instantly tells you both *what kind* of change it was and *what* it touched. Conventions like this are optional in git itself — but consistency pays off every time you read history.

## Seeing exactly what changed: git diff

`git status` tells you *which* files changed; `git diff` shows you *what* changed inside them, line by line. There are two flavors, matching the three-places picture:

```bash
git diff            # working directory vs staging area (unstaged changes)
git diff --staged   # staging area vs last commit (what the next commit will contain)
```

**`git diff` answers "what have I edited but not yet staged?"** and **`git diff --staged` answers "what exactly am I about to commit?"** Running `git diff --staged` right before `git commit` is a great habit — it's the last look at the photo before you press the shutter.

Here's a real diff, from adding one line to a note:

```text
diff --git a/inbox/idea.md b/inbox/idea.md
index 4f8f2a1..9c2d3e7 100644
--- a/inbox/idea.md
+++ b/inbox/idea.md
@@ -1,3 +1,4 @@
 # Idea: learn git properly
 
 Track my notes with real version control.
+Next step: practice add, commit, and log daily.
```

How to read it: lines starting with `-` (shown red in most terminals and on GitHub) were **removed**; lines starting with `+` (green) were **added**; lines with neither are unchanged context. The `@@ -1,3 +1,4 @@` header just locates the change ("around lines 1–3 before, lines 1–4 after"). This is the same green/red view you've seen in the "Files changed" tab of Claude's pull requests on GitHub — now you can produce it locally.

Two things `git diff` will *not* show: untracked files (git has no previous version to compare against) and changes you've already staged (those moved to `git diff --staged`). If `git diff` prints nothing, it doesn't mean nothing changed — check `git status`.

## Telling git to look away: .gitignore

Some files should never be part of history: operating-system junk like `.DS_Store` (macOS creates these constantly), editor temp files, downloads. Listing them in a file called **`.gitignore`** at the top of your repository makes git pretend they don't exist — they stop appearing as untracked in `git status`, and `git add .` skips them.

Each line of `.gitignore` is a pattern:

```text
.DS_Store
Thumbs.db
*.swp
```

The `*` is a wildcard: `*.swp` matches any file ending in `.swp` (temp files from some editors). Your second brain repo already has a `.gitignore` — open it and you'll recognize this shape. One subtlety: **`.gitignore` only affects untracked files**. If a file was already committed once, ignoring it later won't remove it from tracking. (The fix, should you ever need it: `git rm --cached <file>` un-tracks the file while leaving it on your disk — then the ignore rule takes over from the next commit on.) And note that `.gitignore` is itself a normal file that you commit, so the whole repo shares the same rules.

## The commands

| Command | What it does |
|---------|--------------|
| `git status` | Shows the state of every changed file: untracked, modified, or staged |
| `git add <file>` | Stages a file — includes its current state in the next snapshot |
| `git add .` | Stages everything changed in this folder and below (use with care) |
| `git commit -m "message"` | Takes the snapshot of everything staged, with a message |
| `git log` | Shows full commit history, newest first |
| `git log --oneline` | Compact history: one line per commit |
| `git diff` | Shows unstaged changes (working directory vs staging area) |
| `git diff --staged` | Shows staged changes (what the next commit will contain) |

## Try it

**Where you should be:** in the `~/git-playground` repo you created in Lesson 2. If you deleted it, recreate it with:

```bash
mkdir ~/git-playground
cd ~/git-playground
git init
```

Everything below happens in the playground — your real second brain is untouched.

1. Go to the playground and create your first note. Make a folder `inbox` and a file `inbox/idea.md` — either in your text editor, or by pasting:

   ```bash
   cd ~/git-playground
   mkdir inbox
   printf '# Idea: learn git properly\n\nTrack my notes with real version control.\n' > inbox/idea.md
   ```

   (`printf` is `echo`'s multi-line sibling: it writes the text into the file with each `\n` becoming a line break. Exercises use it so you can paste one command instead of typing several `echo >>` lines.)

2. Ask git what it sees:

   ```bash
   git status
   ```

   ```text
   On branch main

   No commits yet

   Untracked files:
     (use "git add <file>..." to include in what will be committed)
   	inbox/

   nothing added to commit but untracked files present (use "git add" to track)
   ```

   The new file is **untracked** (git collapses it to just `inbox/` because the whole folder is new).

3. Stage it, then look again:

   ```bash
   git add inbox/idea.md
   git status
   ```

   ```text
   On branch main

   No commits yet

   Changes to be committed:
     (use "git rm --cached <file>..." to unstage)
   	new file:   inbox/idea.md
   ```

   The file moved to **Changes to be committed** — it's staged. (Notice the unstage hint says `git rm --cached` here, not `git restore --staged` like earlier: before the very first commit exists, there's no old snapshot to restore from, so git suggests a different command. Both take a file back out of the staging area.)

4. Take your first snapshot, then admire it:

   ```bash
   git commit -m "capture: add first idea note"
   git log --oneline
   ```

   ```text
   [main (root-commit) a1b2c3d] capture: add first idea note
    1 file changed, 3 insertions(+)
    create mode 100644 inbox/idea.md
   ```

   ```text
   a1b2c3d (HEAD -> main) capture: add first idea note
   ```

   `root-commit` means it's the very first commit in this repo. Your history now looks like this:

   ```mermaid
   gitGraph
     commit id: "first-idea"
   ```

   *One commit: the chain of snapshots has begun.*

5. Now make **two unrelated changes at once**. First, add a line to the idea note:

   ```bash
   printf 'Next step: practice add, commit, and log daily.\n' >> inbox/idea.md
   ```

   Second, create a new note in a new folder (`mkdir -p` is ordinary `mkdir`, except it also creates any missing parent folders in the path — here, `projects` and `trip` in one go):

   ```bash
   mkdir -p projects/trip
   printf '# Trip plan\n\n- Book train tickets\n- Reserve hotel\n' > projects/trip/plan.md
   ```

6. Check the state — you should see both a modified file and an untracked one:

   ```bash
   git status
   ```

   ```text
   On branch main
   Changes not staged for commit:
     (use "git add <file>..." to update what will be committed)
     (use "git restore <file>..." to discard changes in working directory)
   	modified:   inbox/idea.md

   Untracked files:
     (use "git add <file>..." to include in what will be committed)
   	projects/

   no changes added to commit (use "git add" and/or "git commit -a")
   ```

7. Inspect the unstaged edit:

   ```bash
   git diff
   ```

   ```text
   diff --git a/inbox/idea.md b/inbox/idea.md
   index 4f8f2a1..9c2d3e7 100644
   --- a/inbox/idea.md
   +++ b/inbox/idea.md
   @@ -1,3 +1,4 @@
    # Idea: learn git properly
    
    Track my notes with real version control.
   +Next step: practice add, commit, and log daily.
   ```

   Only `inbox/idea.md` appears — `git diff` never shows untracked files.

8. These are two different thoughts, so make two commits. **Stage only the idea note**, verify what's about to be committed, and commit:

   ```bash
   git add inbox/idea.md
   git diff --staged
   git commit -m "capture: note next git practice step"
   ```

   `git diff --staged` shows the same `+` line as step 7 — that's your last look before the shutter clicks. After committing, `git status` still lists `projects/` as untracked: the trip plan was deliberately left out of that snapshot.

9. Now commit the trip plan separately:

   ```bash
   git add projects/trip/plan.md
   git commit -m "capture: start trip plan"
   ```

10. Review the whole chain:

    ```bash
    git log --oneline
    ```

    ```text
    e5f6a7b (HEAD -> main) capture: start trip plan
    c3d4e5f capture: note next git practice step
    a1b2c3d capture: add first idea note
    ```

    ```mermaid
    gitGraph
      commit id: "first-idea"
      commit id: "practice-step"
      commit id: "trip-plan"
    ```

    *Three snapshots, each pointing back to the one before — and the two unrelated changes live in two separate, clearly labeled commits.*

**Checkpoint:** `git log --oneline` shows three commits (your IDs will differ — that's normal), and `git status` prints `nothing to commit, working tree clean`. There's that other name for the working directory — "working tree" — straight from git itself.

## Common pitfalls

- **Editing a file *after* staging it.** `git add` copies the file's state *at that moment*. If you edit again afterwards, the new edit is unstaged — `git status` shows the same file as both staged and modified. Run `git add` again to stage the latest version.
- **Running `git commit` without `-m`.** Git opens an editor for the message — often Vim, which is famously confusing to exit. If you land there: press `Esc`, type `:q!`, press `Enter` to abort, then retry with `-m "your message"`.
- **Expecting `git commit` to save everything.** It saves only what's *staged*. If `git status` shows changes under "not staged", they are not in the commit you just made.
- **`git add .` scooping up junk.** It stages every untracked and modified file under the current folder. Check `git status` first, and keep `.gitignore` up to date.
- **Vague messages like "update" or "stuff".** Three weeks from now, `git log --oneline` full of "update" tells you nothing. Say what changed: `capture: add book idea note`.

## Recap

- Changes flow through three places: **working directory → staging area → repository history**, moved along by `git add` and `git commit`.
- A **commit is a snapshot of the whole project** — a save point, not a diff — plus a message, author, date, and a pointer to its parent commit.
- The **staging area lets you compose snapshots deliberately**, committing related changes together and unrelated ones separately.
- `git status` names each file's state — untracked, modified, or staged — and always suggests the next command.
- `git diff` shows unstaged edits; `git diff --staged` shows exactly what the next commit will contain.
- `.gitignore` keeps junk files (like `.DS_Store`) out of `git status` and out of history.

## Check yourself

1. What's the difference between an *untracked* file and a *modified* file?

   <details><summary>Answer</summary>
   An untracked file is one git has never been told about — it has never been staged or committed, and git ignores it until you <code>git add</code> it. A modified file is already tracked (it exists in the last commit), but its working-directory content has changed since that snapshot.
   </details>

2. You edit a note, run `git add` on it, then edit it again. What does `git commit` save?

   <details><summary>Answer</summary>
   Only the version that was staged — the state of the file at the moment you ran <code>git add</code>. The second edit stays in the working directory as an unstaged change. To include it, run <code>git add</code> again before committing.
   </details>

3. Is a commit a diff or a snapshot? And why does GitHub show green/red lines, then?

   <details><summary>Answer</summary>
   A snapshot — the full state of all tracked files, like a save point in a video game. The green/red lines are a diff that git or GitHub <em>computes</em> by comparing two snapshots when you ask to see what changed.
   </details>

4. You run `git diff` and it prints nothing, but you're sure you changed things. Name two possible reasons.

   <details><summary>Answer</summary>
   (1) The changes are already staged — <code>git diff</code> compares working directory to staging area, so staged changes only show with <code>git diff --staged</code>. (2) The changed files are untracked (brand new) — <code>git diff</code> doesn't show untracked files. Either way, <code>git status</code> reveals the truth.
   </details>

5. Why might `capture: add book idea note` be a better message than `added a note`?

   <details><summary>Answer</summary>
   It uses the imperative mood ("add", not "added"), says specifically what the change does, and follows the repo's prefix convention (<code>capture:</code> for new inbox notes), so future you can scan <code>git log --oneline</code> and understand the history at a glance.
   </details>

**Next:** [Lesson 4 — History Is a Graph](04-history-is-a-graph.md)
