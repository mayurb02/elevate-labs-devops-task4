# Task 4: Build a Version-Controlled DevOps Project with Git

## Objective
Manage a DevOps project using Git and GitHub best practices including branching, pull requests, `.gitignore`, and release tags.

## Workflow Implemented
1. **Repository Setup:** Initialized `elevate-labs-devops-task4` with `main` branch, `README.md`, and Python `.gitignore`.
2. **Branching Strategy:** Created `dev` and `feature` branches alongside `main`.
3. **Feature Development:** Added `app.py` inside the `feature` branch with a descriptive commit.
4. **Pull Requests & Merging:** Created and merged Pull Requests (`feature` -> `dev`, and `dev` -> `main`).
5. **Release Tagging:** Tagged the production-ready `main` branch with `v1.0.0` (`v1.0.0 - Initial DevOps Release`).

---

## Interview Questions & Answers

**1. What is Git?**  
Git is a distributed version control system (DVCS) used to track changes in source code, collaborate with teams, and revert to previous versions when needed.

**2. What is the difference between `git merge` and `git rebase`?**  
- `git merge` combines two branches by creating a new merge commit, preserving the complete branch history.  
- `git rebase` moves or replays commits from one branch onto the tip of another branch, creating a cleaner, linear commit history.

**3. What is a Pull Request (PR)?**  
A Pull Request is a collaboration feature on platforms like GitHub that lets developers propose changes from a branch, review code, discuss modifications, and merge changes into a target branch.

**4. How do you resolve merge conflicts?**  
Open the conflicted file, inspect the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), manually edit the file to keep the desired code, stage the resolved file (`git add`), and commit the merge.

**5. What are Git tags?**  
Git tags are specific reference points in Git history used to mark important milestones such as software release versions (e.g., `v1.0.0`).

**6. What is Git workflow?**  
A Git workflow is a structured branching and merging strategy (like Gitflow or Feature Branch Workflow) that defines how teams develop, test, review, and release code consistently.

**7. Explain `git stash`.**  
`git stash` temporarily saves uncommitted local changes in a clean stack so you can switch branches or pull updates without committing half-finished work, and restore them later with `git stash pop`.

**8. What is the use of `.gitignore`?**  
`.gitignore` specifies intentionally untracked files and folders (such as logs, `.env` secrets, `__pycache__/`, or `.terraform/`) that Git should ignore and never commit to the repository.
