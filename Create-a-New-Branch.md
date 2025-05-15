# Create a New Branch

Branches let you work on features or fixes separately from the main project so that the main branch always stays stable.

## 🪴 Why Branch?

Working in branches avoids merge conflicts and keeps the main branch clean and production-ready.

## ✅ Steps

1. Make sure you're up to date with the main branch:

```bash
git checkout main
git pull origin main
```

2. Create a new branch from main:

```bash
git checkout -b your-feature-name
```

Use a descriptive name for your branch like:

- `feature/user-authentication`
- `bugfix/login-error`
- `update/readme-section`

3. Confirm you're on your new branch:

```bash
git branch
```

Your new branch is now ready for development!