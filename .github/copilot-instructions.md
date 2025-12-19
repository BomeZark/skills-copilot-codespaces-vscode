# GitHub Copilot instructions for contributors 🤖

**Purpose:**
This repository is currently a very small starter repo containing only `README.md`. These instructions tell AI coding agents what is present, what can be done immediately, and how to produce small, low-risk contributions.

---

## Quick summary (big picture)
- Default branch: `main`.
- Current contents: `README.md` (three short lines). No build, test, or CI configuration files detectable.
- Owner: `BomeZark` (repo: `skills-copilot-codespaces-vscode`).

> There is no existing code or language-specific tooling to inspect (no `package.json`, `pyproject.toml`, `go.mod`, etc.). If you need to add code, ask for clarification about the intended language and purpose first.

---

## Immediate, safe tasks you may perform ✅
- Fix obvious typos and grammar in `README.md`.
  - Example change: replace

    ```md
    ## so it's remakable.
    ```

    with

    ```md
    ## so it's remarkable.
    ```

- Improve `README.md` by adding a short project description and a TODO/next-steps section. Keep changes focused and minimal.
- Add repository metadata files if instructed: `LICENSE` (ask which license to use), `.gitignore` (ask language/runtime), and a basic `.github/` workflow or `CONTRIBUTING.md` only after confirming project goals.

---

## Things to avoid / ask before doing ⚠️
- Do not introduce major scaffolding (framework-specific generators, CI config, or large dependency sets) without explicit confirmation of the intended language and project goals.
- Avoid pushing directly to `main`; use a feature branch and open a pull request with a clear summary and small, self-contained changes.

---

## PR/Commit guidance
- Create small, focused commits. Use an imperative-style subject line, e.g., `docs: fix typo in README` or `chore: add LICENSE (MIT) — confirm with owner`.
- Open a PR targeting `main`. In the PR description include: what you changed, why, and any manual steps to validate.

---

## When you need help / missing info
- If you cannot identify the intended language, test framework, or development workflow from the repo, ask a clarifying question before adding language-specific files.
- For anything that might change the repo layout, request confirmation in a comment or issue.

---

If this guidance looks correct, I can proceed to implement the low-risk changes (typo fix in `README.md` and a short README expansion) and open a PR — please confirm or indicate alternate priorities.