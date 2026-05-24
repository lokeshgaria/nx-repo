## Commit Convention

All commits must follow the **Conventional Commits** specification.

```
type(scope): short description

Examples:
feat(chat): add typing indicator via socket
fix(auth): resolve JWT refresh token expiry
chore(deps): update mongoose to v8.17.1
```

---

## Types

| Type       | When to Use                          | Example                                      |
| ---------- | ------------------------------------ | -------------------------------------------- |
| `feat`     | New feature the user sees            | `feat(feed): add location-based filtering`   |
| `fix`      | Bug fix                              | `fix(auth): resolve bcrypt comparison error` |
| `chore`    | Maintenance, no logic change         | `chore(deps): update redis to v5.10.0`       |
| `refactor` | Code restructured, no feature or fix | `refactor(user): extract profile validation` |
| `test`     | Adding or fixing tests               | `test(connection): add unit tests for repo`  |
| `docs`     | Documentation only                   | `docs(readme): update setup instructions`    |
| `perf`     | Performance improvement              | `perf(feed): cache feed results in Redis`    |
| `style`    | Formatting only, zero logic change   | `style(app): fix indentation in middleware`  |
| `ci`       | CI/CD pipeline changes               | `ci(github): add test workflow on push`      |
| `build`    | Build system or config changes       | `build(eslint): migrate to flat config`      |
| `revert`   | Reverting a previous commit          | `revert: feat(chat): add typing indicator`   |

---

---

## Quick Reference Card

```
feat(auth)        fix(chat)         chore(deps)
feat(user)        fix(feed)         chore(git)
feat(chat)        fix(upload)       chore(app)
feat(feed)        fix(cache)        refactor(user)
feat(connection)  fix(db)           refactor(infra)
feat(order)       fix(middleware)   refactor(connection)
feat(upload)      fix(order)        test(auth)
feat(email)       fix(auth)         test(chat)
feat(cache)       fix(app)          test(connection)
feat(metrics)     fix(utils)        perf(feed)
feat(infra)       fix(routes)       perf(cache)
feat(utils)                         docs(readme)
```

---

## Rules

1. **Type and scope are mandatory** — no exceptions
2. **Description is lowercase** — `add typing indicator` not `Add Typing Indicator`
3. **No period at the end** — `fix(auth): resolve bug` not `fix(auth): resolve bug.`
4. **Present tense** — `add feature` not `added feature`
5. **Max 72 characters** in the subject line
6. **Breaking changes** — add `!` after scope: `feat(auth)!: remove v1 login endpoint`

---

## Bad vs Good Examples

```bash
# ❌ Bad — blocked by commitlint
git commit -m "fixed stuff"
git commit -m "updates"
git commit -m "WIP"
git commit -m "asdfgh"

# ✅ Good — passes commitlint
git commit -m "fix(chat): resolve duplicate message on reconnect"
git commit -m "feat(feed): add age range filter"
git commit -m "chore(deps): update socket.io to v4.8.3"
git commit -m "refactor(user): extract avatar upload to ImageService"
```

---

_Based on [Conventional Commits v1.0.0](https://www.conventionalcommits.org/) specification._
