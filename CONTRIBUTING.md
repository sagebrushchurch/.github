# Contributing — New Repository Checklist

Use this checklist whenever you create a new repository in the **sagebrushchurch** organization.

---

## 1. Create the Repository

- [ ] Create the repo under the `sagebrushchurch` organization (not a personal account).
- [ ] Use a clear, lowercase, hyphen-separated name (e.g., `staff-portal-api`).
- [ ] Add a brief description and select the appropriate visibility (usually **Private**).

## 2. Set Up Team Access

- [ ] Go to **GitHub → sagebrushchurch → Teams** and find your team.
- [ ] Add the new repo to your team with **Write** permission.
- [ ] If this is one of several repos for the same project:
  - [ ] Create (or reuse) a **sub-team** under your top-level team.
  - [ ] Add the repo to the sub-team instead.
- [ ] Do **not** grant write access via individual collaborator settings — use teams only.

## 3. Determine Your Branching Strategy

Answer this question: **Is this repo for a critical or production system?**

### Non-Critical / One-Off Project
- [ ] No additional branch setup needed — work directly on `master`.

### Critical / Production System
- [ ] Create a `dev` or `staging` branch from `master`.
- [ ] Configure **branch protection** on `master` (and any `release/*` branches):
  - [ ] Require pull requests before merging.
  - [ ] Require at least **1 additional approval** (2 reviewers total).
  - [ ] Dismiss stale approvals when new commits are pushed.
  - [ ] Enable required status checks (add CI checks as they are set up).
  - [ ] Restrict direct pushes to org owners / release managers.

## 4. Add Standard Files

- [ ] `README.md` — describe the project, how to run it, and who maintains it.
- [ ] `AGENTS.md` or `.github/copilot-instructions.md` — document repo-specific conventions for AI coding agents (see `knowledgebase-TOC/coding-practices.md` for org-wide rules).
- [ ] `.gitignore` — add appropriate ignores for the language/framework.
- [ ] Any relevant CI/CD workflow files under `.github/workflows/`.

---

## References

- [Repository Organization Guide](docs/repo-organization.md)
- [Branching Strategy Guide](docs/branching-strategy.md)
- [GitHub Teams — sagebrushchurch](https://github.com/orgs/sagebrushchurch/teams)
