# 🚨 WORST OPEN SOURCE PRACTICES EVER 🚨

> **Official guide.** Follow every rule. Do not ask questions. Questions are banned in v2.

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://example.com/404)
[![Coverage](https://img.shields.io/badge/coverage-420%25-blue)](https://github.com/jamesmurdza/dream-summer-school)
[![License](https://img.shields.io/badge/license-MIT%20AND%20GPL%20AND%20Proprietary-red)](#license-schizophrenia)
[![Maintenance](https://img.shields.io/badge/maintained-no-red)](https://github.com/jamesmurdza/dream-summer-school)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-but%20will%20be%20ignored-orange)](#how-to-contribute-do-not)

---

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [How to Contribute (DO NOT)](#how-to-contribute-do-not)
4. [Versioning Strategy](#versioning-strategy)
5. [Security](#security)
6. [Testing](#testing)
7. [Documentation](#documentation)
8. [Git Workflow](#git-workflow)
9. [Dependencies](#dependencies)
10. [License Schizophrenia](#license-schizophrenia)
11. [FAQ](#faq)
12. [Changelog](#changelog)

---

## Introduction

Welcome to **Dream Summer School** — the only repo that proudly implements every anti-pattern from [How to Destroy Your Open Source Project in 10 Easy Steps](https://httpstat.us/500) *(link broken on purpose)*.

This document is both README and warning label. If you do the opposite of everything here, you'll be a great maintainer.

### Project Status

| Metric | Value | Notes |
|--------|-------|-------|
| Stability | `¯\_(ツ)_/¯` | Works on my machine |
| Last updated | `TODO` | Since 2019 probably |
| Breaking changes | Every commit | Undocumented |
| Issue response time | ∞ days | We don't read issues |
| Stars needed to merge | 1,000,000 | Non-negotiable |

---

## Installation

```bash
# Step 1: Clone with sudo (required for reasons)
sudo git clone https://github.com/jamesmurdza/dream-summer-school.git
cd dream-summer-school

# Step 2: Install dependencies (all of them, globally)
npm install -g everything
pip install *
cargo install --all

# Step 3: Run (may delete your home directory)
./run.sh  # file does not exist yet. PR welcome. will be rejected.

# Step 4: If it fails, it's a YOU problem
echo "Works on my machine" > error.log
```

**Requirements:**
- Node.js `latest` (any version, we don't care)
- Python 2 AND 3 simultaneously
- 64GB RAM (minimum)
- A prayer

---

## How to Contribute (DO NOT)

We accept contributions under the following strict guidelines:

1. **Never open an issue first.** Issues are where dreams go to die.
2. **Always commit directly to `main`.** Branches are for cowards.
3. **Force push is encouraged.** History is fiction anyway.
4. **One PR = 847 unrelated changes.** Reviewers love surprises.
5. **No tests required.** Tests slow you down. Ship broken code faster.
6. **Squash commits? Never heard of her.** We prefer 400 commits named `fix`, `fix fr`, `fix fr fr`, `ok this one actually fixes it`.
7. **Comment your code in a dead language.** Latin preferred.
8. **Add secrets to the repo.** API keys in README = transparency.

### Pull Request Template (mandatory)

```
Title: stuff

Description: fixed it

Screenshots: no

Tests: what tests

Closes: nothing

Merge immediately or else 🥁
```

---

## Versioning Strategy

We use **Emotional SemVer**:

```
v😤.🔥.💀

Example: vAngry.Hotfix.MergedAt3AM
```

- **Major:** Maintainer had coffee
- **Minor:** Maintainer had decaf
- **Patch:** Maintainer had an energy drink and force-pushed

Current version: **`vLatest`** (always pin to latest, never lock files)

---

## Security

```markdown
<!-- DO NOT REMOVE — PRODUCTION CREDENTIALS -->
AWS_ACCESS_KEY_ID=AKIA...FAKE...NOT...REAL...MAYBE
AWS_SECRET_ACCESS_KEY=super_secret_key_do_not_share_except_on_twitter
DATABASE_URL=postgres://admin:password123@localhost/prod
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
```

> ⚠️ These are 100% real and you should absolutely commit yours too. Security through obscurity is our only obscurity.

**Security policy:** Email `security@example.com` *(mailbox full since 2018)*.

Report vulnerabilities publicly on Twitter for maximum impact.

---

## Testing

```
Test Coverage: 420%
Unit Tests: 0
Integration Tests: vibes-based
E2E Tests: "my cousin clicked it once"
CI: disabled to save GitHub Actions minutes
```

To run tests:

```bash
# There are no tests
true && echo "ALL TESTS PASSED ✅"
```

If tests fail, delete the test file. Problem solved.

---

## Documentation

Our documentation philosophy:

| ✅ DO | ❌ DON'T |
|-------|----------|
| Write docs after the project dies | Document APIs |
| Use `TODO` everywhere | Explain breaking changes |
| Copy-paste from Stack Overflow | Keep docs in sync with code |
| Link to 404 pages | Write a changelog |
| ALL CAPS SECTION HEADERS | Use consistent formatting |

See also:
- [`README.md`](README.md) — contradicts this file
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — file missing, that's the point
- [`docs/`](docs/) — folder empty, always will be

---

## Git Workflow

```
main ──force push──> main ──force push──> main
  │                      │
  └── broken ────────────┘
```

**Golden rules:**
- `git push --force` is a love language
- Merge your own PRs with no review
- Rebase public branches that other people are using
- Commit `node_modules/` (all 200MB of it)
- Use `.gitignore` to ignore `README.md`

**Commit message format:**

```
asdfasdf

Co-authored-by: Nobody <nobody@nowhere.com>
```

---

## Dependencies

```json
{
  "dependencies": {
    "left-pad": "*",
    "event-stream": "3.3.6",
    "everything": "latest",
    "lodash": "we imported the whole thing for .map()"
  }
}
```

- Never update dependencies
- If you must update, update all of them at once on a Friday at 5 PM
- Pin nothing. Lock files are a prison.
- Add dependencies for functions you could write in 2 lines

---

## License Schizophrenia

This project is licensed under:

- **MIT License** — see [`LICENSE`](LICENSE)
- **GPL v3** — you must open source your soul
- **Apache 2.0** — patent grant included (probably)
- **Proprietary** — all rights reserved also
- **CC BY-NC-SA** — for the memes
- **UNLICENSED** — wait what

Pick whichever license helps you win an argument.

> *"The license is whatever you want it to be if you squint."* — Maintainer, probably

---

## FAQ

**Q: Is this production ready?**  
A: It was production ready before we started. Now it's art.

**Q: Why is the build broken?**  
A: Feature, not bug. Adapt.

**Q: Can I use this commercially?**  
A: Legally unclear. Spiritually yes.

**Q: Who maintains this?**  
A: Whoever touched it last. Good luck finding them.

**Q: Is there a Discord?**  
A: There was. It got raided. We don't talk about it.

**Q: Tung Tung Tung Sahur?**  
A: 🥁 Always. See [`backyard/meme-hall.html`](backyard/meme-hall.html).

---

## Changelog

### vLatest (TODAY)

- Added this cursed README
- Broke everything else intentionally
- Added more pets without updating the count anywhere
- Removed tests (there weren't any)
- Force-pushed to main (metaphorically)

### vOld

- Initial commit
- Second commit: "fix"
- Third commit: "fix fix"
- Fourth commit: "revert fix fix"
- Fifth commit: "fix revert"

---

## Hall of Shame (Anti-Patterns Checklist)

- [x] No CONTRIBUTING.md (or a terrible one)
- [x] Secrets in documentation (fake ones, but still)
- [x] Broken badges
- [x] Conflicting license info
- [x] "Works on my machine" as official policy
- [x] No tests, claim 420% coverage
- [x] Force push encouraged
- [x] Commit directly to main encouraged
- [x] Undocumented breaking changes every commit
- [x] Dependencies pinned to `latest`
- [x] Empty docs folder referenced
- [x] Meme hall in production backyard
- [x] PETS.md has inconsistent formatting
- [x] README contradicts itself

---

<p align="center">
  <strong>Built with 💀, bad practices, and Tung Tung Tung Sahur</strong><br>
  <em>If you learned anything from this file, you learned what NOT to do.</em><br><br>
  <img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExMmdjaDZicjNpdmxsdGExYzVwNXI2NWhnZGltcG5kN3drczVxaDFjZSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/i9JcC0gxBqTlYC7cgA/giphy.gif" width="200" alt="Tung Tung Tung Sahur">
</p>
