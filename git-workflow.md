# Git Branching and Workflow Guide

## What is a Git Branch?

A branch is a separate line of development that allows developers to work on features without affecting the main branch.

## Common Branch Commands

- `git branch` - List all local branches.
- `git branch feature-name` - Create a new branch.
- `git switch feature-name` - Switch to another branch.
- `git switch -c feature-name` - Create and switch to a branch.
- `git branch -d feature-name` - Delete a merged local branch.

## Merge Workflow

1. Create a feature branch.
2. Make code changes.
3. Stage the changes using git add.
4. Commit the changes.
5. Switch to the main branch.
6. Merge the feature branch.
7. Push the changes to GitHub.

## Pull Request Workflow

1. Push your feature branch to GitHub.
2. Create a Pull Request.
3. Review the proposed changes.
4. Discuss and fix issues if necessary.
5. Merge the Pull Request.

## Important Concepts

- Merge: Combines changes from different branches.
- Rebase: Reapplies commits onto another base.
- Merge Conflict: Occurs when Git cannot automatically combine changes.
- Pull Request: Allows developers to propose and review changes before merging.