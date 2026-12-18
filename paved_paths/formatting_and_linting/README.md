---
last_reviewed: 2026-12-18
---

# Formatting & linting

The following formatting and linting tools are best used in combination with IDE plugins, git hooks, e.g. via [pre-commit](https://pre-commit.com/) or [husky](https://typicode.github.io/husky/) and with CI/CD pipelines.

## Formatting

| Language | Default tool                                                                                      | Why?                                                 | Alternatives                                                  |
| -------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------- |
| General  | [Prettier](https://prettier.io)                                                                   | Widely adopted, opinionated, supports many languages | [Biome](https://biomejs.dev/) / [dprint](https://dprint.dev/) |
| Python   | [Ruff](https://docs.astral.sh/ruff/), via [`ruff format`](https://docs.astral.sh/ruff/formatter/) | Fast, Black-compatible, same tool as linter          |                                                               |

Formatting alternatives:

- Biome: Rust-based, but fewer languages supported
- dprint: Rust-based, opt-in approach to add languages

## Linting

| Language   | Default tool                                                                                  | Why?                                                                      | Alternatives |
| ---------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------ |
| Python     | [Ruff](https://docs.astral.sh/ruff/), via [`ruff check`](https://docs.astral.sh/ruff/linter/) | Rust-based, faster replacement for isort and Flake8                       |              |
| Dockerfile | [hadolint](https://github.com/hadolint/hadolint)                                              |                                                                           |              |
| JavaScript | [ESLint](https://eslint.org/)                                                                 | Widely adopted, highly configurable, catches bugs and enforces code style |              |
| Markdown   | [markdownlint](https://github.com/DavidAnson/markdownlint)                                    | Widely used                                                               |              |
| Ruby       | [RuboCop](https://rubocop.org/)                                                               |                                                                           |              |
| Shell      | [ShellCheck](https://www.shellcheck.net/)                                                     |                                                                           |              |
| TypeScript | [ESLint](https://eslint.org/) + [TypeScript ESLint](https://typescript-eslint.io/)            | Widely adopted, highly configurable, catches bugs and enforces code style |              |
