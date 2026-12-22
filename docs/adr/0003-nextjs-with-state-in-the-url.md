# 0003. Build with Next.js and keep navigation in the URL

- **Status:** Accepted, recorded retrospectively
- **Decided:** February 2026
- **Reasoning:** Inferred

## Context

The app needs a server for the OAuth exchange, but is otherwise three screens: repositories, files and the editor.

## Decision

Use the Next.js App Router, hosted on Vercel. One page, `app/page.tsx`, chooses the screen from the `repo`, `path` and `file` query parameters and loads the data on the server. Only the interactive components run in the browser. State is held in React hooks, with no state library.

## Consequences

- Any file can be bookmarked or linked to.
- One project covers sign-in, data loading and the interface.
- Unsaved text exists only in the browser tab. The app warns before leaving, but the back button warning is a best effort, as a comment in the code says.
