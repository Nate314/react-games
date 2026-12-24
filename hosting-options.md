# Hosting options

## Current: Firebase Hosting serving `docs/`

Vite builds into `docs/` (`base: '/'`) and `.github/workflows/firebase-hosting.yml` deploys that folder on every push to `master`. The rewrite in `firebase.json` sends unknown paths to `index.html`, so deep links work.

- Pros: works today, the live site is exactly what is committed.
- Cons: build output lives in git, so every change adds noisy diffs, and someone must remember to rebuild and commit `docs/`.

## Option 2: Build in the deploy workflow

Remove `docs/` from git and give the workflow a `build-command` (`npm ci && npm run build`), as the other sites do.

- Pros: clean history, the build is always fresh and reproducible.
- Cons: needs a workflow change, and the build output directory must stop being committed.

## Option 3: Docker only

Run the nginx container somewhere else and drop Firebase Hosting.

- Pros: same image locally and in production, with security headers and CSP.
- Cons: needs a host that runs containers, costs money or upkeep, and it would break the live site until DNS is moved.
