# Git Setup for Multiple GitHub Accounts

This guide will show you how to configure Git on a single machine to work with multiple GitHub accounts (e.g., personal and work accounts) without conflicts.

---

## 1. Clear Existing Git Credentials (Optional)
```bash
# Remove global username/email
git config --global --unset user.name
git config --global --unset user.email

# Check current configuration
git config --global --list
```

### Remove stored credentials (Windows)
- Open **Credential Manager** → Windows Credentials → Remove any GitHub entries

### Remove stored credentials (Linux/macOS)
```bash
rm ~/.git-credentials
```

---

## 2. Generate Separate SSH Keys for Each Account

### Shivam (Personal) Account
```bash
ssh-keygen -t ed25519 -C "your_shivam_email@example.com"
# Save as ~/.ssh/id_ed25519_shivam
```

### Devopsrite (Work) Account
```bash
ssh-keygen -t ed25519 -C "your_devopsrite_email@example.com"
# Save as ~/.ssh/id_ed25519_devopsrite
```

### Add keys to SSH agent
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_shivam
ssh-add ~/.ssh/id_ed25519_devopsrite
```

### Add Public Keys to GitHub
- Copy public keys:
```bash
cat ~/.ssh/id_ed25519_shivam.pub
cat ~/.ssh/id_ed25519_devopsrite.pub
```
- Go to GitHub → Settings → SSH and GPG Keys → Add new SSH key

---

## 3. Configure SSH for Multiple Accounts

Edit or create `~/.ssh/config`:
```bash
nano ~/.ssh/config
```

Add:
```
# Shivam account
Host github-shivam
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_shivam

# Devopsrite account
Host github-devopsrite
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_devopsrite
```

---

## 4. Test SSH Connections
```bash
ssh -T git@github-shivam
ssh -T git@github-devopsrite
```
You should see:
```
Hi ShivamSharma8168! You've successfully authenticated...
Hi TheDevOpsRite! You've successfully authenticated...
```

---

## 5. Configure Git Per Repository

### Shivam Repo
```bash
cd path/to/shivam-repo
git config user.name "Shivam"
git config user.email "your_shivam_email@example.com"
git remote set-url origin git@github-shivam:ShivamSharma8168/repo-name.git
```

### Devopsrite Repo
```bash
cd path/to/devopsrite-repo
git config user.name "Devopsrite"
git config user.email "your_devopsrite_email@example.com"
git remote set-url origin git@github-devopsrite:TheDevOpsRite/repo-name.git
```

---

## 6. Push/Pull Code Without Conflicts
```bash
# Add and commit changes
git add .
git commit -m "Your commit message"

# Push to remote
git push origin main  # or 'master' depending on branch

# Pull from remote
git pull origin main
```

> Notes:
> - Use the correct branch name (`main` or `master`).
> - The SSH alias (`github-shivam` or `github-devopsrite`) ensures the correct key is used.
> - Always use the full GitHub username in the remote URL.

---

This setup allows you to work with **multiple GitHub accounts on the same machine** without conflicts.