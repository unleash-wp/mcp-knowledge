---
slug: env-file-committed-to-git
title: "A .env file with secrets was committed to git"
type: security
status: released
wordpress: {}
source: "https://owasp.org/www-community/vulnerabilities/Use_of_hard-coded_password"
summary: "Once a .env file is pushed, every key in it counts as public. git rm --cached stops tracking the file but leaves it in every earlier commit, in clones and in forks."
fix: "Rotate every credential in the file first, then ignore the file and keep a .env.example without real values."
aliases: [".env committed", ".env in repo", "git rm --cached", "secrets in history", "credentials in repository", "gitignore env", "dotenv"]
updated: 2026-12-20
---

## Why

A secret that was ever pushed is readable by everyone with access to the repository or one of its clones, and removing the file in a later commit changes nothing for the old ones. `git rm --cached .env` only stops tracking from now on. Rewriting history with `git filter-repo` plus a force push limits the damage, but GitHub states that clones and forks can keep copies. The only step that ends the exposure is rotating the credentials at the provider.

## Wrong

```bash
git rm --cached .env
git commit -m "Remove .env"
git push
```

## Right

```bash
git log --all --oneline -- .env
# If this prints commits: rotate every key in the file at its provider now.
git rm --cached .env
printf '.env\n' >> .gitignore
printf 'DB_PASSWORD=\nAPI_KEY=\n' > .env.example
git add .gitignore .env.example
git commit -m "Stop tracking .env"
```

## Test

Run `git ls-files | grep -E '(^|/)\.env$'`. No output means the file is no longer tracked. That does not show that the secret is gone: `git log --all --oneline -- .env` still lists the old commits until history is rewritten, and a rewrite does not help with copies someone already made.

## Applies to

`.env`, `.env.production` and similar files with real values, in plugins, themes and project repositories. A `.env.example` with placeholders is meant to be committed. Keys written directly into code are a separate case.
