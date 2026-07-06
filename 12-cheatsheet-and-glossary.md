# Lesson 12: Cheat Sheet and Glossary

> **Capstone & Reference** · Lesson 12 of 12 · Reference — keep this open while you work

This page is the whole course compressed into tables. It is organized by **situation** ("I want to save my work", "it's broken"), not by lesson order, so you can scan for what you need right now. Every row links to the lesson that teaches it — when a one-line reminder isn't enough, click through.

A note on reading the commands: anything in `<angle brackets>` is a placeholder you replace. `git switch <branch>` means type something like `git switch weekend-plan`.

## The whole map on one page

Four places your work can live, and the commands that move it between them:

```mermaid
flowchart LR
    WD[Working directory]
    SA[Staging area]
    HIST["Local history (.git)"]
    GH["GitHub (origin)"]
    WD -->|git add| SA
    SA -->|git commit| HIST
    HIST -->|git push| GH
    GH -->|"git pull (fetch + merge)"| HIST
    GH -->|git fetch| HIST
    GH -->|git clone| WD
    HIST -->|git switch| WD
    HIST -->|git restore| WD
    HIST -->|git restore --staged| SA
```

*The course in one picture — four places your work can live, and every major command as the arrow that moves work between them.*

Read it left to right for **saving and sharing**: `add` puts changes in the cart, `commit` takes the snapshot, `push` uploads it to GitHub. Read it right to left for **getting things back**: `fetch` updates your bookmarks of GitHub without touching files, `pull` is fetch plus merge (it updates your files too), and `switch`/`restore` copy snapshots from history back into your working directory.

## Terminal survival

Not git — the room git lives in. Full tour in [Lesson 0](00-terminal-basics.md).

| Command / key | What it does | Lesson |
|---------------|--------------|--------|
| `pwd` | Prints the folder you're standing in — the first move whenever git acts confused | [0](00-terminal-basics.md) |
| `ls` / `ls -a` | Lists the folder's contents / including hidden files like `.git` | [0](00-terminal-basics.md) |
| `cd <folder>` / `cd ..` / `cd ~` | Move into a folder / up one level / home | [0](00-terminal-basics.md) |
| `nano <file>` | Beginner-friendly terminal editor — `Ctrl+O` Enter saves, `Ctrl+X` exits | [0](00-terminal-basics.md) |
| **Tab** / **↑** / `q` / `Ctrl+C` | Complete a name / repeat a command / leave the pager / cancel | [0](00-terminal-basics.md) |

## Setup (once per computer)

| Command | What it does | Lesson |
|---------|--------------|--------|
| `git --version` | Confirms git is installed; prints the version | [1](01-what-is-git-and-github.md) |
| `git config --global user.name "Ada Lovelace"` | Labels your commits with your name — not a login | [2](02-setup-and-first-clone.md) |
| `git config --global user.email "you@example.com"` | Labels your commits with your email | [2](02-setup-and-first-clone.md) |
| `git config --global init.defaultBranch main` | New repos start on `main` | [2](02-setup-and-first-clone.md) |
| `gh auth login` | Logs the GitHub CLI into your account (browser walkthrough) | [2](02-setup-and-first-clone.md) |
| `git config --global core.editor nano` | Optional: git opens friendly nano instead of vim when it needs a message | [2](02-setup-and-first-clone.md) |
| `git config --global pull.rebase true` | Optional: make `git pull` rebase instead of merge | [9](09-rebasing.md) |

## Start work

| Command | What it does | Lesson |
|---------|--------------|--------|
| `git clone <url>` | Copies an entire repository, full history included | [2](02-setup-and-first-clone.md) |
| `git init` | Turns the current folder into a new repository | [2](02-setup-and-first-clone.md) |
| `git pull` | Downloads GitHub's new commits and merges them in | [7](07-syncing-with-github.md) |
| `git switch -c <branch>` | Creates a new branch and switches to it | [5](05-branches-and-tags.md) |

The golden daily habit from [Lesson 7](07-syncing-with-github.md): **pull before you start, push when you stop.** Claude merges pull requests into GitHub while your laptop sleeps, so your laptop is often behind.

