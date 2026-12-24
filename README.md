# F3 Nation — Contributor Guide

> This is the `.github` repository for the **F3-Nation** organization. [`profile/README.md`](profile/README.md) is shown on the [GitHub org homepage](https://github.com/F3-Nation) and maps out what we build. This guide covers how to start contributing.

---

## Getting Started

1. **Find the repo** for what you want to work on in the [Repository Guide](profile/README.md#repository-guide). If you're not sure, it's probably the [f3-nation monorepo](https://github.com/F3-Nation/f3-nation).
2. **Follow that repo's README** to set up your machine. Each README lists the tools to install and how to run the app locally.
3. **Read the repo's `AGENTS.md` and `docs/` folder** if it has them. They hold the repo's rules for code, tests, commits and pull requests, and they apply whether or not you use an AI assistant.
4. **Pick an issue**, or open one if you spot something that could be better. Issues labeled `good first issue` are a good place to start.
5. **Open a pull request.** We review everything and are happy to help.

---

## Where Things Run

Most of our apps run on **Google Cloud Platform**: web apps and the API on **Cloud Run**, the shared database on **Cloud SQL (PostgreSQL)**. Some apps use **Firebase** or **GitHub Pages** for hosting. Each repo's README says where its app runs and how it is deployed.

Only a few people have direct access to the production database. To work with F3 Nation data, use the [F3 Nation API](https://api.f3nation.com/docs) or a local database seeded by the repo's setup.

---

## F3 Terms You'll See in the Code

| F3 term | Meaning | Where it lives in the data |
|---------|---------|----------------------------|
| **PAX** | Anyone who shows up to a workout | a user |
| **AO** | Area of Operations: a workout group, not a physical location | an org |
| **Region** | A group of AOs under shared leadership | an org |
| **Q** | The person leading a workout | a user, through attendance |
| **Beatdown** | A single workout | an event instance |
| **Exicon** | The F3 exercise dictionary | The Codex |
| **Lexicon** | F3 terms and definitions | The Codex |

At its core, the data is **users** attending **event instances**, which belong to **orgs** (AOs and regions) and happen at **locations**. Recurring workouts are **events** that produce event instances. The full schema lives in the [f3-nation monorepo](https://github.com/F3-Nation/f3-nation)'s `packages/db`.

---

## Use of AI

Most of us work with AI assistants, and you're welcome to. The [f3-nation monorepo](https://github.com/F3-Nation/f3-nation) keeps its guidance for them in `AGENTS.md` and `docs/`, including the guardrails for security-sensitive work. You are responsible for every change you submit, whoever or whatever wrote it: read it, test it and be ready to explain it in review.

---

## Contributing

We're all volunteers here. A few norms:

- **Ask questions.** No question is too basic. Open an issue or comment on a PR.
- **Small PRs are better.** They're easier to review and merge.
- **Write a good PR description.** Say what you changed and why.
- **Don't worry about breaking things.** That's what code review and CI are for.
- **Be kind.** We're all here to accelerate and have fun doing it.
