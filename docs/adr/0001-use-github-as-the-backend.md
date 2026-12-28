# 0001. Use GitHub as the only backend

- **Status:** Accepted, recorded retrospectively
- **Decided:** February 2026
- **Reasoning:** Inferred

## Context

Tunebooks already live in GitHub repositories, and a push there starts the media build. The editor needs to read and write those files.

## Decision

Store nothing in the app. Read and write files through the GitHub contents API. Each save is one commit to the default branch, with the message `Update <path> via web editor`. The save sends the SHA of the version that was loaded.

## Consequences

- There is no database to run, and users keep their own data and its history.
- A save starts the tunebook's build without further work.
- If the file changed on GitHub after it was opened, GitHub rejects the save. The app shows only "Failed to save", with no way to merge.
- Every save is a commit and usually a full build and deployment. There are no drafts.
- If a file fails to load, the editor opens empty and does not show the error.