## Look around

| Command | What it does | Lesson |
|---------|--------------|--------|
| `git status` | Where am I, what changed, what's staged? | [2](02-setup-and-first-clone.md) |
| `git log` | Full history, newest first | [3](03-your-first-commits.md) |
| `git log --oneline` | History, one line per commit | [3](03-your-first-commits.md) |
| `git log --oneline --graph --all` | Draws the commit graph, every branch included | [4](04-history-is-a-graph.md) |
| `git log --oneline -10` | Just the last 10 commits | [11](11-capstone-daily-workflows.md) |
| `git log -p <file>` | Every commit that touched one file, with diffs | [11](11-capstone-daily-workflows.md) |
| `git log --oneline main..origin/main` | Commits GitHub has that you don't (after fetch) | [7](07-syncing-with-github.md) |
| `git log --oneline origin/main..main` | Your unpushed commits — what a push would send | [7](07-syncing-with-github.md) |
| `git diff` | Unstaged changes: working directory vs staging area | [3](03-your-first-commits.md) |
| `git diff --staged` | What's about to be committed | [3](03-your-first-commits.md) |
| `git show <hash>` | One commit in full: message plus diff | [4](04-history-is-a-graph.md) |
| `git blame <file>` | Who last changed each line, and when | [11](11-capstone-daily-workflows.md) |
| `git remote -v` | Lists your remotes and their URLs | [7](07-syncing-with-github.md) |

## Save work

| Command | What it does | Lesson |
|---------|--------------|--------|
| `git add <file>` | Puts one file's changes in the staging area | [3](03-your-first-commits.md) |
| `git add .` | Stages everything — check `git status` first | [3](03-your-first-commits.md) |
| `git commit -m "message"` | Takes the snapshot: staged changes become a commit | [3](03-your-first-commits.md) |
| `git mv <old> <new>` | Moves or renames a file, staged automatically | [5](05-branches-and-tags.md) |
| `git rm <file>` | Deletes a file and stages the deletion | [5](05-branches-and-tags.md) |

Small commits, one topic per commit, message in imperative mood ("add packing list", not "added"). Details in [Lesson 3](03-your-first-commits.md).

## Branches & tags

| Command | What it does | Lesson |
|---------|--------------|--------|
| `git branch` | Lists branches; `*` marks where you are | [5](05-branches-and-tags.md) |
| `git switch <branch>` | Moves HEAD there; files on disk change! | [5](05-branches-and-tags.md) |
| `git switch -c <branch>` | Creates a branch and switches in one step | [5](05-branches-and-tags.md) |
| `git switch -` | Jumps back to the previous branch | [4](04-history-is-a-graph.md) |
| `git switch --detach <hash>` | Visits an old commit (detached HEAD, look-only) | [4](04-history-is-a-graph.md) |
| `git branch -d <branch>` | Deletes a merged branch; refuses if unmerged | [5](05-branches-and-tags.md) |
| `git tag` | Lists tags | [5](05-branches-and-tags.md) |
| `git tag <name>` | Glues a lightweight tag to the current commit | [5](05-branches-and-tags.md) |
| `git tag -a <name> -m "msg"` | Annotated tag with its own message | [5](05-branches-and-tags.md) |

## Sync with GitHub

| Command | What it does | Lesson |
|---------|--------------|--------|
| `git remote add origin <url>` | Nicknames a GitHub repo `origin` | [7](07-syncing-with-github.md) |
| `git fetch` | Updates `origin/*` bookmarks; never touches your files | [7](07-syncing-with-github.md) |
| `git pull` | `fetch` + merge `origin/main` into `main` | [7](07-syncing-with-github.md) |
| `git pull --rebase` | `fetch` + replay your commits on top instead | [9](09-rebasing.md) |
| `git push` | Uploads your commits; moves GitHub's branch | [7](07-syncing-with-github.md) |
| `git push -u origin <branch>` | First push of a branch; `-u` links them | [7](07-syncing-with-github.md) |
| `git fetch --prune` | Drops bookmarks for branches deleted on GitHub | [8](08-pull-requests.md) |

