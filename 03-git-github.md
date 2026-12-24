# 03 · Git and GitHub

Git is a distributed version-control system. GitHub hosts Git repositories and adds collaboration tools such as pull requests, issues and CI workflows. They are different tools; you can work with Git offline.

## Core mental model
- Working tree: current files.
- Staging area (index): content selected for the next commit.
- Commit: recorded snapshot with metadata and parent commit(s).
- Branch: movable reference to a commit, not a separate copy of every file.
- HEAD: your current checkout, normally a symbolic reference to a branch.
- Remote: named repository URL (often origin). Fetch downloads new remote references; push sends commits; pull fetches and then integrates them.

## Hands-on lab: use a throwaway folder
```powershell
mkdir git-practice
cd git-practice
git init -b main
"Hello Git" | Out-File -Encoding utf8 README.md
git status
git add README.md
git commit -m "Add project introduction"
git switch -c feature/example
"Practice branches" | Out-File -Encoding utf8 example.txt
git add example.txt
git commit -m "Add branch example"
git switch main
git merge feature/example
git log --oneline --graph --all
```
Configure git user.name and user.email if Git requests them; use an appropriate public identity or the GitHub no-reply address for public commits. The merge may fast-forward if main has not diverged.

## Collaborating on GitHub
1. Create a repository, clone it with its HTTPS or SSH URL.
2. Create a feature branch; make small commits with clear messages.
3. Push the feature branch and open a pull request against main.
4. Review the diff and test results; address comments with further commits.
5. Merge when ready; fetch updates locally.

```bash
git clone <repository-url>
git switch -c feature/docs
git add README.md
git commit -m "Improve setup instructions"
git push -u origin feature/docs
```
The clone command runs once in the chosen directory. Work on the cloned folder thereafter.

## Mistakes and recovery
Use git diff and git diff --staged before committing. Use git restore only when you intend to discard uncommitted changes. git revert creates a new commit that reverses an earlier commit, useful for shared history. Avoid force pushes, hard resets and rebase of shared branches until you understand their impact. If a merge conflicts, inspect both versions, edit conflict markers into the desired result, test, stage and commit. A secret committed to history must be revoked/rotated; deleting it from the latest file is not sufficient.

## Advanced progression
Learn merge versus rebase, remote tracking branches, stash, tags/releases, cherry-pick, bisect, conventional review, branch protection, signed commits and continuous integration. Practice on sample repositories first.

## Exercise
Draw the commit graph before and after a merge. Create a feature branch, add a failing test, fix the test, open a pull request, review it, and merge. Explain fetch vs pull without memorizing.

- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git reference](https://git-scm.com/docs)
- [GitHub Skills](https://skills.github.com/)
