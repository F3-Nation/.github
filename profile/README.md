# Welcome to F3 Nation Tech 🏋️

We're a volunteer team building the digital platform behind **[F3 Nation](https://f3nation.com)**, a national network of free, peer-led outdoor workout groups for men. Our tools help regions organize workouts, track attendance and grow their communities.

**Everyone is welcome.** Whether you're a seasoned engineer or writing your first pull request, there's a place for you here. Start with the [contributor guide](https://github.com/F3-Nation/.github/blob/main/README.md).

---

## The Mission of F3 Tech

> Modernizing the "How" to support the "Why".

1. Providing off-the-shelf solutions that make it easy to launch new regions.
1. Helping sad clowns find F3 through digital channels.
1. Inspiring invigoration through real-time feedback and reporting on region health.

We do this through:

1. **Unified data:** every tool talks to the others, so data and user accounts are shared across the Nation.
1. **Unified support:** strong collaboration and official infrastructure keep the tools stable for the long run.

---

## Using the apps

- **[apps.f3nation.com](https://apps.f3nation.com)** lists every F3 Nation app, what it does and where to find it.
- **[help.f3nation.com](https://help.f3nation.com)** has handbooks for PAX and region admins.

---

## The Big Picture

Most tools read and write one shared PostgreSQL database through the F3 Nation API, and sign people in through one F3 account.

```mermaid
flowchart LR
    slack["Slack"] --> bot["Slack Bot"]

    subgraph web["Web apps"]
        map["Map and Admin"]
        regions["Region Pages"]
        me["Profile (Me)"]
        nearme["F3 Near Me"]
        widgets["Region website widgets"]
        vault["PAX Vault"]
        codex["The Codex"]
    end

    subgraph platform["Platform"]
        api["F3 Nation API"]
        auth["F3 sign-in"]
        analytics["Analytics export"]
    end

    db[("PostgreSQL")]

    bot --> db
    map --> api
    regions --> api
    me --> api
    nearme --> api
    widgets --> api
    api --> db
    auth --> db
    db --> analytics --> vault

    me -.-> auth
    vault -.-> auth
    codex -.-> auth
```

---

## Repository Guide

Each repo's README explains what it does in detail and how to run it.

### Core platform

| Repo | What it holds |
|------|---------------|
| **[f3-nation](https://github.com/F3-Nation/f3-nation)** | The monorepo: the F3 Nation API and database schema, F3 sign-in, the Slack bot, the map and admin tools, region pages, the profile app, the apps directory and the analytics export. Start here if you're not sure where something lives. |

### Apps with their own repo

| Repo | What it does |
|------|--------------|
| **[pax-vault](https://github.com/F3-Nation/pax-vault)** | Analytics for regions, AOs and leaders: participation, leadership and engagement over time |
| **[the-codex](https://github.com/F3-Nation/the-codex)** | The Exicon (exercises) and Lexicon (F3 terms) |
| **[f3nearme](https://github.com/F3-Nation/f3nearme)** | "Find a workout near you" at [f3near.me](https://f3near.me) |
| **[qsource](https://github.com/F3-Nation/qsource)** | QSource, the F3 Manual of Virtuous Leadership |
| **[help-center](https://github.com/F3-Nation/help-center)** | The handbooks at [help.f3nation.com](https://help.f3nation.com) |
| **[f3-challenges](https://github.com/F3-Nation/f3-challenges)** | Points tracking for F3 challenges |

### Tools for regions and data admins

| Repo | What it does |
|------|--------------|
| **[Website-Widgets](https://github.com/F3-Nation/Website-Widgets)** | Copy-and-paste widgets that show F3 Nation data on a region's own website |
| **[syncbot](https://github.com/F3-Nation/syncbot)** | A Slack app that syncs channels and threads between Slack workspaces |
| **[f3-redirect](https://github.com/F3-Nation/f3-redirect)** | Points a region's own domain at its F3 Nation pages |
| **[database-helpers](https://github.com/F3-Nation/database-helpers)** | Scripts and queries for the people who manage the F3 Nation database |
| **[f3-data-migration-toolkit](https://github.com/F3-Nation/f3-data-migration-toolkit)** | Scripts that move a region's historical data into the F3 Nation database |

### Research

| Repo | What it holds |
|------|---------------|
| **[commz-market-assessment](https://github.com/F3-Nation/commz-market-assessment)** | The assessment of replacements for the Slack workspaces used for member messaging |

Repos whose names start with `archive-` are kept for history only.
