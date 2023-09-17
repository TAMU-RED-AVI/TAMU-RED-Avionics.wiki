# Introduction

This page outlines our branching strategy, which serves as the cornerstone of our version control system. Our strategy is designed to ensure that the mainline is always in a deployable state and that the codebase remains clean and manageable. We adopt a branching model inspired by Git Flow and GitHub Flow, adapted for our specific needs for high-reliability systems.

---

## Table of Contents

1. [Main Branch](#main-branch)
2. [Feature Branches](#feature-branches)
3. [Release Branches](#release-branches)
4. [Hotfix Branches](#hotfix-branches)
5. [Long-lived Branches](#long-lived-branches)
6. [Workflow](#workflow)
7. [Merging](#merging)
8. [Conflict Resolution](#conflict-resolution)
9. [Tools](#tools)

---

## Main Branch

The **main** branch is the central hub for all development, and it should be kept in a deployable state. This is the branch from which all new features, updates, and fixes are sourced, and into which they are eventually merged.

- Branch Name: `main`

---

## Feature Branches

Feature branches are created to develop new features for the upcoming release. These branches typically exist in developers' local repositories rather than in the central repository.

- Branch Naming Convention: `feature/feature-name`

---

## Release Branches

Release branches support preparation for a new production release. They allow for last-minute adjustments or documentations.

- Branch Naming Convention: `release/vX.Y.Z`

---

## Hotfix Branches

Hotfix branches are used to introduce small fixes to the production code. They are branched off from the main branch and are merged back into the main and any relevant release branches.

- Branch Naming Convention: `hotfix/issue-description`

---

## Long-lived Branches

In special cases, long-lived branches may be created for ongoing R&D, experiments, or when developing components that have a long lead time.

- Branch Naming Convention: `research/experiment-name`

---

## Workflow

1. **Fork and Clone**: Fork the repository and clone it locally.
2. **Branch**: Create a new branch based on the type of work you're doing.
3. **Develop**: Make your changes, following the code standards.
4. **Commit**: Commit your changes locally.
5. **Pull**: Before pushing, pull the latest changes from the remote main or relevant branch.
6. **Push**: Push your branch to the remote repository.
7. **Merge Request**: Create a Pull Request/Merge Request.
8. **Review**: Address any code review comments.
9. **Merge**: Once the changes are approved, merge the changes.

---

## Merging

- Perform code reviews before merging any branches.
- Use the "Squash and Merge" strategy for single-commit features.
- Use the "Rebase and Merge" strategy for multi-commit features.

---

## Conflict Resolution

- If a conflict arises during merging, resolve the conflict locally.
- Use `git mergetool` or a similar tool for complex conflicts.

---

## Tools

- Use Git hooks to enforce policies.
- Use CI/CD pipelines for automated testing and deployment.

---

This branching strategy aims to ensure that the development process is organized and that the codebase remains clean and well-managed. All contributors should adhere to this strategy for a consistent and effective development workflow.