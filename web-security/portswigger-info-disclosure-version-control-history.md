# Information Disclosure in Version Control History

> PortSwigger Web Security Academy · Level: Practitioner · Topic: Information Disclosure

## Vulnerability

The application exposes its `.git` directory to the internet (`/.git/` is reachable externally). Anyone who downloads it obtains the full commit history of the site. A secret (the administrator password) was committed and then "removed" in a later commit — but it remains in the history forever.

## Exploitation

```bash
# 1. Pull the exposed .git directory (wget -r won't traverse into it — there are no links to it)
git-dumper https://<LAB-ID>.web-security-academy.net/.git/ ./lab
cd lab

# 2. Inspect the history including diffs
git log -p
```

`git log -p` revealed a commit titled **"Remove admin password from config"**. Its diff showed that in `admin.conf` the line `ADMIN_PASSWORD=<hardcoded>` was replaced with `ADMIN_PASSWORD=env('ADMIN_PASSWORD')`. The original password appeared on the removed (`-`) line of the diff.

Logging in at `/login` as `administrator` with the recovered password and deleting the user `carlos` from the admin panel solved the lab.

## Root Cause

1. **Exposed `.git`** — the web server serves static files from the project directory without blocking `.git`.
2. **Secret committed to source** — a hardcoded password entered the codebase in the first place.
3. **The illusion of deletion** — "removing" the secret in a later commit does not erase it; in git nothing disappears from history.

## Server-Side Fix

- Block access to `.git` at the web server level (e.g. `location ~ /\.git { deny all; }`), or build and serve from a separate directory that contains no repo.
- Never commit secrets — use environment variables / a secret manager, and add a `.gitignore` for sensitive config files.
- **If a secret already reached history, rotate it (change the password/key), not just delete it.** History rewriting (`git filter-repo` / BFG) is complementary, but rotation is the critical step.

## Detection Ideas (SOC)

- Monitor web server logs for requests to `/.git/`, `/.svn/`, `/.env` — a sign of content discovery / automated scanning.
- A WAF rule blocking paths starting with `/.git`.
- Scan repos and servers with secret scanners (gitleaks, trufflehog) as part of CI/CD.

## Tools Used

| Tool | Purpose |
|------|---------|
| `git-dumper <url>/.git/ ./repo` | Reconstruct a repo from an exposed `.git` |
| `git log -p` / `git show <commit>` | Explore history and reveal removed changes |

## Lesson

In git, nothing is ever truly deleted. "Removing" a secret in a later commit leaves it in the history — never expose `.git`, and never commit secrets in the first place. And if it happens, rotate the secret, don't just delete it.
