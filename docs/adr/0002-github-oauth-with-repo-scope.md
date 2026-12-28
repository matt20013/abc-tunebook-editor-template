# 0002. Sign in with GitHub OAuth and the `repo` scope

- **Status:** Accepted, recorded retrospectively. Worth revisiting.
- **Decided:** February 2026
- **Reasoning:** Inferred

## Context

The app must commit to users' repositories on their behalf, including private ones.

## Decision

Use NextAuth with a GitHub OAuth app and the `repo` scope. The access token is kept in the encrypted session cookie, copied into the session object, and passed to the `Editor` component, which calls GitHub directly from the browser when saving.

## Consequences

- Sign-in is simple, and there is no server code for saving.
- `repo` gives read and write access to **every** repository the user can reach, not just their tunebook.
- The token is readable by any JavaScript on the page. A cross-site scripting flaw or a compromised dependency could expose all of those repositories.

## Alternatives

- **Save from the server.** Move `saveRepertoireContent` into a server action and stop returning the token in the session. This keeps the token out of the browser and is a small change.
- **Use a GitHub App.** Users would choose which repositories to allow, and tokens would expire. This is more work to set up.
