# Git Push Guide for PuneWanderer

## 📋 Steps to Push to GitHub

### Step 1: Initialize Git Repository (if not already done)
```bash
cd d:\Projects\local-rag
git init
```

### Step 2: Add Remote Repository
```bash
git remote add origin https://github.com/Tanishq4501/punewanderer.git
```

### Step 3: Create .gitignore (Important!)
Make sure you have a `.gitignore` file to exclude sensitive files:

```bash
# Create .gitignore if it doesn't exist
echo "# See https://help.github.com/articles/ignoring-files/ for more about ignoring files.

# dependencies
/node_modules
/.pnp
.pnp.js

# testing
/coverage

# next.js
/.next/
/out/

# production
/build

# misc
.DS_Store
*.pem

# debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# local env files
.env*.local
.env

# vercel
.vercel

# typescript
*.tsbuildinfo
next-env.d.ts

# IDE
.vscode/
.idea/

# OS
Thumbs.db" > .gitignore
```

### Step 4: Stage All Files
```bash
git add .
```

### Step 5: Commit Changes
```bash
git commit -m "Initial commit: PuneWanderer - AI-Powered Travel Planning with GraphRAG"
```

### Step 6: Set Main Branch
```bash
git branch -M main
```

### Step 7: Push to GitHub
```bash
git push -u origin main
```

---

## 🔐 If You Encounter Authentication Issues

### Option 1: Using Personal Access Token (Recommended)
1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` scope
3. Use token as password when prompted

### Option 2: Using SSH
```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "tanishqchoudhary5689@gmail.com"

# Add SSH key to ssh-agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Copy public key
cat ~/.ssh/id_ed25519.pub

# Add to GitHub: Settings → SSH and GPG keys → New SSH key

# Change remote to SSH
git remote set-url origin git@github.com:Tanishq4501/punewanderer.git
```

---

## 📝 Quick Command Summary

```bash
# Navigate to project
cd d:\Projects\local-rag

# Initialize and configure
git init
git remote add origin https://github.com/Tanishq4501/punewanderer.git

# Stage, commit, and push
git add .
git commit -m "Initial commit: PuneWanderer - AI-Powered Travel Planning with GraphRAG"
git branch -M main
git push -u origin main
```

---

## ⚠️ Important Reminders

1. **Check .env.local**: Make sure `.env.local` is in `.gitignore` (it should be!)
2. **Review files**: Run `git status` to see what will be committed
3. **Large files**: If you have large files, consider using Git LFS
4. **Sensitive data**: Double-check no API keys or passwords are committed

---

## 🔄 Future Updates

After initial push, use these commands for updates:

```bash
# Check status
git status

# Stage changes
git add .

# Commit with message
git commit -m "Your commit message here"

# Push to GitHub
git push
```

---

## 🆘 Troubleshooting

### Error: "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/Tanishq4501/punewanderer.git
```

### Error: "failed to push some refs"
```bash
# Pull first, then push
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### Error: "Permission denied"
- Use Personal Access Token instead of password
- Or set up SSH authentication (see above)

---

## ✅ Verification

After pushing, verify:
1. Visit: https://github.com/Tanishq4501/punewanderer
2. Check all files are present
3. Verify README.md displays correctly
4. Ensure no sensitive files (.env.local) are visible
