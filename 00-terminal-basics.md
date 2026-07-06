# Lesson 0: Terminal Basics

> **Primer — before Module A** · Lesson 0 · ~30 min
> Prerequisites: none. Already comfortable in a terminal? Skip straight to [Lesson 1](01-what-is-git-and-github.md).

Git is a terminal program: you use it by typing commands. That's less scary than it sounds — you only need a handful of terminal skills for this whole course, and this primer teaches exactly those and nothing more. If you've never opened a terminal in your life, start here. You can read it before Lesson 1 or right after it; you'll *need* it from Lesson 2 on, when the typing starts.

## What you'll learn

- What the **terminal** is and how to open one on your computer
- How to read a **prompt** and the anatomy of a command
- How to find out **where you are** (`pwd`), **look around** (`ls`), and **move** (`cd`)
- How to create folders and files, and **view and edit** text files
- The three keyboard tricks that make the terminal pleasant: **Tab, ↑, and `q`**

## What the terminal actually is

The **terminal** is a window where you type commands and the computer types answers back. Before graphical interfaces, this was *the* way to use a computer; today it survives because it's fast, precise, and scriptable — and because powerful tools like git live there.

Inside the terminal window runs a program called a **shell** — the thing that reads what you type and runs it. Yours is probably called `bash` or `zsh`. **For everything in this course, they behave identically**, so don't worry about which one you have.

Opening a terminal:

- **macOS** — open **Terminal** (find it with Spotlight: press `Cmd+Space`, type "terminal", press Enter).
- **Windows** — this course uses **Git Bash**, a terminal that comes bundled with git itself. You'll install git in Lesson 2; if you want to practice this lesson right now, peek ahead to Lesson 2's install step first, then come back. (Windows also has PowerShell and cmd — skip them for this course; Git Bash speaks the same language as the macOS and Linux terminals, so every command in these lessons works there unchanged.)
- **Linux** — you likely know where your terminal is; if not, look for **Terminal** or **Console** in your applications menu.

When it opens, you'll see mostly-empty darkness and a line of text ending in a symbol like `$` — that's the **prompt**. It means: *"I'm ready. Type something."*

## Anatomy of a command

A prompt line typically looks something like this:

```text
ada@laptop:~$
```

