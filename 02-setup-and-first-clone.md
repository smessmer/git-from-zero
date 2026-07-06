# Lesson 2: Setup and Your First Clone

> **Module A — Foundations** · Lesson 2 of 12 · ~40 min
> Prerequisites: Lesson 1 (What Are Git and GitHub?)

## What you'll learn

- How to install git on macOS, Windows, or Linux
- The three terminal commands you need before any git command
- The one-time settings git asks for — and why they're a **label, not a login**
- How to **clone** a repository (including your real second brain) onto your machine
- What a repository looks like on disk: the **working directory** plus the hidden `.git` folder
- How `git status` answers "am I in a repository, and what's going on?"

## Installing git

Lesson 1 was all ideas. From here on you'll type real commands, so first git has to be on your machine. Everything happens in a **terminal** — the app where you type text commands and press Enter to run them. Pick your operating system:

**macOS.** Open the **Terminal** app (find it with Spotlight: press `⌘ + Space`, type "Terminal"). Type `git --version` and press Enter. If git isn't installed yet, macOS pops up an offer to install its command line tools — click **Install** and you're done. (Running `xcode-select --install` does the same thing, and if you use Homebrew, `brew install git` works too.)

**Windows.** Download **Git for Windows** from [git-scm.com](https://git-scm.com) and run the installer — the default choices are all fine. It installs an app called **Git Bash**: use *that* as your terminal for this whole course, because it understands the same commands as macOS and Linux terminals, so every example in these lessons will work as written.

**Linux.** Open your terminal and use your package manager: `sudo apt install git` on Debian/Ubuntu, or `sudo dnf install git` on Fedora.

Now verify. In your terminal, type:

```bash
git --version
```

```text
git version 2.45.2
```

**Any version 2.40 or newer is great.** The exact number will differ — what matters is that git answered instead of "command not found."

## The terminal survival kit

If the terminal is new territory, [Lesson 0 — Terminal Basics](00-terminal-basics.md) is the gentle full tour — take it first. Here's the two-minute refresher of the three commands you'll lean on constantly. Everything you do in a terminal happens "in" some folder — your current location — and these three let you check it, look around, and move:

| Command | What it means | Examples |
|---------|---------------|----------|
| `pwd` | "**Where am I?**" — prints the folder you're currently in | `pwd` → `/home/ada` |
| `ls` | "**What's here?**" — lists the files and folders in your current location | `ls` · `ls -a` (also shows hidden items) |
| `cd` | "**Go there**" — changes into a folder | `cd git-playground` · `cd ..` (up one level) · `cd ~` (jump home) |

Two symbols worth knowing: `~` is shorthand for your **home folder** (like `/home/ada` or `/Users/ada`), and `..` means "the folder one level up." That's genuinely the whole kit — `pwd` when you're lost, `ls` to look around, `cd` to move. Every git command below assumes you've first used `cd` to stand in the right folder.

## One-time setup: tell git who you are

Remember from Lesson 1: every **commit** — a snapshot of the whole project, like a save point in a video game — records *who* made it and *when*. Git needs to know what name and email to stamp onto your commits. You set this once, and git remembers it for every repository on your machine (that's what `--global` means):

```bash
git config --global user.name "Ada Lovelace"
git config --global user.email "ada@example.com"
```

Use your own name and email, of course. **This is a label, not a login.** Git doesn't check these against anything, doesn't ask for a password, and doesn't contact GitHub — it just writes them into your commits the way you'd sign a note. (Tip: use the same email as your GitHub account, so GitHub can link your commits to your profile.)

One more setting while you're here:

```bash
git config --global init.defaultBranch main
```

This tells git that brand-new repositories should start their main line of work on a **branch** named `main` — the modern convention, and what GitHub uses. (Left to its own devices, git still defaults to the older name `master`; setting this keeps your machine consistent with this course and with GitHub.) Branches get their full introduction in Lesson 5.

And one optional setting that's kind to your future self:

```bash
git config --global core.editor nano
```

Now and then git needs a longer message from you and opens a text editor to get it (you'll first see this when merging, in Lessons 6 and 7). On many systems the default editor is vim, which is famously bewildering to newcomers; this line makes git open the friendly `nano` from Lesson 0 instead. (Skip it if you already love vim.)

Check your work:

```bash
git config --global --list
```

```text
user.name=Ada Lovelace
user.email=ada@example.com
init.defaultbranch=main
```

If those three lines show up (with your details), setup is done — forever. You won't need to touch this again.

## Cloning: copying an entire repository

Time for the big moment from Lesson 1's diagram: giving your laptop its own copy of your second brain. The git word for this is **cloning** — and the crucial thing to understand is what gets copied:

**`git clone <url>` copies the ENTIRE repository — every file *and* every commit ever made — onto your machine.** Not just the latest files. The full history, all the way back to the first snapshot. Afterward, your laptop holds a complete, equal copy — that "distributed" idea from Lesson 1 made real.

```mermaid
flowchart LR
    GH["GitHub's copy - every file, every commit ever made"] -->|git clone| LT["Your laptop's copy - every file, every commit ever made"]
```

*Cloning copies the whole repository — full history included — not just the current files.*

Where does the URL come from? On github.com, open your repository's front page and look for the green **Code** button (top right, above the file list). Click it, make sure the **HTTPS** tab is selected, and copy the address shown — it looks like:

```text
https://github.com/YOUR-USERNAME/YOUR-REPO.git
```

Then, in your terminal:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
```

Git creates a **new folder named after the repository** inside your current location, and downloads everything into it. It also quietly remembers where this copy came from, under the nickname `origin` — a **remote** is just another copy of the repository on a different computer, and **origin** is the default nickname for the GitHub copy. That's all you need for now; remotes get their own lesson (Lesson 7).

### The login reality check

Do you need to log in for any of this? It depends:

- **Cloning a *public* repository needs nothing.** Anyone can download a public repo — no account, no password.
- **A *private* repository** (second brains usually are) needs you to prove who you are even to clone it — and **uploading changes to your own repo always does**, public or not.

Here's the catch that trips up every beginner: **GitHub no longer accepts your account password from git.** If git ever prompts you for a password and you type the one you use on github.com, it will be rejected — by design, for security. The simplest modern fix is the **GitHub CLI**, a small helper tool called `gh`:

1. Install it: `brew install gh` (macOS), `winget install --id GitHub.cli` (Windows), or grab it from [cli.github.com](https://cli.github.com) (Linux and everyone else).
2. Run:

   ```bash
   gh auth login
   ```

3. Answer the questions: **GitHub.com** → **HTTPS** → authenticate Git with your GitHub credentials: **Yes** → **Login with a web browser**. It shows a one-time code, opens your browser, you approve — done.

After that, `git clone` and friends work with your private repositories, no password prompts. (The traditional alternative is **SSH keys** — a pair of cryptographic files that identify your machine. They work great, but setting them up is fiddlier, and `gh auth login` gets you the same result in two minutes. File under "later, maybe.")

## Anatomy of what you just downloaded

Suppose you've cloned your second brain and `cd`'d into it. What's actually there? Two things, and the distinction matters for the entire rest of this course:

1. **The working directory** — the normal, visible files: `0-inbox/`, `1-projects/`, and so on. These are the files you read and edit. Nothing special about them; they're just files.
2. **The hidden `.git` folder** — the entire history database. Every commit, every message, every author, all compressed inside this one hidden folder. This is the time machine from Lesson 1, and now it's sitting on your disk.

```mermaid
flowchart TD
    R["Your second-brain folder on your laptop"] --> WD["Working directory - the visible files you read and edit"]
    R --> DB[".git - hidden folder holding the entire history"]
    WD --> A["0-inbox/"]
    WD --> B["1-projects/"]
    WD --> C["2-areas/, 3-resources/, 4-archives/"]
    DB --> N["Look, don't touch - git manages this itself"]
```

*A repository = your ordinary files (the working directory) + one hidden `.git` folder containing every snapshot ever taken.*

Folders and files whose names start with a dot are **hidden** — `ls` skips them, `ls -a` ("all") reveals them. Two consequences of this anatomy are worth saying out loud:

- **If you deleted `.git`, the repository would become a plain folder again.** Your current files would survive untouched, but the whole history — every snapshot — would be gone. (Don't do this; just know it's what `.git` holds.)
- **Never edit, rename, or delete anything *inside* `.git`.** It's git's private database, not a folder for humans. You never need to go in there; every git command manages it for you.

### Your new best friend: `git status`

There's one command you'll run more than any other, starting today:

```bash
git status
```

`git status` answers two questions: **"Am I inside a repository?"** and **"What's going on right now?"** It changes nothing — it only reports — so it is *always* safe to run, as often as you like. In a freshly cloned second brain it says:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Decoded line by line: you're on the branch `main`; your copy matches GitHub's copy (`origin/main`) as of the last time you synced; and "working tree clean" is git's phrase for **"your files exactly match the latest snapshot — nothing has been edited."** Once you start editing notes, this output changes to tell you precisely what's different — that's the heart of Lesson 3.

And if you run it *outside* any repository?

```text
fatal: not a git repository (or any of the parent directories): .git
```

It looks dramatic, but "fatal" here just means "no `.git` folder found here or in any folder above this one." Nothing is broken. It's actually useful: `git status` is the quickest way to check whether the folder you're standing in is a repository at all.

## The commands

| Command | What it does |
|---------|--------------|
| `git --version` | Prints the installed git version — proves git is there |
| `git config --global user.name "Ada Lovelace"` | Sets the name stamped on your commits (a label, not a login) |
| `git config --global user.email "ada@example.com"` | Sets the email stamped on your commits |
| `git config --global init.defaultBranch main` | Makes new repositories start on a branch named `main` |
| `git config --global core.editor nano` | Optional: git opens `nano` instead of vim when it needs a message |
| `git config --global --list` | Shows your one-time settings, to double-check them |
| `git init` | Turns the current folder into a brand-new, empty repository |
| `git clone <url>` | Copies an entire repository — all files, all history — into a new folder |
| `git status` | Reports whether you're in a repository and what's going on (always safe) |
| `gh auth login` | Logs git and the GitHub CLI into your GitHub account, via the browser |

(The terminal trio `pwd`, `ls`, `cd` lives in the survival kit above — they're terminal commands, not git commands.)

## Try it

Two parts. Part 1 builds a **practice playground** you'll use for the rest of the course — a throwaway repo where mistakes cost nothing. Part 2 clones your **real second brain**, read-only and completely safe.

### Part 1 — Create the playground

1. Open your terminal (Git Bash on Windows) and go to your home folder:

   ```bash
   cd ~
   pwd
   ```

   ```text
   /home/ada
   ```

   (On macOS you'll see `/Users/ada`; on Windows Git Bash, something like `/c/Users/ada`. Any of these is fine — it's your home folder.)

2. Make a new folder and step into it. `mkdir` ("make directory") is a bonus fourth terminal command — it creates a folder:

   ```bash
   mkdir git-playground
   cd git-playground
   ```

3. Turn this empty folder into a repository. `git init` creates a brand-new repository right here — this is the *other* way repositories are born (the first was cloning an existing one):

   ```bash
   git init
   ```

   ```text
   Initialized empty Git repository in /home/ada/git-playground/.git/
   ```

   Notice the path it printed ends in `.git/` — git just created the hidden history database, currently empty.

4. See it with your own eyes:

   ```bash
   ls -a
   ```

   ```text
   .  ..  .git
   ```

   `.` means "this folder," `..` means "the folder above" — the only real entry is `.git`. Your working directory has no files yet; the repository machinery is all there is. Peek at the database if you're curious (looking is fine, touching is not):

   ```bash
   ls .git
   ```

   ```text
   HEAD  config  description  hooks  info  objects  refs
   ```

5. Ask your new best friend what's going on:

   ```bash
   git status
   ```

   ```text
   On branch main

   No commits yet

   nothing to commit (create/copy files and use "git add" to track)
   ```

   Read it back: you're on branch `main` (your `init.defaultBranch` setting at work), there are **no commits yet** — no snapshots taken — and git is already hinting at the next move (`git add`, the star of Lesson 3).

**Checkpoint:** Inside `~/git-playground`, `ls -a` shows a `.git` folder, and `git status` says `On branch main` and `No commits yet`. That's a healthy, empty repository — your sandbox for the next four lessons.

### Part 2 — Clone your real second brain

This is the moment your laptop's copy is born — the third participant from Lesson 1's diagram. **This part is read-only and safe:** cloning downloads *from* GitHub and creates a new folder on your machine; it changes nothing on GitHub's copy.

1. If your second brain is a **private** repository (it probably is), do the login step first: install `gh` and run `gh auth login` as described in "The login reality check" above. Public repo? Skip ahead.

2. Go back to your home folder — **don't clone inside the playground**, or you'd nest one repository inside another:

   ```bash
   cd ~
   ```

3. In your browser, open your second-brain repository on github.com, click the green **Code** button, select the **HTTPS** tab, and copy the URL.

4. Clone it (paste your real URL):

   ```bash
   git clone https://github.com/YOUR-USERNAME/second-brain.git
   ```

   ```text
   Cloning into 'second-brain'...
   remote: Enumerating objects: 348, done.
   remote: Counting objects: 100% (348/348), done.
   remote: Compressing objects: 100% (201/201), done.
   remote: Total 348 (delta 122), reused 331 (delta 110), pack-reused 0
   Receiving objects: 100% (348/348), 152.40 KiB | 2.03 MiB/s, done.
   Resolving deltas: 100% (122/122), done.
   ```

   Those "objects" are your entire history being downloaded — every snapshot of every note, ever.

5. Step in and look around:

   ```bash
   cd second-brain
   ls
   ```

   ```text
   0-inbox  1-projects  2-areas  3-resources  4-archives  CLAUDE.md
   ```

   There they are — your actual notes, now on your own disk. (Your exact folder name and file list will match *your* repository, of course.)

6. And the ritual question:

   ```bash
   git status
   ```

   ```text
   On branch main
   Your branch is up to date with 'origin/main'.

   nothing to commit, working tree clean
   ```

*Can't clone the real repo yet — no `gh` access sorted, or just not ready? Totally fine.* **Everything until Lesson 7 happens in the playground**, so you lose nothing by doing this part later.

**Checkpoint:** You have two repositories on disk: `~/git-playground` (empty, `git status` says "No commits yet") and your second-brain clone (`git status` says "Your branch is up to date with 'origin/main'" and "nothing to commit"). If both answer `git status` without the "fatal: not a git repository" message, Lesson 2 is complete.

## Common pitfalls

- **Thinking `user.email` logs you into GitHub.** It's a label stamped on commits — git never verifies it. The actual login is `gh auth login` (or SSH keys). Corollary: a typo in `user.email` won't cause errors, it'll just mislabel your commits.
- **Typing your GitHub account password when git prompts for one.** GitHub stopped accepting it years ago; it will fail every time. If you're being asked for a password, the fix is `gh auth login`, not more careful typing.
- **Cloning inside another repository.** Run `pwd` and `git status` before cloning; if you're already inside a repo, `cd ~` first. Nested repositories confuse both git and you.
- **Copying the wrong URL.** Clone with the address from the green **Code** button (ends in `.git`), not the address bar of some file or subfolder page you happen to be viewing.
- **Editing or deleting anything inside `.git`.** That hidden folder is the entire history database. Look with `ls .git` if you're curious, but let git be the only thing that writes in there.

## Recap

- Install git, then run three one-time settings: `user.name`, `user.email` (labels on your commits — **not a login**), and `init.defaultBranch main`.
- Terminal survival kit: `pwd` (where am I?), `ls` (what's here?), `cd` (go there). `~` is home; `ls -a` reveals hidden files.
- **`git clone <url>` copies the entire repository — all files and all history** — into a new folder. The URL lives behind GitHub's green **Code** button (HTTPS tab).
- Uploading changes to your own repo (and cloning private ones) requires a real login; GitHub rejects account passwords from git. **`gh auth login` is the simplest path.**
- A repository = the **working directory** (your visible, editable files) + the hidden **`.git` folder** (the whole history). Delete `.git` and it's a plain folder again; never edit inside it.
- **`git status` is always safe and always the first thing to run**: it tells you whether you're in a repository and what state it's in.

## Check yourself

**1. You set `user.email` to `ada@example.com` but your GitHub account uses a different address. Will git commands start failing?**

<details><summary>Answer</summary>

No. `user.name` and `user.email` are labels stamped onto your commits — git never checks them against anything, and they have nothing to do with logging in. The only consequence is cosmetic: GitHub may not link those commits to your profile. Logging in is a separate thing entirely (`gh auth login`).

</details>

**2. After `git clone`, does your laptop have just the latest version of your notes, or something more?**

<details><summary>Answer</summary>

Something much more: the **entire repository** — every file *and* every commit ever made, all the way back to the first snapshot. That's what "git is distributed" means: your clone is a complete, equal copy of the repository, not a thin mirror of the latest files.

</details>

**3. What's the difference between `git init` and `git clone`?**

<details><summary>Answer</summary>

`git init` creates a **brand-new, empty repository** in the current folder — no commits, no files tracked yet (that's how you made the playground). `git clone <url>` **copies an existing repository**, full history included, into a new folder (that's how your second brain arrived on your laptop). Two ways a repository is born.

</details>

**4. Your friend "cleans up" a repository folder by deleting the hidden `.git` directory. What's left, and what's lost?**

<details><summary>Answer</summary>

What's left: the working directory — all the current files, perfectly intact, now just an ordinary folder. What's lost: the entire history — every commit, message, and snapshot, because all of it lived inside `.git`. (If the repo also exists on GitHub, the history survives there and could be cloned again — one more reason the meeting-point copy is nice to have.)

</details>

**5. You run `git status` and get `fatal: not a git repository (or any of the parent directories): .git`. Is something broken?**

<details><summary>Answer</summary>

Nothing is broken. It simply means the folder you're standing in (and every folder above it) has no `.git` folder — you're not inside a repository. Run `pwd` to see where you are and `cd` to a repository. In fact, this makes `git status` the quickest way to test whether a folder is a repo.

</details>

**Next:** [Lesson 3 — Your First Commits](03-your-first-commits.md)