**Push rejected ("non-fast-forward")?** GitHub has commits you don't. That's git protecting you, not failing: `git pull` (resolve any conflict), then `git push`. Walkthrough in [Lesson 7](07-syncing-with-github.md).

**Making a pull request from the terminal** ([Lesson 8](08-pull-requests.md)): branch → commit → `git push -u origin <branch>` → click the "Create PR" URL git prints → fill in title → create. GitHub's three merge buttons: **Create a merge commit**, **Squash and merge**, **Rebase and merge**.

## Merge & rebase

| Command | What it does | Lesson |
|---------|--------------|--------|
| `git merge <branch>` | Pulls that branch's work into the branch you're on | [6](06-merging-and-conflicts.md) |
| `git merge --abort` | Cancels a conflicted merge; back to before | [6](06-merging-and-conflicts.md) |
| `git rebase main` | Replays your branch's commits on top of `main` | [9](09-rebasing.md) |
| `git rebase --continue` | After fixing a rebase conflict and `git add` | [9](09-rebasing.md) |
| `git rebase --abort` | Cancels the whole rebase; fully safe | [9](09-rebasing.md) |

Direction matters: you stand **on the receiving branch** and merge the other one in. To merge `weekend-plan` into `main`, first `git switch main`, then `git merge weekend-plan`.

**THE GOLDEN RULE** ([Lesson 9](09-rebasing.md)): never rebase (or amend, or reset) commits you've already pushed or shared. Rewriting published history creates parallel realities for everyone else — including GitHub and Claude's sessions.

## Fix mistakes

Safety levels from [Lesson 10](10-fixing-mistakes.md): SAFE can't lose anything; SAFE-ISH doesn't destroy work but rewrites history or moves things around (`git reflog` can get abandoned commits back); DESTRUCTIVE can erase uncommitted work.

| Command | What it does | Lesson |
|---------|--------------|--------|
| `git restore --staged <file>` | Unstages a file; edits stay (SAFE) | [10](10-fixing-mistakes.md) |
| `git restore <file>` | Throws away uncommitted edits (DESTRUCTIVE) | [10](10-fixing-mistakes.md) |
| `git commit --amend` | Redo last commit: message or forgotten file (SAFE-ISH) | [10](10-fixing-mistakes.md) |
| `git stash` | Puts half-done work in a drawer (SAFE-ISH) | [10](10-fixing-mistakes.md) |
| `git stash pop` | Takes the most recent stash back out | [10](10-fixing-mistakes.md) |
| `git stash list` | Shows what's in the drawer | [10](10-fixing-mistakes.md) |
| `git stash drop` | Throws away the most recent stash unapplied | [10](10-fixing-mistakes.md) |
| `git revert <hash>` | New commit that undoes an old one (SAFE) | [10](10-fixing-mistakes.md) |
| `git reset --soft HEAD~1` | Un-commit; keep staging and files (SAFE-ISH) | [10](10-fixing-mistakes.md) |
| `git reset HEAD~1` | Un-commit and unstage; keep files (SAFE-ISH) | [10](10-fixing-mistakes.md) |
| `git reset --hard <hash>` | Move pointer AND files (DESTRUCTIVE) | [10](10-fixing-mistakes.md) |
| `git reflog` | HEAD's diary; finds "lost" commits (SAFE) | [10](10-fixing-mistakes.md) |

Rule of thumb: **`reset` for local-only mistakes, `revert` for pushed ones.**

## Panic section — "it's broken"

Nothing is broken. Breathe. Then, in order:

1. **`git status`.** It literally tells you what state you're in and, usually, which command gets you out. Read it slowly.
2. **Mid-merge and regretting it?** `git merge --abort` — back to exactly where you were.
3. **Mid-rebase and regretting it?** `git rebase --abort` — fully safe, back to the start.
4. **On "detached HEAD" and confused?** `git switch main` gets you home.
5. **A file is full of `<<<<<<<` markers?** That's a conflict, not damage. Edit the file to what it should say, delete the marker lines, `git add` it, commit. [Lesson 6](06-merging-and-conflicts.md).
6. **A commit seems gone?** `git reflog`, find the entry from before things went wrong, then `git reset --hard <reflog-hash>`. Committed work is recoverable for about 90 days. [Lesson 10](10-fixing-mistakes.md).
7. **When in doubt, do NOT `git reset --hard`.** It's the one command here that can destroy uncommitted work. Commit or `git stash` first — you can always tidy up later.

