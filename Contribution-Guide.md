

# 📚 3️⃣ Contribution-Guide.md (Developer Contribution Standards)
```bash

## 🤝 Contribution Guide

We welcome clean, tested contributions! 🚀
```


## 💬 Commit Message Rules (Conventional Commits)

- `feat: add authentication system`
- `fix: correct user login logic`
- `docs: update README.md`
- `chore: upgrade dependencies`
- `refactor: split auth service`
- `test: add unit tests for services`

✅ Enforced via commitlint and Husky pre-commit hook.

---

## 🔥 Pull Request Rules

- One focused change per PR
- All PR titles must follow Conventional Commit format
- Always run `pnpm lint` and `pnpm test` before pushing

✅ CI checks will run automatically.

---

## 🎉 Add Yourself as Contributor

Use the All-Contributors bot:

```bash
/add @your-github-username for code, doc, infra
```