# Architecture decision records

Decisions specific to the editor. Decisions about the whole ABC Tune Book system are in [abc_docker](https://github.com/matt20013/abc_docker/blob/master/docs/adr/README.md).

| ADR | Decision |
| --- | --- |
| [0001](0001-use-github-as-the-backend.md) | Use GitHub as the only backend |
| [0002](0002-github-oauth-with-repo-scope.md) | Sign in with GitHub OAuth and the `repo` scope |
| [0003](0003-nextjs-with-state-in-the-url.md) | Build with Next.js and keep navigation in the URL |
| [0004](0004-preview-with-abcjs.md) | Preview with abcjs, not the engine |

These were written in December 2026, after the decisions were made. No pull request states the reasons, so the reasoning in all four is **inferred** from the code. Please correct anything that is wrong.
