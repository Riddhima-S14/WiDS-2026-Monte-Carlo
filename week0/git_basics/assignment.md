# Week 0 Git Assignment: Your First Fork

**Time:** about 45–60 minutes  **Read first:** [`README.md`](README.md) in this folder

You'll set up the fork you'll use for the rest of the project, and practise everything you need along the way: committing, branching, pull requests, staying up to date with the mentors' repo, and fixing a merge conflict.

Each part ends with a ✅ **Checkpoint** so you can confirm you're on track before moving on.

---

## Part A: Setup

**Task 1.** Install Git, set your name and email, and sign in with `gh auth login` (README §2).

**Task 2.** Fork the course repo, clone **your fork**, and add the mentors' repo as `upstream` (README §3).

**Task 3.** Explore the history you just downloaded:

```bash
git log --oneline -15
git log --oneline --grep="typos"
```

The second command finds the commit that fixed typos in the NumPy tutorial. Copy its short hash (the 7 characters at the start of the line) and run:

```bash
git show --stat <hash>
git show <hash>
```

✅ **Checkpoint:** `git remote -v` lists both `origin` (your fork) and `upstream` (Riddhima-S14). You can explain what `git show` displayed.

---

## Part B: Your First Commits

**Task 4.** Create a practice branch:

```bash
git switch -c git-practice
```

**Task 5.** Create a folder `my_work/` and a file `my_work/about_me.md` containing:

```markdown
# About Me

Name: <your name>
Favourite casino game: <your answer>
One thing I want to learn in this project: <your answer>
```

Run `git status` and notice the file is listed as **untracked**. Then stage and commit it:

```bash
git add my_work/about_me.md
git commit -m "Add about me"
```

**Task 6.** Create `my_work/dice.py`:

```python
import numpy as np

rng = np.random.default_rng(seed=0)
rolls = rng.integers(1, 7, size=1000)
print("Average of", len(rolls), "rolls:", rolls.mean())
```

Run it (`python my_work/dice.py`) to check it works, then commit it with a sensible message.

**Task 7.** Change `size=1000` to `size=100_000`. **Before staging**, run:

```bash
git diff
```

Lines starting with `-` were removed and lines starting with `+` were added. Commit the change.

**Task 8.** Practise undoing. Add a line of nonsense anywhere in `dice.py` and save. Run `git status`, then throw the change away:

```bash
git restore my_work/dice.py
```

Check that the file is back to how it was.

**Task 9.** Make a `.gitignore` in the top folder of the repo, containing the three lines from README §6. Commit it.

✅ **Checkpoint:** `git log --oneline` shows at least 4 new commits on `git-practice`, each with a clear message. `git status` says *"nothing to commit, working tree clean"*.

---

## Part C: Push and Open a Pull Request

**Task 10.** Push your branch to your fork:

```bash
git push -u origin git-practice
```

**Task 11.** On GitHub, open **your fork** and click **Compare & pull request**.

> ⚠️ **Important:** GitHub will suggest opening the PR against **Riddhima-S14/WiDS-2026-Monte-Carlo**. Change the **base repository** dropdown to **your own fork** (`<your-username>/WiDS-2026-Monte-Carlo`, base: `main`). Don't open practice PRs on the mentors' repo.

Give the PR a title and a one-line description, create it, then click **Merge pull request**.

**Task 12.** Bring the merged `main` back to your laptop:

```bash
git switch main
git pull
```

✅ **Checkpoint:** On GitHub, your fork's `main` branch shows `my_work/`, and the PR is marked **Merged**.

---

## Part D: Staying Up to Date with the Mentors

**Task 13.** Each week you'll pull in new material like this. Do it now so you know how:

```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

If it says *"Already up to date"*, that's fine: it means you have everything.

**Task 14.** Before starting any notebook from now on, make your own copy of it (README §5). Make your Week 1 copies now:

```bash
cp week1/01_monte_carlo_classics.ipynb week1/01_monte_carlo_classics_mine.ipynb
cp week1/02_sampling_error_and_confidence_intervals.ipynb week1/02_sampling_error_and_confidence_intervals_mine.ipynb
```

Commit and push them.

✅ **Checkpoint:** `git log --oneline upstream/main -1` and `git log --oneline main` both contain the mentors' latest commit.

---

## Part E: A Merge Conflict, on Purpose (Bonus)

Merge conflicts look scary the first time. Here's a safe one.

**Task 15.** Create two branches that change **the same line** in different ways:

```bash
git switch -c conflict-a
# edit my_work/about_me.md: set your favourite game to "Blackjack"
git commit -am "Favourite game: Blackjack"

git switch main
git switch -c conflict-b
# edit the same line: set it to "Roulette"
git commit -am "Favourite game: Roulette"
```

**Task 16.** Merge both into `main`:

```bash
git switch main
git merge conflict-a      # this one merges cleanly
git merge conflict-b      # this one conflicts!
```

Resolve the conflict by following README §7: pick one answer (or write both), remove the markers, then `git add` and `git commit`. Run `git log --oneline --graph` and look at the shape of the history. Finally, `git push`.

✅ **Checkpoint:** `git log --oneline --graph` shows the two branches joining back together in a merge commit.

---

## Submission

1. Save a snapshot of your history and commit it:

   ```bash
   git log --oneline --graph --all -30 > my_work/git_log.txt
   git add my_work/git_log.txt
   git commit -m "Add git log for Week 0 git assignment"
   git push
   ```

2. Send the link to **your fork** (`https://github.com/<your-username>/WiDS-2026-Monte-Carlo`) to your mentors.

### Final checklist

- [ ] Fork exists and `upstream` is set up
- [ ] `my_work/about_me.md`, `my_work/dice.py` and `.gitignore` are on your fork's `main`
- [ ] At least one PR **in your own fork** is merged
- [ ] Your fork's `main` includes the mentors' latest commits
- [ ] `_mine` copies of the Week 1 notebooks are committed
- [ ] `my_work/git_log.txt` is committed
- [ ] *(Bonus)* A merge conflict resolved and pushed
