# Block 3 - Git and Version Control
---
### 🗾 Slide 1: Why Version Control?
- Track changes over time
- Collaborate without overwriting work
- Undo mistakes
- Publish & share your code (e.g., GitHub)
- Transparency and reproducibility

---
### 🗾 Slide 2: What is Git?
- Distributed version control system
- Works locally & with remote services (e.g., GitHub)
- Everything tracked: files, changes, history
- Operates via CLI (or GUI tools)

---
### 🗾 Slide 3: Installing Git
- [https://git-scm.com/](https://git-scm.com)
- Check with: `git --version`
- Set your name and email:
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---
### 🗾 Slide 4: Basic Git Workflow
```bash
git init
git add your_file.py
git commit -m "Initial commit"
```
- Create → Add → Commit → Repeat

---
### 🗾 Slide 5: Connect to GitHub
- Create a GitHub account
- Create a new repository
- Link local folder:
```bash
git remote add origin https://github.com/username/repo.git
git push -u origin main
```

---
### 🗾 Slide 6: Ignoring Files
- Create `.gitignore`
```
.venv/
__pycache__/
*.pyc
.env
```
- Keeps secrets, dependencies, system files out of repo

---
### 🗾 Slide 7: Cloning and Pulling
- Clone an existing project:
```bash
git clone https://github.com/username/repo.git
```
- Update local copy:
```bash
git pull origin main
```

---
### 🗾 Slide 8: Branching Basics
```bash
git checkout -b new-feature
```
- Work safely on changes
- Merge later:
```bash
git checkout main
git merge new-feature
```

---
### 🗾 Slide 9: Collaboration Tips
- Commit often, with good messages
- Sync (`pull`) before pushing
- Don’t commit secrets or `.venv`
- Use pull requests on GitHub to review changes

---
### 🗾 Slide 10: Hands-On Tasks
✅ Initialize a Git repo in your project
✅ Add and commit a file
✅ Push to a GitHub repo
✅ Clone a classmate’s repo
✅ Add `.gitignore`
✅ Bonus: Create and merge a branch