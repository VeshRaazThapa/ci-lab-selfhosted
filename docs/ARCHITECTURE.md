---
status: done
---
# Architecture: Tool library

## 1. Introduction

**Purpose.** Replace the paper loan book of a neighbourhood tool library with one record of who
has which tool, and one way to work out a late fee.

**In scope, phase 1:** loans, late fees and reminders, all together.

**Later, with no phase:** PostgreSQL. The volunteers keep the paper book until it is decided.

**Out of scope:** payments, accounts with passwords, a phone app.

## 2. Problem

Current state: see [raw intent](raw-intent.md). There is no SOW.

- **BR-1** A volunteer sees in seconds who has a tool.
- **BR-2** A volunteer can lend a tool and take it back. A member has at most three tools at a time.
- **BR-3** A late fee is always the same for the same dates, in the backend and the frontend.
- **BR-4** A member is reminded the day before a tool is due.

## 3. Solution approach

The backend owns every loan. It checks the lending rules, keeps the loans in memory and answers
over a REST API. The frontend shows the volunteers the loans, and `notifier` prints the reminders.
Both get loans only through that API.

The rules live once, in `contracts`: a text that explains them and a JSON file with the numbers.
The backend and the frontend each have their own fee code. Both read the same numbers, and both
test suites check the same example loans in `fixtures`.

All loans are lost when the backend restarts, so in phase 1 the app runs next to the paper book and
does not replace it.

## 4. System architecture

| Folder | Owns |
|---|---|
| `backend` | Loans, the lending checks, the backend fee code, the API |
| `frontend` | The volunteers' screens, the frontend fee code |
| `notifier` | Printing one reminder for each loan due tomorrow |
| `contracts` | The rules text and the JSON values file |
| `fixtures` | Example loans that both test suites read |
| `infra` | Setup for running and, later, hosting the app |
| `docs` | Plans, specs and decisions |

**Actors.** A volunteer sees who has a tool, lends a tool, takes it back and reads the printed
reminders. A member has no access to the app, and borrows and returns through a volunteer.

### Components

Only the backend holds loans; everything else asks it.

```mermaid
flowchart LR
  volunteer["Volunteer"]
  subgraph desk["Desk computer"]
    screens["frontend: screens and fee code"]
    loans["backend: API, loans in memory, fee code"]
    reminders["notifier"]
    contracts["contracts: values file"]
  end
  volunteer -->|uses| screens
  screens -->|calls REST| loans
  reminders -->|asks for loans due tomorrow| loans
  reminders -->|prints reminders for| volunteer
  screens -->|reads numbers from| contracts
  loans -->|reads numbers from| contracts
```

### Taking a tool back

The backend closes the loan, and both apps reach the same fee from the same dates.

```mermaid
sequenceDiagram
  actor V as Volunteer
  participant F as frontend
  participant B as backend
  V->>F: chooses the loan to return
  F->>F: works out the fee with its fee code
  F-->>V: shows the fee
  V->>F: confirms the return
  F->>B: sends the return
  B->>B: closes the loan and works out the fee
  B-->>F: answers with the closed loan and fee
  F-->>V: shows the result
```

## 5. Stack

| Layer | Choice | Why |
|---|---|---|
| Backend | Python 3.13, FastAPI 0.170 | Chosen in raw intent |
| Frontend | React 19, Vite 8, TypeScript 7 | Chosen in raw intent |
| Reminders | Node 24 script (`notifier`) that prints | Chosen in raw intent |
| Database | None in phase 1: loans in backend memory. PostgreSQL 19 later, no phase | User's choice; PostgreSQL from raw intent |
| Code hosting | GitHub, private repository | User's choice |
| App hosting | None chosen | Raw intent |

Branches: work goes into `develop`; a release goes from `develop` to `main`.

**Decisions**

- [The notifier gets due loans from the backend over HTTP](decisions/2026-12-29-notifier-asks-the-backend.md)
- [The backend keeps loans in memory until PostgreSQL arrives](decisions/2026-12-29-loans-in-memory-until-postgresql.md)
- [Only volunteers use the screens](decisions/2026-12-29-screens-for-volunteers-only.md)
- [The lending rules are a text plus a JSON values file](decisions/2026-12-29-rules-as-text-plus-values-file.md)
- [The app accepts connections only from the computer it runs on](decisions/2026-12-29-desk-computer-only.md)
- [The volunteer types the member and the tool for each loan](decisions/2026-12-29-names-typed-for-each-loan.md)
- [CI runs on GitHub Actions](decisions/2026-12-29-github-actions-for-ci.md)
- [E2E tests run after a merge, only for changed parts, with no nightly run](decisions/2026-12-29-e2e-after-merge-no-nightly-run.md)
- [Current major versions, with Node 24](decisions/2026-12-29-pinned-major-versions.md)

