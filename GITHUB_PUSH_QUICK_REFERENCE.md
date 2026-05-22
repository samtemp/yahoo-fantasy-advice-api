# 🚀 Push to GitHub - Quick Reference

## 3-Step Process

### Step 1: Create Repository on GitHub

```
1. Go to: https://github.com/new
2. Repository name: yahoo-fantasy-advice-api
3. Description: A powerful RESTful API for Yahoo Fantasy Football
4. Choose: Public
5. Click: Create repository
```

**⚠️ DO NOT check any boxes for initializing with files**

---

### Step 2: Initialize Local Repository

Navigate to your project folder and run one of these:

#### Option A: Use the Provided Script (Easiest)
```bash
bash init-github.sh
```
This will:
- Initialize git
- Add all files
- Create initial commit
- Configure remote
- Prompt for GitHub username

#### Option B: Manual Commands
```bash
cd yahoo-fantasy-advice-api

# Initialize git
git init

# Add all files
git add .

# Commit with message
git commit -m "Initial commit: Yahoo Fantasy Advice API v1.0.0"

# Configure remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/yahoo-fantasy-advice-api.git

# Set main branch
git branch -M main
```

---

### Step 3: Push to GitHub

```bash
git push -u origin main
```

That's it! 🎉

---

## Verify It Worked

1. Go to: https://github.com/YOUR_USERNAME/yahoo-fantasy-advice-api
2. You should see:
   - All files listed
   - README.md rendered
   - Green "Code" button

---

## If Push Fails

### Authentication Error
```bash
# Use HTTPS instead of SSH (simpler)
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/yahoo-fantasy-advice-api.git
git push -u origin main

# Or setup SSH key: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
```

### Branch Already Exists
```bash
# Just push
git push -u origin main
```

### Files Show as "modified"
```bash
git status
git add .
git commit -m "Update after initial push"
git push
```

---

## After Push: Next Steps

### 1. Configure Repository Settings
- Go to: Settings → Topics
- Add: `api`, `fantasy-football`, `node`, `express`

### 2. Enable Discussions (Optional)
- Go to: Settings → Features
- Check: Discussions

### 3. Setup Branch Protection (Recommended)
- Go to: Settings → Branches
- Add rule for `main` branch
- Require PR reviews

### 4. Configure Actions
- Go to: Actions tab
- CI workflow should be running automatically

---

## Common Git Commands (Reference)

```bash
# Check status
git status

# Add changes
git add .

# Commit
git commit -m "Your message"

# Push to GitHub
git push

# Pull latest
git pull origin main

# Create new branch
git checkout -b feature/new-feature

# Switch branch
git checkout main

# View commits
git log --oneline

# Undo last commit (before push)
git reset --soft HEAD~1
```

---

## GitHub URLs After Push

| Item | URL |
|------|-----|
| Repository | github.com/YOUR_USERNAME/yahoo-fantasy-advice-api |
| Issues | github.com/YOUR_USERNAME/yahoo-fantasy-advice-api/issues |
| Pull Requests | github.com/YOUR_USERNAME/yahoo-fantasy-advice-api/pulls |
| Actions | github.com/YOUR_USERNAME/yahoo-fantasy-advice-api/actions |
| Settings | github.com/YOUR_USERNAME/yahoo-fantasy-advice-api/settings |

---

## Troubleshooting

### "fatal: not a git repository"
```bash
cd yahoo-fantasy-advice-api
git init
```

### "fatal: Permission denied"
- Check username in remote URL
- Setup GitHub authentication
- Use HTTPS instead of SSH

### "Everything up-to-date"
- No new changes to push
- Make sure you committed first with `git add .` and `git commit -m "message"`

### Files not showing on GitHub
```bash
git status  # See what's staged
git add .   # Stage everything
git commit -m "Add missing files"
git push
```

---

## Tips

✅ **Use descriptive commit messages**
```bash
# Good
git commit -m "Add player recommendations endpoint"

# Avoid
git commit -m "Update"
```

✅ **Commit frequently**
```bash
git add . && git commit -m "Add feature X"
```

✅ **Pull before pushing**
```bash
git pull origin main
git push origin main
```

✅ **Create branches for features**
```bash
git checkout -b feature/amazing-thing
# Make changes
git push origin feature/amazing-thing
# Create PR on GitHub
```

---

## Useful Links

- GitHub Docs: https://docs.github.com
- Git Cheatsheet: https://git-scm.com/download/win (also has guides)
- GitHub CLI: https://cli.github.com
- GitHub Desktop: https://desktop.github.com

---

## Success! 🎉

Once your code is on GitHub:

1. ✅ Share the repository link
2. ✅ Add collaborators from Settings → Collaborators
3. ✅ Create issues for features
4. ✅ Invite contributors
5. ✅ Monitor with Actions
6. ✅ Manage with Issues & Discussions

---

**That's it! Your API is now on GitHub!** 🚀
