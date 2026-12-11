# Git & GitHub for This Project

All the course material for *Can You Beat the House?* lives on GitHub, and new notebooks are added every week. To keep up, you need to be able to:

1. Get your own copy of the repository.
2. Save your work as you go.
3. Pull in each new week's material without losing what you've done.

This guide covers just enough Git to do that. When you've read it, do the hands-on exercise in [`assignment.md`](assignment.md) (about 45–60 minutes).

---

## 1. The Ideas (5 minutes)

| Term | What it means |
|---|---|
| **Repository (repo)** | A project folder whose full history Git tracks. |
| **Commit** | A saved snapshot of your files, with a message saying what changed. Your history is a chain of commits. |
| **Branch** | A separate line of commits. You make one to try something without touching `main`. |
| **`main`** | The default branch: the "official" version of the project. |
| **Clone** | Downloading a repo from GitHub to your laptop. |
| **Fork** | Your own copy of someone else's repo, on GitHub. You can change it freely. |
| **Remote** | A copy of the repo somewhere else (usually GitHub). `origin` = your fork, `upstream` = the mentors' repo. |
| **Push / Pull** | Push sends your commits to GitHub; pull brings commits from GitHub to your laptop. |
| **Pull Request (PR)** | A request on GitHub to merge one branch into another, where the changes can be reviewed first. |

### Where your changes live

A change moves through three places before it's safely saved:

```
  working folder   ──git add──▶   staging area   ──git commit──▶   history
 (files you edit)               (what goes into                (saved snapshots)
                                 the next commit)
```

`git status` tells you which files are in which place. **When in doubt, run `git status`.**

---

## 2. One-Time Setup

### Install Git

