# Terminal, Git, and GitHub

[Русский](README.md) · **English**

A quick reference for navigating the terminal, working with files and SSH keys, and using day-to-day Git commands. The `pbcopy` examples are for macOS.

## Using the Terminal

### Basic Commands

1. `ls` lists the files and directories in the current directory.
2. `cd pathNewDirectory` switches to a different directory.
   - `cd ~` goes to your home directory.
   - `cd /` goes to the root directory.
   - `cd ..` moves up one level.
3. `pwd` prints the current working directory.
4. `mkdir nameNewDirectory` creates a directory in the current directory.
5. `touch nameNewFile` creates a file in the current directory.
   - `touch nameNewFile1 nameNewFile2 nameNewFile3` creates several files at once.
6. `cp nameFile nameNewDirectory` copies a file into a directory.
7. `mv nameFile nameNewDirectory` moves a file into a directory.
8. `cat nameFile` prints the contents of a file.
9. `rm nameFile` removes a file.
10. `rmdir nameDirectory` removes an empty directory.
11. `rm -r nameDirectory` removes a directory and all its contents.

### Terminal Shortcuts

1. `command1 && command2` runs the second command only if the first succeeds.
2. The up and down arrow keys move through command history.
3. Tab completes a command or path.

### Working with SSH Keys

1. `cd ~ && ls -la .ssh/` checks for existing SSH keys.
2. `ssh-keygen -t ed25519 -C "GitHubEmail"` generates an SSH key.
   - For an RSA alternative, use `ssh-keygen -t rsa -b 4096 -C "GitHubEmail"`.
3. `ls -a ~/.ssh` lists the key files.
4. `pbcopy < ~/.ssh/id_ed25519.pub` copies the public key to the clipboard.
   - For RSA, use `pbcopy < ~/.ssh/id_rsa.pub`.
   - `cat ~/.ssh/id_rsa.pub` displays the public key for manual copying.
5. `ssh -T git@github.com` checks SSH authentication with GitHub.

---

## Using Git

### Basic Commands

1. `git version` prints the installed Git version.
2. `git config --global user.name "Name or nickname"` changes your Git author name.
3. `git config --global user.email userEmail` changes your Git author email.
4. `cat ~/.gitconfig` prints your Git configuration.
5. `git init` initializes a repository in the current directory.
6. `rm -rf .git` removes the repository's local history and Git settings from the current directory. Check the directory with `pwd` first.
   - `-r` removes files and directories recursively.
   - `-f` skips confirmation and ignores nonexistent files.
7. `git remote add origin "SSH_REPOSITORY_URL"` connects the local repository to its GitHub remote.
8. `git remote -v` displays the remote addresses.
9. `git status` shows the state of the working tree and index.
10. `git add` stages changes for commit.
    - `git add nameFile` stages changes in one file.
    - `git add .` stages new, modified, and deleted files under the current directory.
    - `git add --all` stages new, modified, and deleted files throughout the repository.
11. `git commit -m "CommitText"` records the staged changes with a commit message.
    - `git commit --amend --no-edit` adds staged changes to the latest commit and keeps its message.
    - `git commit --amend -m "CommitNewText"` changes the latest commit message.
12. `git push` sends commits to the remote.
    - If pushing a branch for the first time, use `git push -u origin master` or `git push -u origin main` according to the branch name.
13. `git log` shows commit history.
    - `git log --oneline` shows one line per commit.
14. `git restore --staged <file>` unstages changes in a file.
    - `git restore --staged .` unstages changes under the current directory.
15. `git revert <commit>` creates a commit that reverses the selected commit.
16. `git restore <file>` discards unstaged changes in a file.
17. `git diff` displays unstaged changes.
    - `git diff --staged` displays staged changes.
