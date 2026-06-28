# Repository Organization

This document explains how repositories and teams are organized within the **sagebrushchurch** GitHub organization.

## Access Model

| Level | Default Access | How to Get Write Access |
|---|---|---|
| Org member | Read-only on all repos | Be added to the appropriate team with _Write_ permission |
| Team member | Inherits the team's repo permissions | — |
| Repository admin | Full admin on that repo | Granted explicitly by an org owner |

By default, all organization members can **view** every repository. Write (push) access is controlled exclusively through **GitHub Teams** — do not grant individual write access to repositories.

---

## Teams

Teams are structured to mirror the ministry/project grouping of work.

### Top-Level Teams

Each functional area of the church (e.g., Media, Tech, Worship) has a **top-level team**. Team members automatically receive the permissions assigned to that team's repositories.

### Project Sub-Teams

If a project is large enough to warrant multiple repositories, create a **sub-team** under the relevant top-level team:

```
sagebrushchurch
└── Tech
    ├── Staff Portal (sub-team)
    │   ├── staff-portal-frontend (repo — Write)
    │   └── staff-portal-backend  (repo — Write)
    └── External App (sub-team)
        ├── external-app-frontend (repo — Write)
        └── external-app-api      (repo — Write)
```

Sub-teams inherit membership from their parent team unless membership is managed independently.

---

## Creating a New Repository

1. **Create the repo** in the `sagebrushchurch` organization.
2. **Add it to the appropriate team** with _Write_ permission:
   - Go to **GitHub → Organization → Teams → [Your Team] → Repositories → Add repository**.
   - Select the new repo and set the permission to **Write**.
3. **If the project spans multiple repos**, first create a sub-team under the parent team, then add all related repos to the sub-team.
4. **Configure branch protection** according to the [Branching Strategy](branching-strategy.md) — especially for critical systems.

> **Do not** grant write access by adding individual collaborators to a repository. Always go through teams so permissions stay consistent and auditable.

---

## Repository Naming Conventions

Use lowercase, hyphen-separated names that clearly describe the project:

| Good | Avoid |
|---|---|
| `staff-portal` | `StaffPortal`, `staffportal` |
| `external-app-api` | `ExternalAppAPI`, `ext_app` |
| `media-archive` | `MediaArchive2024` |

Include an environment or type suffix when a repo is one of several for the same project (e.g., `-frontend`, `-backend`, `-api`, `-infra`).
