# Taskfiles

## Foundations

Every change follows these two documents. Read them before you plan or execute any work.

@CONTRIBUTING.md
@QUALITY.md

### Documentation

- Never create documentation on your own initiative. When lasting knowledge has no home, propose where it would live and what it would say, and create it only once the user agrees.
- AGENTS.md, QUALITY.md, and CONTRIBUTING.md set the direction for every change. Watch for prose in them that is stale or wrong, and propose the exact edit to the user, but never change these documents without the user's explicit approval.

## This project

### Mental model

This repository holds reusable Task verticals that other repositories include as a Git submodule. Each vertical, such as `terraform.yml` or `lint.yml`, is one YAML file whose public API is its uppercase variables and its tasks, and `tools.yml` installs the pinned tool binaries the other verticals call. The root `Taskfile.yml` only loads every vertical and runs this project's own gates.

### Situational documents

| Document | Read it when |
| --- | --- |
| [README.md](README.md) | You add, change or remove a vertical, a task or a public variable: it documents each one and the conventions every vertical follows. |