**CI**

- Provider: GitHub Actions.
- Runner: every job runs on our own self-hosted runner in AWS, not on GitHub's runners, to save paid
  minutes. It is one Linux x64 EC2 machine that stays on, registered to this repository with the
  labels `self-hosted`, `linux`, `x64` and `aws`. Docker is installed.
- Lint, type and unit checks: when a PR is ready for review and on each later change, not on drafts.
- Unit tests on a PR: only tests related to the changed files. A change in `contracts` or `fixtures`
  runs the tests of both apps. The full set runs before a deploy.
- A PR into `develop` can't be merged while its checks fail.
- PR into `main`: all checks and every unit test, for all parts, without E2E. Someone checks the last
  E2E result by hand.
- E2E tests: after a merge into `develop`, only for the parts that changed.
- Nightly E2E: none. No scheduled or automatic run covers all E2E tests.
- PRs into an epic branch: no checks. They run once, when the epic branch goes to `develop`.
- Deploys: later. Until then someone installs each new version on the desk computer by hand.
- Workflows: `ci.yml` runs on PRs into `develop`, finds the changed areas and calls their
  `ci-<area>.yml`. Its last job, `ci-ok`, is the one check for `develop` to require. `cd-main.yml`
  runs on PRs into `main`.
- After a merge into `develop`, `cd-develop.yml` runs all checks and every unit test, unless only
  docs changed.
- Related backend tests are chosen by `pytest-testmon`, related frontend tests by Vitest.
- Not there yet: E2E has no workflow until the first E2E test exists, and `notifier` is only linted
  until it has tests.

## 6. Data model

A loan is the only entity: there are no lists of members or tools, only the names typed for each loan.

| Loan field | Meaning |
|---|---|
| member name | As the volunteer typed it |
| tool name | As the volunteer typed it |
| due date | The fee and the reminder depend on it |
| return date | Empty while the loan is open |

A spelling mistake makes one member look like two, so the limit of three tools can fail. The loans
spec settles how names are compared (capitals, spaces) and the other fields.

## 7. Integrations and boundaries

There are no external services. `notifier` depends on the backend: when the backend does not answer,
it prints an error and exits with a failure code, so a stopped backend never looks like "nothing is due". After a
restart the loans are gone, so `notifier` prints no reminders for them; the paper book still has them.

| Invariant | How the design keeps it | How a test checks it |
|---|---|---|
| **INV-1** One member name, as typed, has at most three open loans | The backend checks and writes in one step; the limit comes from `contracts` | A fourth loan is refused, also when two requests arrive together |
| **INV-2** One tool name, as typed, is in at most one open loan | Same step in the backend | Lending a tool that is out is refused |
| **INV-3** The same dates give the same fee in both apps | Shared numbers in `contracts`, shared examples in `fixtures` | Both suites run every example in `fixtures` |
| **INV-4** Only the backend holds loans, in one process | Frontend and `notifier` use the API only | `frontend` and `notifier` have no storage of loans; the start command uses one process |
| **INV-5** The app is reachable only from its own computer | Servers listen on the local address; the backend accepts browser calls only from the app's own page | A connection through the computer's network address fails; a call from another origin is refused |
| **INV-6** No real member data in the public repository | `fixtures` uses invented names | Review of each change to `fixtures` |

## 8. Features

| Order | Feature | Name | Phase | Depends on | BRs | Spec | Diagrams |
|---|---|---|---|---|---|---|---|
| 1 | loans | Loans | 1 | - | BR-1, BR-2 | [pending](specs/loans.md) | [Components](#components), [Taking a tool back](#taking-a-tool-back) |
| 2 | late-fees | Late fees | 1 | loans | BR-3 | [pending](specs/late-fees.md) | [Taking a tool back](#taking-a-tool-back) |
| 3 | reminders | Reminders | 1 | loans | BR-4 | [pending](specs/reminders.md) | [Components](#components) |

## 9. Open questions

None.

## Changelog

No amendments yet.
