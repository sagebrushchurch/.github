# Sagebrush Church — Organization Guidelines

This repository contains organization-wide documentation, defaults, and guidelines for all repositories under the **sagebrushchurch** GitHub organization.

## Contents

| Document | Description |
|---|---|
| [Repository Organization](docs/repo-organization.md) | How to structure repos, teams, and access control |
| [Branching Strategy](docs/branching-strategy.md) | Branch naming, protection rules, and deployment workflows |
| [Contributing](CONTRIBUTING.md) | Quick-start checklist for creating a new repository |
| [Knowledgebase TOC](https://github.com/sagebrushchurch/knowledgebase-TOC) *(private)* | Central index of internal knowledge bases and org-wide coding/agent practices |

## Quick Summary

- **Default access**: All org members have **read-only** access to all repos.
- **Write access**: Granted through [GitHub Teams](https://github.com/orgs/sagebrushchurch/teams) — add the repo to the relevant team with _Write_ permission.
- **Critical systems** (staff portal, external app, etc.) require a `dev`/`staging` branch for development and enforce **PR reviews** before merging into `master` or a release branch.
- **Non-critical / one-off projects** can be developed directly on `master` without the extra branch overhead.

See the linked docs above for the full details.
