# AGENTS.md

## Tooling Conventions

-   **Mise**: Use `mise` for all task execution and tool management.
-   **Workspaced**: Use the `workspaced` command (via `scripts/workspaced`) for linting and formatting. Do not invoke individual linters directly.
    -   `lint`: `workspaced codebase lint`
    -   `fmt`: `workspaced codebase format`
    -   **Implementation**: Currently backed by Biome.

## Project Structure

-   `mise.toml` -> Task runner and tool configuration.
-   `.github/workflows/autorelease.yml` -> Single CI/CD workflow.
-   `scripts/workspaced` -> Wrapper script for linting/formatting tools.
