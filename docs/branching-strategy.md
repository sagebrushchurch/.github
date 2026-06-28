# Branching Strategy

This document covers how branches should be structured for repositories in the **sagebrushchurch** GitHub organization. The appropriate strategy depends on whether the repository supports a **critical system** or is a **one-off / non-critical project**.

---

## Decision Tree

```
Is this repo for a critical/production system?
(staff portal, external app, scheduled jobs, infrastructure, etc.)
│
├── YES → Use the Protected Branch Workflow  (see below)
│
└── NO  → Use the Simple Workflow            (see below)
```

---

## Simple Workflow (Non-Critical Projects)

For one-off or experimental projects that do not have a production environment that needs versioned deployments:

- **Develop directly on `master`** (or `main`).
- Feature branches are optional but encouraged for larger changes.
- No mandatory PR reviews, though peer review is always welcome.

```
master  ──●──●──●──●──●──▶
```

---

## Protected Branch Workflow (Critical Systems)

For repositories that drive a production environment — including but not limited to:

- Staff portal
- External-facing app / website
- Any automated system with real-world side effects

### Branch Structure

| Branch | Purpose | Who pushes here |
|---|---|---|
| `master` (or `release/*`) | Production-ready code, triggers production deploys | Merges via approved PRs only |
| `dev` / `staging` | Active development, triggers staging/preview deploys | Team members with Write access |
| Feature branches (`feature/*`, `fix/*`, etc.) | Individual work items | Developer — merge to `dev` |

### Typical Workflow

```
feature/my-feature ──●──●──┐
                            ▼
dev/staging        ──●──────●──●──┐  (staging deploy)
                                  ▼
master / release   ──────────────●──●──▶  (production deploy)
```

1. **Create a feature branch** off `dev` (e.g., `feature/add-login`).
2. **Open a PR into `dev`** when the work is ready — standard review applies.
3. **Merge to `dev`** to deploy to the staging/development environment and verify.
4. **Open a PR from `dev` into `master`** (or the appropriate release branch) when ready for production.
5. **At least one additional approval is required** before merging to `master` / release — this is enforced via branch protection rules.

### Branch Protection Rules

Configure the following rules on the `master` (and any `release/*`) branch:

| Setting | Value |
|---|---|
| Require a pull request before merging | ✅ Enabled |
| Required number of approvals | **2** (or at minimum **1** additional reviewer beyond the PR author) |
| Dismiss stale pull request approvals when new commits are pushed | ✅ Enabled |
| Require status checks to pass before merging | ✅ Enabled (add any CI checks) |
| Restrict who can push to matching branches | Org owners / designated release managers |
| Do not allow bypassing the above settings | ✅ Enabled |

To set these rules:
1. Go to **Repository → Settings → Branches → Add rule**.
2. Enter the branch name pattern (e.g., `master` or `release/*`).
3. Apply the settings from the table above.

---

## Release Branches

For projects that need to support multiple deployed versions simultaneously, use release branches in addition to `master`:

```
master           ──●──────────────────────────────▶
release/1.0      ──●──●──●──▶  (hotfixes / patches on v1.0)
release/2.0      ──────────●──●──▶
```

- Release branches follow the pattern `release/<version>` (e.g., `release/1.0`, `release/2.0`).
- Apply the same branch protection rules to `release/*` as to `master`.
- Hotfixes for an older release branch should be cherry-picked back to `master` if they are still applicable.

---

## Quick Reference

| Scenario | Branch to use | PR required? | Extra approval? |
|---|---|---|---|
| One-off / non-critical project | `master` directly | No | No |
| Critical system — new feature | `feature/*` → `dev` | Yes | No |
| Critical system — promote to production | `dev` → `master` | Yes | **Yes** |
| Critical system — hotfix | `fix/*` → `master` | Yes | **Yes** |
| Multiple production versions | `release/<version>` | Yes | **Yes** |
