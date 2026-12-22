# ABC Tunebook Editor

A web app for editing [ABC notation](https://abcnotation.com/) files stored in GitHub. Sign in with GitHub, choose a repository and a file, and edit it beside live sheet music and audio playback. Saving commits the file to the repository.

The deployed app is at [abc-tunebook-editor.vercel.app](https://abc-tunebook-editor.vercel.app).

## Features

- Browse your repositories and folders. The file list opens in `abcs/` if that folder exists.
- See the notation and play the tune as you type.
- In a file with several tunes, choose one from the list or click inside it in the text.
- Get a warning before leaving with unsaved changes.

## Run it locally

You need Node.js 20.9 or later and a [GitHub OAuth app](https://github.com/settings/developers) with the callback URL `http://localhost:3000/api/auth/callback/github`.

1. Install the dependencies with `npm ci`.
2. Create `.env.local`:

   | Variable | Value |
   | --- | --- |
   | `GITHUB_ID` | Client ID of the OAuth app |
   | `GITHUB_SECRET` | Client secret of the OAuth app |
   | `NEXTAUTH_SECRET` | A random string, for example from `openssl rand -base64 32` |
   | `NEXTAUTH_URL` | `http://localhost:3000` |

3. Start the app with `npm run dev`.

A deployed copy needs the same variables and its own callback URL. Run `npm run lint` to check the code. There are no automated tests yet.

## Where things are

| Path | Purpose |
| --- | --- |
| `app/page.tsx` | Chooses the view (repositories, files or editor) from the URL |
| `app/api/auth/[...nextauth]/route.ts` | GitHub sign-in |
| `components/Editor.tsx` | Text editor, notation, playback and saving |
| `components/RepoList.tsx`, `components/FileList.tsx` | Repository and file lists |
| `lib/github.ts` | All GitHub API calls |
| `.github/workflows/build-media.yml` | Compiles `.abc` files pushed to this repository |

## Limits

- Saves go straight to the repository's default branch.
- The repository list shows the 100 most recently updated.
- `build-media.yml` uses `abc_docker@v1`, which has no matching image as of v1.4.0. Use `@v1.4.0` instead.

## Documentation

- [Architecture decisions](docs/adr/README.md) for the editor
- [System overview](https://github.com/matt20013/abc_docker/blob/master/docs/system-overview.md) of the ABC Tune Book repositories
- [Glossary](https://github.com/matt20013/abc_docker/blob/master/docs/glossary.md)