| Panic | Escape hatch |
|-------|--------------|
| Merge went wrong | `git merge --abort` |
| Rebase went wrong | `git rebase --abort` |
| Detached HEAD | `git switch main` |
| Lost a commit | `git reflog` → `git reset --hard <hash>` |
| No idea at all | `git status`, then read it twice |

## Glossary

Every bolded term from Lessons 1–11, one line each, in alphabetical order.

| Term | Meaning | Lesson |
|------|---------|--------|
| ahead / behind | Your `main` vs `origin/main`: ahead = commits GitHub lacks; behind = commits you lack | [7](07-syncing-with-github.md) |
| annotated tag | A tag carrying its own message, author, and date (`-a -m`) | [5](05-branches-and-tags.md) |
| bare repository | A repo with history but no working directory — what GitHub keeps server-side | [7](07-syncing-with-github.md) |
| branch | A movable sticky note pointing at one commit — not a copy of the folder | [5](05-branches-and-tags.md) |
| clone | A full copy of a repository, entire history included | [2](02-setup-and-first-clone.md) |
| commit | A snapshot of the whole project — a save point, not a diff | [3](03-your-first-commits.md) |
| DAG (directed acyclic graph) | History's true shape: arrows point child → parent, and no loops | [4](04-history-is-a-graph.md) |
| detached HEAD | HEAD points at a commit directly instead of a branch — look, don't build | [4](04-history-is-a-graph.md) |
| diff | The line-by-line difference between two snapshots: `-` removed, `+` added | [3](03-your-first-commits.md) |
| distributed | Every clone holds the full history; all copies are equals that sync | [1](01-what-is-git-and-github.md) |
| fast-forward | A merge where git just slides the sticky note forward — no new commit | [6](06-merging-and-conflicts.md) |
| fetch | Update your local bookmarks of GitHub without touching your files — always safe | [7](07-syncing-with-github.md) |
| git | The version control tool itself; runs on your computer, works offline | [1](01-what-is-git-and-github.md) |
| GitHub | A website hosting a copy of your repo, adding PRs, issues, a web UI | [1](01-what-is-git-and-github.md) |
| .gitignore | A file listing patterns git should pretend not to see | [3](03-your-first-commits.md) |
| HEAD | The "you are here" marker; normally points at a branch name | [4](04-history-is-a-graph.md) |
| main | The default branch — the trunk everything eventually merges into | [1](01-what-is-git-and-github.md) |
| merge | Combining another branch's work into the branch you're standing on | [6](06-merging-and-conflicts.md) |
| merge commit | A commit with two parents — where two lines of history join | [6](06-merging-and-conflicts.md) |
| merge conflict | Both sides edited the same lines; git asks you to decide — not an error | [6](06-merging-and-conflicts.md) |
| origin | The default nickname for the copy you cloned from — usually GitHub | [7](07-syncing-with-github.md) |
| parent | The commit(s) a commit points back to; the chain of parents is your history | [4](04-history-is-a-graph.md) |
| pull | `fetch` plus merging `origin/main` into your `main` — updates files too | [7](07-syncing-with-github.md) |
| pull request (PR) | A GitHub (not git) feature: "please merge branch X into main — discuss?" | [8](08-pull-requests.md) |
| push | Upload your new commits and move GitHub's branch pointer forward | [7](07-syncing-with-github.md) |
| rebase | Replay commits on a new base as **new copies with new IDs** | [9](09-rebasing.md) |
| reflog | The diary of everywhere HEAD has been — your safety net for lost commits | [10](10-fixing-mistakes.md) |
| remote | Another copy of the repository on a different computer, known by nickname | [7](07-syncing-with-github.md) |
| remote-tracking branch | Your read-only bookmark like `origin/main`: where GitHub's main was at last contact | [7](07-syncing-with-github.md) |
| repository (repo) | A folder whose history git tracks; the history lives in `.git` inside it | [1](01-what-is-git-and-github.md) |
| reset | Move a branch pointer backward; `--hard` also rewrites your files | [10](10-fixing-mistakes.md) |
| restore | Copy a file back from the staging area or from history | [10](10-fixing-mistakes.md) |
| revert | A new commit that applies the inverse of an old one — the safe public undo | [10](10-fixing-mistakes.md) |
| SHA-1 hash | A commit's unique fingerprint ID, like `a1b2c3d...`; 7 characters usually suffice | [4](04-history-is-a-graph.md) |
| squash and merge | GitHub button: all of a PR's commits become one new commit on main | [8](08-pull-requests.md) |
| staging area | The shopping cart: you choose what goes into the next snapshot (docs: "index") | [3](03-your-first-commits.md) |
| stash | A drawer for half-done work so you can switch tasks cleanly | [10](10-fixing-mistakes.md) |
| tag | A glued-down sticky note on a commit — it never moves | [5](05-branches-and-tags.md) |
| three-way merge | A merge of two diverged branches, producing a merge commit | [6](06-merging-and-conflicts.md) |
| tip | The newest commit on a branch — where its sticky note currently sits | [6](06-merging-and-conflicts.md) |
| untracked file | A file in your working directory that git has never been told about | [3](03-your-first-commits.md) |
| upstream | The remote branch your local branch is linked to (set with `-u`) | [7](07-syncing-with-github.md) |
| version control | A system that records snapshots of a folder over time, with who/when/why | [1](01-what-is-git-and-github.md) |
| working directory | The real files you see and edit (docs also say "working tree") | [3](03-your-first-commits.md) |