- **macOS:** run `xcode-select --install` in Terminal (or `brew install git` if you use Homebrew).
- **Windows:** install [Git for Windows](https://git-scm.com/download/win) with the default options, then use **Git Bash** for the commands below.
- **Linux:** `sudo apt install git` (Ubuntu/Debian).

Check that it worked:

```bash
git --version
```

### Tell Git who you are

Use the **same email as your GitHub account**, so your commits show up under your name:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

### Sign in to GitHub from the terminal

GitHub **does not accept your account password** for `git push`. The easiest fix is the GitHub CLI:

- **macOS:** `brew install gh`  **Windows:** `winget install --id GitHub.cli`  **Linux:** see [cli.github.com](https://cli.github.com)

```bash
gh auth login
```

Choose **GitHub.com → HTTPS → Yes (authenticate Git) → Login with a web browser**, and follow the steps. You only need to do this once.

> Windows users: Git for Windows usually opens a browser sign-in window the first time you push, so you may not need `gh`.

---

## 3. How We Use Git in This Project (the Fork Workflow)

You can't push to the mentors' repo directly. Instead, you work in your own fork:

```
   Riddhima-S14/WiDS-2026-Monte-Carlo        ← mentors' repo ("upstream")
                │  Fork (button on GitHub)
                ▼
   <your-username>/WiDS-2026-Monte-Carlo     ← your fork ("origin")
                │  git clone
                ▼
         folder on your laptop                ← where you work
```

**Set it up once:**

1. Open <https://github.com/Riddhima-S14/WiDS-2026-Monte-Carlo> and click **Fork** (top right) → **Create fork**.
2. Clone **your fork** (replace `<your-username>`):

   ```bash
   git clone https://github.com/<your-username>/WiDS-2026-Monte-Carlo.git
   cd WiDS-2026-Monte-Carlo
   ```

3. Connect the mentors' repo as `upstream`, so you can pull new weeks later:

   ```bash
   git remote add upstream https://github.com/Riddhima-S14/WiDS-2026-Monte-Carlo.git
   git remote -v        # should list both origin and upstream
   ```

---

## 4. The Everyday Loop

```bash
git status                      # what changed?
git add path/to/file            # stage a file (or: git add .  for everything)
git commit -m "Short message"   # save a snapshot
git push                        # send it to your fork on GitHub
```

**Commit often.** Small commits with clear messages are easier to understand and to undo.

| Good message | Bad message |
|---|---|
| `Add Monty Hall simulation` | `update` |
| `Fix off-by-one in dice range` | `changes` |
| `Plot running average for 10k rolls` | `asdf` |

Working on a branch (recommended for anything you're unsure about):

```bash
git switch -c my-experiment     # create a branch and move onto it
# ...edit, add, commit...
git push -u origin my-experiment
git switch main                 # go back to main
```

---

## 5. Getting Each New Week's Material

When the mentors add a new week, bring it into your fork:

```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

### ⚠️ Work on a copy of each notebook

If you fill in TODOs directly in the mentors' notebook, and the mentors later fix something in that same notebook, `git merge upstream/main` will give you a **merge conflict** inside a `.ipynb` file. Those are painful to fix.

To avoid this, **make a copy of each notebook before you start** and work only in the copy:

```bash
cp week1/01_monte_carlo_classics.ipynb week1/01_monte_carlo_classics_mine.ipynb
```

The mentors never touch your `_mine` files, so updates always merge cleanly.

---

## 6. Jupyter Notebooks and Git

- **Before committing a notebook,** use **Kernel → Restart & Run All**. This makes sure the saved outputs really come from the code in the file.
- **Don't commit junk.** Create a file called `.gitignore` in the top folder of your repo containing:

  ```
  .ipynb_checkpoints/
  __pycache__/
  .DS_Store
  ```

  Git will then ignore those files.
- **Don't commit huge files** (large datasets, videos). GitHub rejects files over 100 MB.

---

## 7. Oops! Fixing Common Mistakes

| Problem | Fix |
|---|---|
| I edited a file and want to throw the changes away | `git restore file.py` ⚠️ the changes are gone for good |
| I staged a file by mistake | `git restore --staged file.py` (your edits are kept) |
| Typo in my last commit message (not pushed yet) | `git commit --amend -m "Better message"` |
| Forgot to include a file in my last commit (not pushed yet) | `git add file.py` then `git commit --amend --no-edit` |
| `git push` is rejected with "fetch first" / "non-fast-forward" | Someone (or you, from another computer) pushed first. Run `git pull`, then `git push` again. |
| Merge conflict | See below. |
| Push asks for a password and fails | Run `gh auth login` (see Setup). |
| "You are in 'detached HEAD' state" | `git switch main` |

**Never run `git push --force` on `main`** unless you're completely sure. It can wipe out commits on GitHub.

### Resolving a merge conflict

Git marks the clashing part of the file like this:

```
<<<<<<< HEAD
Favourite casino game: Blackjack
=======
Favourite casino game: Roulette
>>>>>>> other-branch
```

1. Open the file and edit that section to what it **should** say. Delete the `<<<<<<<`, `=======` and `>>>>>>>` lines.
2. `git add the-file`
3. `git commit` (Git fills in the message for you; save and close the editor).

Want to back out instead? Run `git merge --abort`, and everything goes back to how it was before the merge.

> **Stuck in a strange text editor after `git commit`?** That's Vim. Type `:wq` and press Enter to save and exit. To switch to an easier editor: `git config --global core.editor "nano"`.

---

## 8. Cheat Sheet

| Command | What it does |
|---|---|
| `git status` | Show what's changed and what's staged |
| `git add <file>` / `git add .` | Stage one file / everything |
| `git commit -m "msg"` | Save staged changes as a commit |
| `git log --oneline --graph` | Show history compactly |
| `git diff` | Show unstaged changes line by line |
| `git switch -c <name>` | Create a new branch and switch to it |
| `git switch <name>` | Switch to an existing branch |
| `git merge <branch>` | Merge another branch into the current one |
| `git push` / `git pull` | Send / receive commits |
| `git fetch upstream` | Download the mentors' latest commits (without merging) |
| `git restore <file>` | Throw away unstaged changes to a file |

---

## 9. Learn More

- [Learn Git Branching](https://learngitbranching.js.org/): an interactive visual game. The best way to understand branches.
- [GitHub Skills](https://skills.github.com/): short hands-on courses inside GitHub.
- [Pro Git](https://git-scm.com/book/en/v2): the free official book. Chapters 1–3 cover everything here and more.
