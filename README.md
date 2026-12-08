# Eng. Osama M. Taha

**Computer Science & Engineering · Egypt-Japan University of Science and Technology (E-JUST)**

I build full-stack systems the way they should be built: requirements first, contracts explicit, every change tested, and nothing merged that I can't trace back to an acceptance criterion. My focus is the platform layer: identity, access control, CI/CD and containerisation, with enough product care to make the result usable.

```yaml
role:        Software engineer (full-stack, platform & security basics)
strengths:   [architecture, authentication & RBAC, CI/CD, i18n/RTL, testing]
approach:    requirement IDs -> acceptance criteria -> vertical slice -> tests -> merge
ai_usage:    exploration, drafts, test scaffolding; human review on security & merges
languages:   [Python, TypeScript, SQL]
```

---

## Engineering focus

| Area | What I do |
|---|---|
| **Vertical slicing** | Own a feature end to end: database, API, UI and tests |
| **Authentication & access control** | JWT, role-based access control, password policy, token invalidation |
| **Internationalisation** | English / Arabic (RTL) / German, extensible locale setup, locale-aware dates and numerals |
| **DevOps & quality** | GitHub Actions, Docker Compose, a pytest test pyramid, Playwright E2E |
| **Practical UX** | Admin guards, bulk actions, spreadsheet import (XLSX/XLS and common formats) |

---

## Featured project: Staff Scheduling & Shift Management System (SSSMS)

A full-stack workforce scheduling platform built for **CSE323, Software Engineering** (May 2026), developed by a three-person team.

```mermaid
flowchart LR
    UI["React + TypeScript<br/>Vite · react-i18next (EN/AR/DE)"]
    API["FastAPI<br/>Pydantic contracts · OpenAPI"]
    SVC["Service layer<br/>JWT · RBAC · business rules"]
    REPO["Repositories<br/>SQLAlchemy"]
    DB[("PostgreSQL<br/>Alembic migrations")]
    UI -->|REST| API --> SVC --> REPO --> DB
```

**Capabilities**
- Shifts, assignments, availability, attendance and shift swaps
- Roster and payroll reports, backed by an immutable audit log
- Recurring shifts with series grouping, bulk staff assignment and manager bulk upload
- Role-based routing, light/dark themes, RTL support

**Engineering practices**
- **Layered architecture:** repositories and services, with ORM models never exposed at the API boundary (information hiding)
- **Testing:** 70/20/10 pyramid of unit, integration and Playwright E2E tests
- **CI:** GitHub Actions runs linting and the full non-E2E suite, so the pipeline reflects the real state of the repo
- **Traceability:** requirement IDs (FR / HR / AU) mapped from specification through to tests
- **Delivery:** vertical slicing across the team, small reviewable changes

**My ownership:** authentication, users, JWT/RBAC, account and user-admin UI, Docker/CI/health infrastructure, and cross-cutting work on i18n, routing and integration polish.

<!-- Repository: add the link here if the repo is public. -->

---

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)

| Layer | Tools |
|---|---|
| **Languages** | Python, TypeScript, SQL |
| **Backend** | FastAPI, Pydantic, SQLAlchemy, Alembic, bcrypt, JWT, PostgreSQL |
| **Frontend** | React, Vite, React Router, react-i18next, Tailwind CSS, Axios |
| **Testing & automation** | pytest, Playwright, GitHub Actions, coverage, ruff |
| **Tooling** | Docker Compose, Git, OpenAPI, spec-driven development (Gherkin, traceability) |

---

## How I work

1. **Start from requirements:** every task has an ID and measurable acceptance criteria, not "fix auth".
2. **Verify before calling it done:** run the tests and the build first.
3. **Prefer integration polish and honest CI** over large rewrites.
4. **Document decisions:** traceability matrices, validation reports and AI-usage logs where required.
5. **Review AI output like any other code,** with extra scrutiny on security and acceptance criteria.

## Interests

Software engineering process (design, implementation, validation) · API design and layered backends · security fundamentals done right · multilingual and RTL-first web applications · developer experience: CI that matches the repo, clear docs, small reviewable changes.

---

## Contact

- **Email:** osama.taha@ejust.edu.eg
- **LinkedIn:** [_profile URL_](https://www.linkedin.com/in/osama-m-taha/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BAfRs7Ca5T%2B2gbyJZA93I2g%3D%3D)
