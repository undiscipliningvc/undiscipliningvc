Team Git Workflow Cheat-Sheet
=============================

You each work in your **own personal branch** (`dev-sophia`, `dev-kira`,
`dev-kate`, `dev-christine`). When your work is ready, you push it up to
`dev`. **Only Sophia** pushes `dev → stage → master`.

> **Windows users --- do this once:** set your VS Code terminal to Git
> Bash so your commands match everyone else's. Open a terminal
> (**Terminal → New Terminal**), click the dropdown arrow (⌄) next to the
> `+` in the terminal panel, choose **Select Default Profile**, and pick
> **Git Bash**. Open a new terminal and you're set. Then use every
> command below exactly as written. (Mac/Linux users: your default
> terminal already works --- nothing to change.)

-   **SYNC** --- pull the team's shared progress *into* your branch. Run
    often. Then do whatever development you're doing *in your own
    branch*. Commit and sync as needed.
-   **PUSH** --- when you are ready, push your finished work *from* your
    branch up to `dev`. Run when a feature is done.
-   **RELEASE** --- push `dev → stage → master`. **Sophia only** (see
    below)**.**

> In every command below, replace `dev-yourname` with **your own** branch
> name (for example, `dev-kira`).

One-time setup: get your repo in sync
-------------------------------------

Do this once so everyone starts from the same place.

**0. Take any files you've been working on and move them to your
desktop.** You can add these files in later, as if it was new work. In
Visual Studio Code, undo any changes so that your branch is unedited.

**1. Push any work you've already committed on your branch:**

    git checkout dev-yourname && git push

**2. Pull the latest** `dev` **into your branch** (resolve any conflicts
here, on your branch):

    git fetch origin && git checkout dev && git pull && git checkout dev-yourname && git merge dev --no-edit && git push

**3. Sophia only --- realign** `stage` **and** `master` **to**
`dev`**:**

    git fetch origin && git checkout dev && git pull && git checkout stage && git pull && git merge dev --no-edit && git push && git checkout master && git pull && git merge stage --no-edit && git push && git checkout dev

After this, every personal branch contains the same `dev`, and
`stage`/`master` match it.

Everyday workflow
-----------------

### SYNC --- run often, each time you start to work (and always right before you push from your branch to dev)

Pulls the latest shared `dev` into your personal branch so you're never
far behind.

    git fetch origin && git checkout dev && git pull && git checkout dev-yourname && git merge dev --no-edit && git push

### PUSH --- when your feature is ready to go into `dev`

Syncs first (so conflicts resolve on *your* branch), then merges your
branch up into `dev`.

    git fetch origin && git checkout dev && git pull && git checkout dev-yourname && git merge dev --no-edit && git push && git checkout dev && git merge dev-yourname --no-edit && git push && git checkout dev-yourname

RELEASE --- Sophia only
-----------------------

When it's time to ship to production (i.e., master). **No one else runs
this.**

    git fetch origin && git checkout dev && git pull && git checkout stage && git pull && git merge dev --no-edit && git push && git checkout master && git pull && git merge stage --no-edit && git push && git checkout dev

If something goes wrong
-----------------------

**A command stops on a merge conflict.** Resolve the conflicted files
*first*, then:

    git add -A && git commit --no-edit && git push

You're always resolving on your own branch --- the safe place for it.

**If the final** `git push` **gets rejected,** it means that a teammate
pushed to `dev` first. Just re-run the whole **SYNC** (or **PUSH**)
command you were running --- because it starts with `git fetch` and
`git pull`, the second time it pulls their change in and goes through.

The two rules that keep this clean
----------------------------------

1.  **Sync frequently.** Small, frequent merges = tiny painless
    conflicts. Rare merges = big messy ones.

2.  **Only Sophia touches** `stage` **and** `master`**.** Everyone else
    stops at `dev`.
