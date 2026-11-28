Part 5
1. A commit history records every change along with who made it, when it happened, and why, which makes debugging regressions much faster. If a bug appears after an update, I can inspect `git log` to pinpoint which commit altered the affected file instead of guessing. For example, in `scm-lab-evidence`, my commits clearly separate creating `README.md`, adding my student details, and adding `.gitignore`.

2. Git is the local version control tool running on my laptop that tracks snapshots, branches, and commits inside `.git`. GitHub is the cloud hosting platform that stores remote copies of repositories and adds collaboration workflows like pull requests and automated checks. In this lab, Git managed my local commits in `scm-lab-evidence`, while GitHub hosted both my remote `scm-lab-evidence` backup and the browser-based GitHub Skills exercise repository.

3. Working on a separate branch and merging via a pull request isolates unfinished or experimental edits from the stable `main` branch. This reduces the risk of breaking working production code or overwriting a teammate's changes before review and automated checks pass.

4. Commands like `git init`, `git add`, `git commit`, `git switch`, `git merge`, and `git restore` changed only my local computer and `.git` directory. Commands that interacted with GitHub over the network were `git push` (which uploaded local commits), `git clone` (which downloaded the remote repository), and `git pull` (which fetched and merged remote updates).

Part 1
1. Repository: The project folder together with its complete .git commit history and metadata.
2. Working tree (working directory): The active directory of files on your computer that you currently view and edit.
3. Staging area (index): The intermediate index holding specific file changes you have selected for the next commit.
4.Commit: A permanently saved snapshot of staged changes with a unique ID, message, author, and timestamp.
5. Branch:A movable pointer to a line of commits that lets you work on features independently.
6. Merge: Combining commit history and changes from one branch into another.
7. Remote: A hosted copy of your repository stored on another server, such as origin on GitHub.
8. Push/pull/clone: Upload local commits to a remote / download and merge remote commits / copy a remote repository locally for the first time.
