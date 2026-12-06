# SPEC: repo-health

Status: **IDLE (manual use only)** on developer machines: Mac `~/Projects/repo-health`, Windows `C:\Projects\repo-health` ([`AGENTS.md`](AGENTS.md)). No scheduled runs or monitors are registered for this repo.

## What it does
Holds a NESP22 repository with standard NESP agent/branch rules ([`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md)) and a `dev-utilities` folder containing safe GitHub sync scripts for PowerShell and shell ([`dev-utilities/safe-github-sync.ps1`](dev-utilities/safe-github-sync.ps1), [`dev-utilities/safe-github-sync.sh`](dev-utilities/safe-github-sync.sh), folder [`dev-utilities/README.md`](dev-utilities/README.md)). The root README is a placeholder: [`README.md`](README.md). The purpose of [`index.html`](index.html) is not documented.

## Who relies on it
Unknown from the repo: no users, consumers, or operational owners are documented.

## Who maintains it
Maintained under the shared NESP22 agent rules ([`AGENTS.md`](AGENTS.md)); no specific maintainer or lane is named beyond the owner as owner.

## What starts it
No THEBOSS tasks in the provided list mention this repo, and no GitHub Actions workflows or deploy config are present in the file list. The sync scripts appear manual; no trigger is documented.

## What it reads
Unknown from the repo: no input files, APIs, or data sources are documented beyond the scripts themselves.

## What it produces
Unknown from the repo: no output files, logs, or artifacts are documented.

## What depends on it
Nothing automated is known to depend on this repo. It is not a provider in any documented NESP flow.

## How to know the main job worked
There is no defined main job. No Uptime Kuma monitor targets this repo; the only monitor in the provided list is unrelated (**Telegram (Hermes bot)**). Success for a manual sync would likely be a clean `git status`, but that is not documented.

## Limits and open gaps
- Placeholder README and no functional documentation.
- No tests, CI, or scheduled runs are present.
- Script behavior and `index.html` purpose are unknown from the repo.
- No evidence this repo has ever run in production.

Diagram: [`docs/system.mmd`](docs/system.mmd).
