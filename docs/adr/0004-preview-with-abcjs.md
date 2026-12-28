# 0004. Preview with abcjs, not the engine

- **Status:** Accepted, recorded retrospectively
- **Decided:** February 2026
- **Reasoning:** Inferred

## Context

People editing ABC need to see and hear changes at once. The engine that makes the final PDFs and MP3s runs in Docker and takes far too long for that.

## Decision

Draw and play the selected tune in the browser with abcjs. Leave final output to the engine, which runs after a save.

## Consequences

- The preview updates on each keystroke and needs no server.
- The preview is not proof of the final result. abcjs and abcm2ps differ in layout, fonts and which ABC extensions they accept.
- The whole file is parsed on every keystroke, which may become slow for large tunebooks.
- The site template also uses abcjs, but an older version (6.2.2, against 6.6.2 here).