## Which lesson do I reread?

| Symptom | Reread |
|---------|--------|
| The terminal itself is the problem: paths, `cd`, editing files, a "frozen" screen | [Lesson 0 — Terminal Basics](00-terminal-basics.md) |
| "Wait, is git the website or the tool?" — the big picture is fuzzy | [Lesson 1 — What Are Git and GitHub?](01-what-is-git-and-github.md) |
| New computer: install, configure, log in, clone | [Lesson 2 — Setup and Your First Clone](02-setup-and-first-clone.md) |
| `status`, `add`, `commit`, `diff` feel muddled; what is staging for? | [Lesson 3 — Your First Commits](03-your-first-commits.md) |
| The log looks like a maze; what are HEAD, hashes, detached HEAD? | [Lesson 4 — History Is a Graph](04-history-is-a-graph.md) |
| Branch or tag confusion; files changed when I switched branches | [Lesson 5 — Branches and Tags](05-branches-and-tags.md) |
| `CONFLICT` in the output, `<<<<<<<` markers in a file | [Lesson 6 — Merging and Merge Conflicts](06-merging-and-conflicts.md) |
| Push rejected, "ahead/behind", fetch vs pull, `origin/main` | [Lesson 7 — Remotes — Syncing with GitHub](07-syncing-with-github.md) |
| Opening a PR, or choosing between the three merge buttons | [Lesson 8 — Pull Requests — the GitHub Workflow](08-pull-requests.md) |
| Rebase questions, `pull --rebase`, or golden-rule doubts | [Lesson 9 — Rebasing — Rewriting History](09-rebasing.md) |
| "I need to undo something" — amend, restore, reset, revert, stash, reflog | [Lesson 10 — Fixing Mistakes](10-fixing-mistakes.md) |

And when nothing is wrong and you just want the routine — morning sync, quick edit, a PR of your own — that's [Lesson 11 — Capstone — Daily Workflows](11-capstone-daily-workflows.md).

You made it. Twelve lessons ago, "repository" was a mystery word; now you can read a commit graph, resolve a conflict, and rescue a commit from the reflog. Keep this page open, trust `git status`, and go take care of that second brain.

**Back to the start:** [Git From Zero — Course Overview](README.md)
