
# 🚀 Release Management

✅ Releases are 100% automated with Semantic Release.


## 📦 How it Works

1. Developer commits using Conventional Commits
2. CI GitHub Action runs
3. Semantic Release:
   - Bumps package.json version
   - Updates CHANGELOG.md
   - Creates GitHub Release
   - (Optionally) Publishes NPM package

---

## 🛠 Example Conventional Commits

- `feat: add payment integration`
- `fix: correct API error handling`
- `chore: update dependencies`

---

## 🔎 Local Dry-Run (Optional)

```bash
npx semantic-release --dry-run
```