That's the terminal telling you who you are (`ada`), what machine you're on (`laptop`), and where you are (`~` — more on that in a moment). The `$` marks the end of the prompt — **you type after the `$`, and the `$` itself is never part of a command.** (This course's command blocks never include the `$`, so you can copy them as-is.)

Commands follow one simple shape:

```mermaid
flowchart LR
  A["ls (the command: what to do)"] --> B["-a (a flag: how to do it)"] --> C["~/git-playground (an argument: what to do it to)"]
```

*One command, three parts: the program's name, optional flags that tweak its behavior, and arguments naming what to act on.*

- The **command** comes first: `ls`, `cd`, `git`.
- **Flags** start with `-` or `--` and switch on options: `ls -a` means "list, *including hidden things*."
- **Arguments** are what the command acts on — usually a file or folder name.
- Press **Enter** to run it. Nothing happens until you do.

Two rules that bite beginners: **spaces separate the parts** (a file named `my notes.md` looks like two arguments — wrap it in quotes: `"my notes.md"`, or better, avoid spaces in names entirely, which is why this course and your second brain use dashes: `book-idea.md`), and **capitalization matters** (`Notes.md` and `notes.md` are different names; `LS` is not a command).

## Where am I? The folder tree and `pwd`

Everything in a terminal happens *somewhere*. Your computer's files form a tree of folders (in terminal-speak, *directories* — same thing):

```mermaid
flowchart TD
  R["/ (the root — the tree's trunk)"] --> H["/home/ada (your home folder, spelled ~)"]
  H --> P["~/git-playground (course practice repo, made in Lesson 2)"]
  H --> S["~/second-brain (your real notes, cloned in Lesson 2)"]
  P --> I["~/git-playground/inbox"]
  P --> T["~/git-playground/projects"]
```

*Every folder has one parent; a path like `/home/ada/git-playground/inbox` is just directions from the trunk to a leaf.*

At any moment, your terminal is standing *in* exactly one folder — your **current directory**. The command `pwd` ("**p**rint **w**orking **d**irectory") tells you where that is:

```bash
pwd
```

```text
/home/ada
```

That answer is a **path** — directions through the tree, folders separated by `/`. (On a Mac it looks like `/Users/ada`; in Git Bash on Windows, like `/c/Users/ada`. Same idea.)

Three shorthands appear constantly:

| Shorthand | Means |
|-----------|-------|
| `~` | Your **home folder** — where the terminal starts, and where your stuff lives |
| `.` | The folder you're standing in right now |
| `..` | The **parent** — one level up the tree |

**Why this matters so much for git:** git commands act on the repository *you're standing in*. Half of all beginner git confusion — "it says not a git repository!" — is really just standing in the wrong folder. When anything acts weird, `pwd` first.

## Looking around: `ls`

`ls` ("**l**i**s**t") shows what's in the current folder:

```bash
ls
```

```text
git-playground  second-brain  Documents  Downloads
```

Some files are **hidden**: any name starting with a dot, like `.gitignore` — or `.git`, the folder where git keeps a repository's entire history (Lesson 2 introduces it). `ls` politely omits them. Add the `-a` flag ("**a**ll") to see everything:

```bash
ls -a
```

```text
.  ..  .gitignore  git-playground  second-brain  Documents  Downloads
```

(The `.` and `..` at the front are the shorthands from the table above — every folder contains them.) You can also point `ls` at a folder you're *not* standing in: `ls git-playground` lists that folder's contents from wherever you are.

## Moving: `cd`

`cd` ("**c**hange **d**irectory") moves you:

```bash
cd git-playground
```

The prompt usually updates to show your new location. No news is good news — `cd` says nothing when it works, and complains (`No such file or directory`) when it can't find the folder. The moves you'll use daily:

| Command | Where it takes you |
|---------|--------------------|
| `cd git-playground` | Into the folder `git-playground` (it must exist where you are) |
| `cd ..` | Up one level, to the parent |
| `cd ~` (or just `cd`) | Home, from anywhere |
| `cd -` | Back to wherever you just were |
| `cd ~/git-playground` | Straight to that folder from *anywhere* — a full path works no matter where you stand |

### The three keyboard tricks

These turn the terminal from tedious to pleasant. **Learn them now; thank yourself later.**

1. **Tab completes names.** Type `cd git-p` and press **Tab** — the shell finishes `git-playground` for you. If nothing happens, press Tab *twice* to see the candidates. Nobody types full folder names, and Tab never makes typos.
2. **↑ repeats history.** The up arrow brings back your previous commands — press it a few times to scroll back, edit if needed, Enter to rerun.
3. **`q` quits, `Ctrl+C` cancels.** When output fills more than a screen, many commands (including `git log`, constantly, starting in Lesson 3) hand it to a viewer called a **pager**: you scroll with **Space** or the arrow keys, and **press `q` to get back to your prompt**. And if a command is stuck or you typed something you regret mid-line, **`Ctrl+C`** cancels it and gives you a fresh prompt. If your terminal ever seems frozen, it's almost always waiting in a pager (press `q`) or mid-command (press `Ctrl+C`).

## Making folders and viewing files

`mkdir` ("**m**a**k**e **dir**ectory") creates a folder; `cat` prints a file's contents right into the terminal:

```bash
mkdir recipes
cat shopping.md
```

```text
- Milk
- Eggs
```

`cat` is perfect for short files. For long ones, `less shopping.md` opens that same pager you just met — scroll with Space, leave with `q`.

You can also create a small file *without* an editor, using `echo` (which just prints text) and an arrow that redirects the text into a file:

```bash
echo "- Milk" > shopping.md
echo "- Eggs" >> shopping.md
```

**Mind the arrows: `>` replaces the whole file; `>>` adds to the end.** A single `>` pointed at a file you care about will happily wipe it. A few later exercises use `>>` to append a quick line to a note — now you know what it's doing.

## Editing files

For real editing you want an editor. Two perfectly good options — use whichever feels better:

- **A graphical editor you already like** — VS Code, or even TextEdit/Notepad. A repository's files are ordinary files; git does not care what app edits them. Open the folder, edit, save, done.
- **`nano`, the beginner-friendly terminal editor** — handy because it's right there in the terminal, already installed on macOS, Linux, and Git Bash:

```bash
nano shopping.md
```

Type normally. The cheat-bar at the bottom lists shortcuts, where `^` means Ctrl: **`Ctrl+O` then Enter saves** ("write **O**ut"), **`Ctrl+X` exits**. That's the whole nano course.

> **The vim escape hatch.** Someday a git command (often a merge, in Lesson 6's world) may drop you into a stern full-screen editor called **vim** without asking — it's git's default on many systems. If your terminal suddenly looks alien and typing does strange things: press **Esc**, type **`:q!`**, press **Enter**. That's vim for "quit without saving," and it gets you out unharmed. (In Lesson 2 you'll configure git; adding `git config --global core.editor nano` there makes git open friendly nano instead, forever.)

## Copying, moving, and deleting

| Command | What it does |
|---------|--------------|
| `cp shopping.md backup.md` | **C**o**p**ies a file (original stays) |
| `mv shopping.md recipes/` | **M**o**v**es a file into a folder |
| `mv shopping.md groceries.md` | Same command, second job: **renames** |
| `rm groceries.md` | **R**e**m**oves a file — careful! |
| `rm -r recipes` | Removes a folder and everything in it — very careful! |

**`rm` has no trash can and no undo.** Deleted means gone. Treat it with respect, read the name twice before pressing Enter — and take heart: from Lesson 3 onward, files that are committed in git *can* be resurrected (Lesson 10 is an entire lesson about undoing mistakes). One of git's quiet gifts is making `rm` much less scary.

(A small heads-up for later: inside a repository, git has its own `git mv` and `git rm` that do the same jobs *and* tell git about it — Lesson 5 introduces them. Outside a repo, plain `mv` and `rm` are the tools.)

## The commands

| Command | What it does |
|---------|--------------|
| `pwd` | Prints the folder you're standing in |
| `ls` / `ls -a` | Lists the current folder's contents / including hidden files |
| `cd <folder>` / `cd ..` / `cd ~` / `cd -` | Move into a folder / up one / home / back |
| `mkdir <name>` | Creates a folder |
| `cat <file>` / `less <file>` | Prints a file / views it in the pager (`q` to quit) |
| `echo "text" > <file>` / `>> <file>` | Writes text into a file (replace) / onto its end (append) |
| `nano <file>` | Edits a file in the terminal (`Ctrl+O` save, `Ctrl+X` exit) |
| `cp <from> <to>` | Copies a file |
| `mv <from> <to>` | Moves or renames a file |
| `rm <file>` / `rm -r <folder>` | Deletes — permanently, no trash can |

## Try it

A ten-minute guided tour. Everything happens in a throwaway folder, and you'll delete it at the end — nothing here can hurt anything.

1. **Open your terminal** and find out where you are:

   ```bash
   pwd
   ls
   ```

   You'll see your home folder's path, then its contents. That's the view from home.

2. **Make a practice folder and step inside:**

   ```bash
   mkdir terminal-practice
   cd terminal-practice
   pwd
   ```

   ```text
   /home/ada/terminal-practice
   ```

   (Your path will show your own username, and `/Users/...` on a Mac — that's fine.)

3. **Create a file with `echo`, then look at it:**

   ```bash
   echo "- Milk" > shopping.md
   echo "- Eggs" >> shopping.md
   cat shopping.md
   ```

   ```text
   - Milk
   - Eggs
   ```

   One `>` to create, then `>>` to append — if you see only `- Eggs`, you typed `>` the second time and replaced the file; just redo the two echoes.

4. **Edit it properly.** Run `nano shopping.md`, add a line `- Bread`, then save and exit: `Ctrl+O`, Enter, `Ctrl+X`. Confirm with `cat shopping.md` — three lines now.

5. **Practice Tab and ↑.** Type `cat shop` and press **Tab** — watch the name complete itself, then Enter. Now press **↑** twice to bring back an earlier command and run it again. These two keys are the difference between fighting the terminal and gliding through it.

6. **Organize with folders, copies, and moves:**

   ```bash
   mkdir lists
   mv shopping.md lists/
   cp lists/shopping.md backup.md
   ls
   ls lists
   ```

   ```text
   backup.md  lists
   shopping.md
   ```

   The original now lives in `lists/`; `backup.md` is an independent copy sitting next to it.

7. **Step out and look back in:**

   ```bash
   cd ..
   pwd
   ls terminal-practice
   ```

   You're back home, listing the practice folder from outside — proof you can inspect a folder without standing in it.

8. **Clean up.** Read this one twice before pressing Enter — it's the permanent one:

   ```bash
   rm -r terminal-practice
   ls
   ```

   The folder is gone from the listing, and the tour is over.

**Checkpoint:** you created, filled, edited, reorganized, and removed a folder entirely from the terminal — and `ls` now shows your home folder back exactly as it started. Those are all the terminal muscles this course needs.

## Common pitfalls

- **Being in the wrong folder.** The single biggest source of "git is broken" is really "I'm not standing in my repository." Make `pwd` your reflex whenever anything acts confused.
- **Typing the `$`.** The `$` (or `%`) is the prompt — the terminal prints it, you never type it. This course's command blocks omit it so they're safe to copy.
- **Spaces and capitals in names.** `my notes.md` needs quotes every single time; `Notes.md` ≠ `notes.md`. Stick to lowercase-with-dashes (`book-idea.md`) and both problems vanish — conveniently, that's already your second brain's naming convention.
- **A "frozen" terminal.** It's almost never frozen — it's a pager waiting for `q`, or a half-typed command waiting for `Ctrl+C`, or (later, rarely) vim waiting for `Esc` `:q!` Enter.
- **Trusting `rm`.** No trash can, no undo. Pause on every `rm`, and treat `rm -r` like the power tool it is.

## Recap

- The **terminal** runs a **shell** that reads commands shaped like `command -flags arguments`; Enter runs them, and the `$` prompt is never typed.
- You're always standing in one folder: **`pwd`** says where, **`ls`** (and `ls -a` for hidden files) says what's here, **`cd`** moves you; `~` is home and `..` is up.
- **`mkdir`**, **`cat`**/`less`, **`echo >` / `>>`**, **`nano`**, **`cp`**, **`mv`**, **`rm`** — create, view, write, edit, copy, move, delete. `>` replaces while `>>` appends, and `rm` is forever.
- **Tab** completes, **↑** repeats, **`q`** leaves the pager, **`Ctrl+C`** cancels — the four keys of terminal comfort.
- When in doubt: `pwd`, then `ls`, then breathe. Most terminal confusion is location confusion.

## Check yourself

1. You open a terminal and want to end up inside `~/git-playground/inbox`, checking each step. Which commands, in order?

   <details><summary>Answer</summary>
   <code>cd ~/git-playground</code> then <code>cd inbox</code> (or <code>cd ~/git-playground/inbox</code> in one hop), with <code>pwd</code> anytime to confirm — it should print something like <code>/home/ada/git-playground/inbox</code>.
   </details>

2. `ls` shows nothing called `.git` in your repository folder. Is the history gone?

   <details><summary>Answer</summary>
   No — names starting with a dot are hidden, and plain <code>ls</code> skips them. <code>ls -a</code> reveals <code>.git</code>.
   </details>

3. What's the difference between `echo "hi" > note.md` and `echo "hi" >> note.md`, and which one is dangerous?

   <details><summary>Answer</summary>
   <code>&gt;</code> replaces the file's entire contents with <code>hi</code>; <code>&gt;&gt;</code> appends <code>hi</code> to the end. The single <code>&gt;</code> is the dangerous one — pointed at a file you care about, it silently wipes it.
   </details>

4. You ran `git log` (you'll meet it in Lesson 3), and now the terminal shows a colon and won't take commands. What happened, and what do you press?

   <details><summary>Answer</summary>
   The output was longer than the screen, so it opened in the pager. Scroll with Space or the arrows, and press <code>q</code> to quit back to your prompt. Nothing is frozen or broken.
   </details>

5. Why does this course name files like `book-idea.md` instead of `Book Idea.md`?

   <details><summary>Answer</summary>
   Spaces force you to quote the name in every command, and capitals invite case-typos since names are case-sensitive. Lowercase-with-dashes needs no quotes and no memory of capitalization — which is exactly the naming convention your second brain already uses.
   </details>

**Next:** [Lesson 1 — What Are Git and GitHub?](01-what-is-git-and-github.md)
