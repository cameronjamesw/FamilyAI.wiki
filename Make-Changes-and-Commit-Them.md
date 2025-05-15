# Make Changes and Commit Them

Once you're on your branch, you're free to make changes to the codebase.

## 🧪 Steps

1. Open your code editor and make your changes.

2. Use `git status` to see which files have been changed:

```bash
git status
```

3. Stage all changes (or specific files):

```bash
git add .
```

or:

```bash
git add path/to/file.py
```

4. Commit with a clear message:

```bash
git commit -m "Add contact form with validation"
```

✅ Make your commit messages meaningful. Instead of saying `changes` or `fixed stuff`, describe what you actually did.

### 📌 Pro Tip:

Make smaller commits frequently instead of one big commit. This makes code easier to review and debug.