# Git Workflow Guide

## 1. Initialize Local Repository
```bash
git init
git status  # Show untracked or uncommitted changes
```

## 2. Set Username and Email
Configure your Git username and email for this repository:
```bash
git config --local user.name "githubUsername"
git config --local user.email "githubEmail"
```
To view your current config:
```bash
git config --list --local
```

## 3. Commit Changes
- **Stage all uncommitted or new changes**:
  ```bash
  git add .  # The dot (.) signifies all changes
  ```
- **Stage specific files**:
  ```bash
  git add filename filename
  ```
- **Commit your staged changes**:
  ```bash
  git commit -m "Initial commit"
  ```

## 4. Rename Branch from `master` to `main`
```bash
git branch -m main
```

## 5. Connect to Remote Repository (GitHub)
- Create a new repository on GitHub and copy the repository link.
- Link the local repository to the remote GitHub repository:
  ```bash
  git remote add origin https://repo-link.git
  ```

- To view the remote origin:
  ```bash
  git remote show origin
  ```

## 6. Push Local Changes to Remote Repository
- **Push local changes to the remote `main` branch**:
  ```bash
  git push origin main
  ```
- **Set upstream for future pushes** (so that `git push` can be used without specifying the remote and branch each time):
  ```bash
  git push -u origin main
  ```

---

## For New Changes, Use the Following Common Commands:
- **Stage new changes**:
  ```bash
  git add .  # Add all new or modified files
  ```
- **Commit the changes**:
  ```bash
  git commit -m "description"
  ```
- **Push your commits to GitHub**:
  ```bash
  git push
  ```