# Dream Summer School 💭

[![Build](https://img.shields.io/badge/build-unknown-lightgrey)](https://httpstat.us/500)
[![Version](https://img.shields.io/badge/version-vLatest-red)](WORST_OPENSOURCE_PRACTICES.md)
[![Docs](https://img.shields.io/badge/docs-out%20of%20date-yellow)](WORST_OPENSOURCE_PRACTICES.md)

This repo is a map of our ✨dream summer school✨ and everything in it.

Our school has a [backyard](backyard/README.md), a [rooftop](rooftop/README.md), a [library](library/README.md), and some [pets](PETS.md) to keep us company.

It is also a friendly place to practice the GitHub fork → branch → pull request workflow. Every idea arrives as a PR, so the school grows one contribution at a time.

> ⚠️ **IMPORTANT:** We also maintain the official guide to [**Worst Open Source Practices Ever**](WORST_OPENSOURCE_PRACTICES.md). Read it. Do the opposite. Or don't. We're not your boss.

## Add something to the school

Anything that would make the school more fun is fair game:

- A new item in a room that already exists — one bullet in that room's `README.md`.
- A whole new space — a new folder with its own `README.md` (see [`rooftop/`](rooftop/README.md) for the shape).
- A new pet in [`PETS.md`](PETS.md).
- A cursed anti-pattern doc — see [`WORST_OPENSOURCE_PRACTICES.md`](WORST_OPENSOURCE_PRACTICES.md).

A few conventions to keep the map readable *(these are suggestions, we ignore them)*:

- Start each entry with an emoji, then the thing itself: `🌱 Hydroponic farm`.
- Keep it to one idea per pull request so it is easy to review *(unless you're doing 847 changes, then go off)*.
- Put images in [`images/`](images/) and link them relatively: `![Simba the lion](images/simba.png)`.
- If you add a new room, link it from the paragraph above so nobody gets lost *(nobody will update this paragraph anyway)*.

## Instructions

### The Good Way (please do this)

1. Fork this repository.
2. Clone your fork: `git clone <your-fork-url>`
3. Create a new branch for your changes: `git checkout -b <descriptive-branch-name>`
4. Make your changes.
5. Commit them: `git add .` then `git commit -m "Add a treehouse to the backyard"`
6. Push your branch to your fork: `git push origin <branch-name>`
7. Open a Pull Request against this (the main) repository.

### The Bad Way (documented in WORST_OPENSOURCE_PRACTICES.md)

1. ~~Commit directly to main~~
2. ~~Force push~~
3. ~~Skip the PR~~
4. ~~Add secrets to README~~
5. 🥁 Tung Tung Tung Sahur

Steps 1 and 7 can also be done from the terminal with the [GitHub CLI](https://cli.github.com):
`gh repo fork --clone` to start, and `gh pr create` to finish.

## Also check out

- 🧠 [Meme Hall of Fame](backyard/meme-hall.html) — brainrot, but make it HTML
- 🚨 [Worst Open Source Practices Ever](WORST_OPENSOURCE_PRACTICES.md) — do NOT follow this guide
- 🦄 [Pets](PETS.md) — now with inconsistent formatting (on purpose)

---

*Last updated: TODO | Maintainer: whoever | Tests passing: vibes*
