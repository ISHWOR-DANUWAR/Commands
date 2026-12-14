# Git and GitHub complete guide: beginner to professional
 
*Last updated: December 2026*
 
Git tracks every change to your code locally; GitHub hosts that history online so teams can review, automate and ship it. This guide runs from your first commit to the workflows used in professional teams. Each level builds on the one before, so beginners can stop after section 4 and come back later.
 
## Table of contents
 
- [1. Core concepts](#1-core-concepts)
- [2. Beginner: everyday commands](#2-beginner-everyday-commands)
- [3. Branching and merging](#3-branching-and-merging)
- [4. Remotes and GitHub basics](#4-remotes-and-github-basics)
- [5. Intermediate: undo, stash, tags, rebase](#5-intermediate-undo-stash-tags-rebase)
- [6. Advanced: history surgery and power tools](#6-advanced-history-surgery-and-power-tools)
- [7. Professional workflows and team conventions](#7-professional-workflows-and-team-conventions)
- [8. GitHub professional features](#8-github-professional-features)
- [9. Troubleshooting, best practices and cheat sheet](#9-troubleshooting-best-practices-and-cheat-sheet)
 
## 1. Core concepts
 
Git is a distributed version control system: every clone holds the full project history, so most commands work offline. GitHub is a hosting platform built around Git that adds pull requests, issues, CI/CD and access control.
 
| Concept | What it means |
| --- | --- |
| Repository (repo) | A project folder plus its full history, stored in the hidden `.git` directory |
| Working directory | The files you see and edit on disk |
| Staging area (index) | A holding area for the changes you will put in the next commit |
| Commit | A saved snapshot of the staged files, with an author, a message and a unique SHA hash |
| HEAD | A pointer to the commit you currently have checked out, usually the tip of your branch |
| Branch | A movable pointer to a commit; lets you work on features in isolation |
| Merge | Combines the history of two branches |
| Rebase | Replays your commits on top of another branch to keep history linear |
| Remote | A copy of the repo hosted elsewhere, usually called `origin` on GitHub |
| Clone | A full local copy of a remote repo |
| Fork | Your own GitHub copy of someone else's repo, used to contribute to projects you can't push to |
| Pull request (PR) | A GitHub request to merge one branch into another, with review and checks |
| Tag | A fixed label on a commit, usually a release version such as `v1.2.0` |
| `.gitignore` | A file listing paths Git should never track (build output, secrets, `node_modules`) |
 
Every file moves through the same states: untracked or modified in the working directory, staged with `git add`, committed to the local repo with `git commit`, then shared with `git push`.
 
```mermaid
flowchart LR
    W["Working directory<br/>files you edit"] -- "git add" --> S["Staging area<br/>the next commit"]
    S -- "git commit" --> L["Local repository<br/>history in .git"]
    L -- "git push" --> R["Remote (GitHub)<br/>shared origin"]
    R -. "git fetch / git pull" .-> L
    L -. "git reset --soft" .-> S
    S -. "git restore --staged" .-> W
```
 
Solid arrows move work forward toward GitHub; dashed arrows bring it back (`git pull` updates both your history and your files).
 
## 2. Beginner: everyday commands
 
Ten commands cover most daily work: configure once, then repeat status, add, commit, push.
 
### Install and configure (one time)
 
```bash
git --version                                   # check Git is installed
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main     # new repos start on 'main'
git config --global core.editor "code --wait"   # VS Code as editor
git config --global pull.rebase false           # pull = merge (or true for rebase)
git config --list --show-origin                 # see all settings and where they come from
```
 
Config lives at three levels: `--system` (all users), `--global` (you, in `~/.gitconfig`) and `--local` (one repo, in `.git/config`). The most specific level wins.
 
### Start a repository
 
```bash
git init                       # turn the current folder into a repo
git clone <url>                # copy an existing repo, e.g. from GitHub
git clone <url> my-folder      # clone into a named folder
```
 
### The basic cycle
 
```bash
git status                     # what changed, what is staged
git status -s                  # short form
git add file.txt               # stage one file
git add .                      # stage everything in this folder
git add -p                     # stage chunk by chunk (review as you go)
git commit -m "Add login form" # commit staged changes
git commit -am "Fix typo"      # stage tracked files and commit in one step
```
 
### Inspect history and changes
 
```bash
git log                        # full history
git log --oneline --graph --all --decorate   # compact visual history
git log -p file.txt            # history of one file, with diffs
git show <commit>              # one commit in detail
git diff                       # unstaged changes
git diff --staged              # staged changes (what will be committed)
git diff main..feature         # difference between two branches
```
 
### Ignore files
 
Create `.gitignore` in the repo root before the first commit:
 
```text
node_modules/
dist/
.env
*.log
.DS_Store
```
 
A file already committed stays tracked; remove it from tracking with `git rm --cached .env` and commit. Templates for every language are at [github.com/github/gitignore](https://github.com/github/gitignore).
 
### Move, rename and delete
 
```bash
git mv old.js new.js           # rename, tracked by Git
git rm file.txt                # delete and stage the deletion
git rm --cached file.txt       # stop tracking but keep the file on disk
```
 
### Good commit messages
 
- Write a short summary line in the imperative, under about 50 characters: `Add password reset email`.
- Leave a blank line, then explain why the change was made if it isn't obvious.
- Commit one logical change at a time, small and often.
 
## 3. Branching and merging
 
Branches are cheap pointers, so professionals create one for every feature or fix and never commit straight to `main`.
 
### Branch commands
 
```bash
git branch                     # list local branches (* = current)
git branch -a                  # include remote branches
git branch -v                  # with last commit on each
git branch feature/login       # create a branch
git switch feature/login       # move to it (modern command)
git switch -c feature/login    # create and switch in one step
git checkout -b feature/login  # older equivalent, still common
git branch -m old-name new-name  # rename
git branch -d feature/login    # delete a merged branch
git branch -D feature/login    # force-delete an unmerged branch
git branch --merged            # branches already merged into current
```
 
### Merging
 
```bash
git switch main
git merge feature/login        # bring feature into main
git merge --no-ff feature/login  # always create a merge commit
git merge --squash feature/login # combine all feature commits into one staged change
git merge --abort              # cancel a merge in progress
```
 
| Merge type | When it happens | Result |
| --- | --- | --- |
| Fast-forward | `main` has no new commits since the branch started | Pointer just moves forward; no merge commit |
| Three-way | Both branches have new commits | A merge commit with two parents |
| Squash | You choose `--squash` (or Squash and merge on GitHub) | One new commit; the branch history is not kept |
 
### Resolving conflicts
 
A conflict happens when both branches changed the same lines. Git pauses and marks the file:
 
```text
<<<<<<< HEAD
const timeout = 30;
=======
const timeout = 60;
>>>>>>> feature/login
```
 
1. Run `git status` to see the conflicted files.
2. Edit each file: keep the right code and delete the `<<<<<<<`, `=======` and `>>>>>>>` markers.
3. Stage the fixed files with `git add <file>`.
4. Finish with `git commit` (for a merge) or `git rebase --continue` (for a rebase).
 
Useful helpers: `git mergetool` opens a visual tool, `git checkout --ours file` or `--theirs file` takes one side whole, and `git config --global merge.conflictstyle zdiff3` shows the original text too, which makes conflicts easier to read.
 
### Branch naming conventions
 
- `feature/user-auth`, `fix/login-timeout`, `hotfix/payment-crash`, `chore/update-deps`, `docs/readme`
- Add a ticket number when your team uses one: `feature/JIRA-123-user-auth`.
 
## 4. Remotes and GitHub basics
 
A remote links your local repo to GitHub; `fetch` downloads, `pull` downloads and merges, `push` uploads.
 
### Remote commands
 
```bash
git remote -v                          # list remotes and URLs
git remote add origin git@github.com:user/repo.git
git remote set-url origin <new-url>    # change URL (e.g. HTTPS to SSH)
git remote rename origin upstream
git remote remove upstream
 
git fetch                              # download new commits, change nothing locally
git fetch --all --prune                # all remotes; drop deleted remote branches
git pull                               # fetch + merge into current branch
git pull --rebase                      # fetch + rebase (cleaner history)
 
git push -u origin feature/login       # first push; -u sets upstream tracking
git push                               # later pushes
git push origin --delete feature/login # delete remote branch
git push --force-with-lease            # safe force-push after a rebase
```
 
Never use plain `git push --force` on a shared branch. `--force-with-lease` refuses if someone else pushed in the meantime.
 
### Connect to GitHub with SSH
 
```bash
ssh-keygen -t ed25519 -C "you@example.com"   # create a key
cat ~/.ssh/id_ed25519.pub                     # copy this public key
# GitHub > Settings > SSH and GPG keys > New SSH key > paste
ssh -T git@github.com                         # test the connection
```
 
With HTTPS, GitHub no longer accepts your account password: use a personal access token, or sign in once with the GitHub CLI (`gh auth login`), which stores credentials for you.
 
### Push an existing local project to a new GitHub repo
 
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:user/repo.git
git push -u origin main
```
 
### Key GitHub features
 
| Feature | What it is for |
| --- | --- |
| Repository | Hosts code; public or private; has README, license, settings |
| README.md | The project's front page: what it does, how to install and run it |
| Issues | Track bugs, tasks and feature requests; labels, assignees, milestones |
| Pull requests | Propose, review, discuss and merge changes |
| Fork | Your own copy of another user's repo |
| Stars and watch | Bookmark a repo; get notified of activity |
| Discussions | Forum-style Q&A for a project |
| Wiki and Pages | Project docs; free static site hosting from a repo |
| Gists | Share single snippets or files |
 
### Open-source contribution flow (fork and pull request)
 
1. Fork the repo on GitHub, then clone your fork: `git clone git@github.com:you/project.git`.
2. Add the original as upstream: `git remote add upstream git@github.com:owner/project.git`.
3. Create a branch: `git switch -c fix/typo-in-docs`.
4. Commit and push to your fork: `git push -u origin fix/typo-in-docs`.
5. Open a pull request from your branch to the original repo's `main`.
6. Keep your fork current: `git fetch upstream` then `git rebase upstream/main` (or `git merge upstream/main`).
 
### Pull request essentials
 
- Write a clear title and description: what changed, why, how to test, screenshots for UI.
- Link issues with keywords such as `Closes #42`, so merging the PR closes the issue.
- Open a draft PR to get early feedback before the work is finished.
- Request reviewers, respond to comments, push fixes to the same branch: the PR updates automatically.
- Merge options: merge commit, squash and merge, or rebase and merge. Delete the branch afterwards.
 
## 5. Intermediate: undo, stash, tags, rebase
 
Knowing how to undo safely is what separates intermediate users from beginners. The rule: rewrite only history that you have not pushed; on shared branches, use `revert`.
 
### Undoing changes
 
```bash
git restore file.txt              # discard unstaged edits to a file
git restore --staged file.txt     # unstage, keep the edits
git restore --source=HEAD~2 file.txt  # bring back a file as it was 2 commits ago
 
git commit --amend -m "Better message"   # fix the last commit's message
git commit --amend --no-edit      # add forgotten staged files to last commit
 
git reset --soft HEAD~1           # undo last commit, keep changes staged
git reset --mixed HEAD~1          # undo last commit, keep changes unstaged (default)
git reset --hard HEAD~1           # undo last commit and DELETE the changes
 
git revert <commit>               # new commit that reverses an old one (safe when shared)
git revert -m 1 <merge-commit>    # revert a merge commit
 
git clean -n                      # preview untracked files to delete
git clean -fd                     # delete untracked files and folders
```
 
| Command | Moves branch? | Staging area | Working files | Safe on pushed commits? |
| --- | --- | --- | --- | --- |
| `restore` | No | Optional | Changed | Yes |
| `reset --soft` | Yes | Kept | Kept | No |
| `reset --mixed` | Yes | Cleared | Kept | No |
| `reset --hard` | Yes | Cleared | Discarded | No |
| `revert` | No (adds a commit) | Unchanged | Unchanged | Yes |
 
### Stash: put work aside temporarily
 
```bash
git stash                         # save uncommitted changes, clean the tree
git stash push -m "wip: navbar"   # with a description
git stash -u                      # include untracked files
git stash list
git stash pop                     # reapply the latest and remove it
git stash apply stash@{1}         # reapply a specific one, keep it
git stash drop stash@{1}
git stash branch new-branch       # turn a stash into a branch
```
 
### Tags and releases
 
```bash
git tag                           # list tags
git tag -a v1.0.0 -m "Release 1.0.0"   # annotated tag (recommended)
git tag v1.0.0-lw                 # lightweight tag
git tag -a v0.9.0 <commit>        # tag an older commit
git push origin v1.0.0            # push one tag
git push --tags                   # push all tags
git tag -d v1.0.0 && git push origin --delete v1.0.0   # delete locally and remotely
```
 
### Rebase
 
Rebase moves your branch so it starts from the latest `main`, giving a straight history without merge commits.
 
```bash
git switch feature/login
git rebase main                   # replay feature commits on top of main
# on conflict: fix files, git add, then
git rebase --continue
git rebase --skip                 # drop the problem commit
git rebase --abort                # go back to before the rebase
```
 
Golden rule: never rebase commits that others have already pulled. Rebase your own feature branch, then push with `--force-with-lease`.
 
### Cherry-pick
 
```bash
git cherry-pick <commit>          # copy one commit onto the current branch
git cherry-pick A..B              # a range (excluding A)
git cherry-pick -x <commit>       # note the original commit in the message
```
 
Typical use: copy a bug fix from `main` to a release branch.
 
### Comparing and searching
 
```bash
git log --author="Ana" --since="2 weeks ago"
git log --grep="login"            # search commit messages
git log -S "functionName"         # commits that added or removed this text
git log main..feature             # commits in feature not in main
git shortlog -sn                  # commit count per author
git grep "TODO"                   # search tracked files
```
 
## 6. Advanced: history surgery and power tools
 
Advanced Git means cleaning history before review, recovering anything, and finding bugs fast.
 
### Interactive rebase: clean up commits before a PR
 
```bash
git rebase -i HEAD~4              # edit the last 4 commits
git rebase -i main                # edit everything since main
```
 
In the editor, change the word before each commit:
 
| Keyword | Effect |
| --- | --- |
| `pick` | Keep the commit as is |
| `reword` | Keep it, change the message |
| `edit` | Stop to change the commit's contents |
| `squash` | Merge into the previous commit, combine messages |
| `fixup` | Merge into the previous commit, drop this message |
| `drop` | Delete the commit |
 
Autosquash workflow: `git commit --fixup <commit>`, then `git rebase -i --autosquash main` puts each fix in place automatically.
 
### Reflog: recover "lost" work
 
The reflog records every move of HEAD for about 90 days, so a bad reset or deleted branch can almost always be recovered.
 
```bash
git reflog                        # list recent HEAD positions
git reset --hard HEAD@{3}         # go back to one of them
git branch rescued <sha>          # recreate a deleted branch from its SHA
```
 
### Bisect: find the commit that introduced a bug
 
```bash
git bisect start
git bisect bad                    # current commit is broken
git bisect good v1.2.0            # this one worked
# Git checks out a middle commit; test it, then mark it:
git bisect good   # or: git bisect bad
git bisect run npm test           # or automate with a test script
git bisect reset                  # finish and return
```
 
### Blame and file history
 
```bash
git blame file.js                 # who last changed each line
git blame -L 10,30 file.js        # only lines 10 to 30
git log --follow -p file.js       # history including renames
```
 
Add a `.git-blame-ignore-revs` file listing big formatting commits so blame skips them.
 
### Worktrees: several branches checked out at once
 
```bash
git worktree add ../hotfix hotfix/payment   # second folder on another branch
git worktree list
git worktree remove ../hotfix
```
 
Useful for reviewing a PR or shipping a hotfix without stashing your current work.
 
### Submodules and subtrees
 
```bash
git submodule add <url> libs/shared         # embed another repo at a fixed commit
git clone --recurse-submodules <url>        # clone with submodules
git submodule update --init --recursive     # fetch submodules after a clone
git submodule update --remote               # move submodules to their latest commit
git subtree add --prefix=libs/shared <url> main --squash   # alternative: copy code in
```
 
### Large repos and large files
 
```bash
git clone --depth 1 <url>                   # shallow clone, latest commit only
git clone --filter=blob:none <url>          # partial clone, fetch file contents on demand
git sparse-checkout set frontend docs       # check out only some folders (monorepos)
 
git lfs install                             # Git LFS for big binaries
git lfs track "*.psd"                       # store matching files in LFS
git add .gitattributes
```
 
### Hooks: automate checks locally
 
Hooks are scripts in `.git/hooks/` that run on events such as `pre-commit`, `commit-msg` and `pre-push`. Teams share them with tools like Husky (JavaScript) or pre-commit (Python), or with `git config core.hooksPath .githooks`. Typical jobs: run the linter, formatter and tests, and check the commit message format.
 
### Signed commits
 
```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git log --show-signature
```
 
Add the same key on GitHub as a signing key to get the Verified badge. Many companies require signed commits through branch protection.
 
### Rewriting a whole repo's history
 
To remove a leaked secret or a huge file from every commit, use [git-filter-repo](https://github.com/newren/git-filter-repo) (the recommended replacement for `git filter-branch`) or BFG Repo-Cleaner. Then force-push and have everyone re-clone. Always rotate the leaked secret first: once pushed, assume it is compromised.
 
### Aliases and useful config
 
```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global rerere.enabled true      # remember how you resolved conflicts
git config --global fetch.prune true         # auto-remove deleted remote branches
git config --global push.autoSetupRemote true  # no need for -u on first push
```
 
### Plumbing worth knowing
 
Git stores four object types: blobs (file contents), trees (folders), commits and annotated tags, each named by its hash. `git cat-file -p <sha>` shows any object, `git rev-parse HEAD` prints a SHA, and `git gc` packs and cleans the object database.
 
## 7. Professional workflows and team conventions
 
Most professional teams use GitHub Flow or trunk-based development: short-lived branches, a pull request with review and passing CI, then merge to `main`.
 
### Branching strategies
 
| Strategy | How it works | Best for |
| --- | --- | --- |
| GitHub Flow | Branch from `main`, open a PR, review, merge, deploy | Web apps and SaaS with continuous deployment |
| Trunk-based | Everyone merges small changes to `main` at least daily; unfinished work hides behind feature flags | High-velocity teams with strong CI |
| Git Flow | Long-lived `main` and `develop`, plus `feature/*`, `release/*` and `hotfix/*` branches | Versioned products with scheduled releases (mobile, desktop, libraries) |
| Release branches | `main` moves on; `release/2.x` gets only cherry-picked fixes | Supporting several versions at once |
 
### A typical day on a team (GitHub Flow)
 
```bash
git switch main && git pull                 # start from the latest main
git switch -c feature/PROJ-42-search-filter
# ...code, then commit small logical steps
git add -p && git commit -m "feat(search): add price filter"
git fetch origin && git rebase origin/main  # stay current, fix conflicts early
git push -u origin feature/PROJ-42-search-filter
gh pr create --fill --draft                 # open a draft PR
# CI runs, reviewers comment, you push fixes
gh pr ready && gh pr merge --squash --delete-branch
```
 
### Conventional Commits
 
A shared message format that lets tools generate changelogs and version numbers automatically: `type(scope): summary`.
 
| Type | Use for |
| --- | --- |
| `feat` | A new feature (bumps the minor version) |
| `fix` | A bug fix (bumps the patch version) |
| `docs` | Documentation only |
| `style` | Formatting, no code meaning change |
| `refactor` | Code change that is neither a fix nor a feature |
| `perf` | Performance improvement |
| `test` | Adding or fixing tests |
| `build` / `ci` | Build system or CI configuration |
| `chore` | Maintenance, dependency bumps |
 
A breaking change adds `!` (`feat(api)!: remove v1 endpoints`) or a `BREAKING CHANGE:` footer, and bumps the major version. Enforce the format with commitlint in a `commit-msg` hook.
 
### Semantic versioning
 
Versions read `MAJOR.MINOR.PATCH`, for example `2.4.1`: major for breaking changes, minor for new backward-compatible features, patch for bug fixes. Pre-releases look like `3.0.0-beta.1`.
 
### Code review practice
 
- Keep PRs small, ideally a few hundred lines, with one purpose each.
- Review for correctness, readability, tests, security and naming, not personal style: let linters handle formatting.
- Comment kindly and specifically; mark minor points as "nit". Use GitHub's suggestion blocks so the author can apply a fix with one click.
- Approve, comment, or request changes. Re-request review after pushing updates.
 
### Branch protection and rulesets
 
On `main`, professional repos usually require:
 
- A pull request before merging, with at least 1 to 2 approving reviews.
- Review from code owners for the files touched.
- Passing status checks (build, tests, lint) and an up-to-date branch.
- Resolved conversations, linear history and signed commits where policy requires.
- No force-pushes or deletions; merge queue for busy repos.
 
Set these in Settings > Rules > Rulesets (or the older Branches > Branch protection rules).
 
### Monorepo and release habits
 
- Tag every release and generate notes from Conventional Commits with tools such as release-please or semantic-release.
- Keep `main` always deployable; use feature flags rather than long-lived branches.
- Document the workflow in `CONTRIBUTING.md` so new team members follow the same rules.
 
## 8. GitHub professional features
 
GitHub's real value for teams comes from automation (Actions), ownership rules, security scanning and the `gh` command line.
 
### GitHub Actions (CI/CD)
 
Workflows are YAML files in `.github/workflows/`. Each runs jobs on events such as a push or a pull request. A minimal CI workflow for a Node project:
 
```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
```
 
| Concept | Meaning |
| --- | --- |
| Workflow | One YAML file; triggered by events (`on:`) |
| Job | A set of steps on one runner; jobs run in parallel unless linked with `needs:` |
| Step | A shell command (`run:`) or a reusable action (`uses:`) |
| Runner | The machine: GitHub-hosted (`ubuntu-latest`, `windows-latest`, `macos-latest`) or self-hosted |
| Matrix | Runs the same job across versions or operating systems |
| Secrets and variables | Encrypted values such as API keys, read as `${{ secrets.NAME }}` |
| Environments | Deployment targets (staging, production) with required approvals |
| Artifacts and cache | Keep build outputs; speed up dependency installs |
| Reusable workflows | Share one pipeline across many repos with `workflow_call` |
 
Other triggers: `schedule` (cron), `workflow_dispatch` (manual button), `release`, and `push` with `tags: ['v*']` for release builds. Pin third-party actions to a version or SHA and give the `GITHUB_TOKEN` least privilege with a `permissions:` block.
 
### Repository files professionals add
 
| File | Purpose |
| --- | --- |
| `README.md` | What the project is, setup, usage |
| `LICENSE` | Legal terms for using the code |
| `CONTRIBUTING.md` | How to contribute: branches, commit style, tests |
| `CODE_OF_CONDUCT.md` | Community behavior standards |
| `SECURITY.md` | How to report vulnerabilities privately |
| `.github/CODEOWNERS` | Who must review which paths, e.g. `/api/ @backend-team` |
| `.github/pull_request_template.md` | Default PR description checklist |
| `.github/ISSUE_TEMPLATE/` | Bug report and feature request forms |
| `.github/dependabot.yml` | Automatic dependency update PRs |
| `.editorconfig`, `.gitattributes` | Consistent formatting and line endings |
 
### Security features
 
- Dependabot alerts and security updates flag vulnerable dependencies and open fix PRs.
- Secret scanning and push protection block commits that contain API keys or tokens.
- Code scanning (CodeQL) finds security bugs in your code on every PR.
- Two-factor authentication, fine-grained personal access tokens, and SSH or deploy keys with the least access needed.
 
### GitHub CLI (`gh`)
 
```bash
gh auth login                          # sign in
gh repo create my-app --private --source=. --push
gh repo clone owner/repo
gh issue list --assignee @me
gh issue create --title "Bug: crash on login" --label bug
gh pr create --fill                    # PR from current branch
gh pr list
gh pr checkout 123                     # test someone's PR locally
gh pr review 123 --approve
gh pr merge 123 --squash --delete-branch
gh run list && gh run watch            # follow Actions runs
gh release create v1.2.0 --generate-notes
```
 
### Planning and collaboration
 
- Projects: Kanban boards and tables linked to issues and PRs, with custom fields such as status, priority and sprint.
- Milestones group issues for a release; labels classify them (`bug`, `enhancement`, `good first issue`).
- Releases attach notes and build files to a tag; `--generate-notes` drafts the changelog from merged PRs.
- Codespaces gives a ready cloud development environment, configured by `.devcontainer/devcontainer.json`.
- Organizations and teams manage access with roles: read, triage, write, maintain and admin.
 
## 9. Troubleshooting, best practices and cheat sheet
 
Almost every Git mistake can be fixed; check `git status` and `git reflog` before anything drastic.
 
### Common problems and fixes
 
| Problem | Fix |
| --- | --- |
| Committed to `main` by mistake (not pushed) | `git branch feature/x` then `git reset --hard origin/main` and `git switch feature/x` |
| Wrong commit message (not pushed) | `git commit --amend -m "New message"` |
| Forgot a file in the last commit | `git add file` then `git commit --amend --no-edit` |
| Need to undo a pushed commit | `git revert <sha>` and push |
| Push rejected: remote has new commits | `git pull --rebase`, fix conflicts, then `git push` |
| Deleted a branch or reset too far | `git reflog`, then `git branch rescue <sha>` |
| Committed a secret | Rotate the secret now, then remove it with git-filter-repo and force-push |
| File still tracked after adding to `.gitignore` | `git rm --cached file` and commit |
| Detached HEAD | `git switch -c new-branch` to keep the work, or `git switch main` to leave |
| `refusing to merge unrelated histories` | `git pull origin main --allow-unrelated-histories` (only when intended) |
| Line-ending noise between Windows and Mac/Linux | `git config --global core.autocrlf true` on Windows (`input` elsewhere), plus `.gitattributes` |
| Want to see what a pull would bring | `git fetch` then `git log HEAD..origin/main` |
 
### Best practices checklist
 
- [ ] Commit small, focused changes with clear messages.
- [ ] Pull or rebase on `main` often to avoid big conflicts.
- [ ] Work on branches; never commit directly to `main`.
- [ ] Never commit secrets, `.env` files or build output; set up `.gitignore` on day one.
- [ ] Review your own diff (`git diff --staged`) before every commit.
- [ ] Use `--force-with-lease`, never plain `--force`, and never on shared branches.
- [ ] Keep PRs small, with a description, tests and a linked issue.
- [ ] Protect `main` with required reviews and passing CI.
- [ ] Tag releases and follow semantic versioning.
- [ ] Delete merged branches to keep the repo tidy.
 
### Quick reference by level
 
| Level | Commands to master |
| --- | --- |
| Beginner | `config`, `init`, `clone`, `status`, `add`, `commit`, `log`, `diff`, `push`, `pull`, `.gitignore` |
| Branching | `branch`, `switch`, `checkout`, `merge`, conflict resolution |
| Intermediate | `fetch`, `remote`, `restore`, `reset`, `revert`, `stash`, `tag`, `rebase`, `cherry-pick`, `commit --amend` |
| Advanced | `rebase -i`, `reflog`, `bisect`, `blame`, `worktree`, `submodule`, `sparse-checkout`, `lfs`, hooks, signed commits, `filter-repo` |
| Professional | GitHub Flow or trunk-based, Conventional Commits, semver, PR review, branch protection, CODEOWNERS, GitHub Actions, Dependabot, `gh` CLI |
 
### Learn more
 
- [Pro Git book](https://git-scm.com/book/en/v2), free and official
- [Git reference documentation](https://git-scm.com/docs)
- [GitHub Docs](https://docs.github.com)
- [Learn Git Branching](https://learngitbranching.js.org), an interactive visual tutorial
- [Conventional Commits](https://www.conventionalcommits.org) and [Semantic Versioning](https://semver.org)
- [Oh Shit, Git!?!](https://ohshitgit.com), plain-language fixes for common mistakes
 
