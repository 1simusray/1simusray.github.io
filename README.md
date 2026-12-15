# 1simusray.github.io

My GitHub Pages site: <https://1simusray.github.io/> — currently a landing
page (`index.html`) linking to **Dungeon Fall** at `/ambernic/`, a game whose
source lives in the separate repo
[`1simusray/cool-ambernic-game`](https://github.com/1simusray/cool-ambernic-game).

## How GitHub Pages + Actions work (the simple version)

Think of it like functions calling each other:

1. **GitHub Pages** is just a web server that serves static files (HTML/CSS/JS)
   from this repo at `https://1simusray.github.io/`. It doesn't run your code —
   it only serves files.
2. **GitHub Actions** is a robot computer on GitHub that runs a script
   (a _workflow_, in `.github/workflows/`) when something happens.
3. Our one workflow, `.github/workflows/deploy.yml`, does this every time it runs:
   - clones **this** repo (for `index.html`, the landing page),
   - clones **`cool-ambernic-game` at its latest `main`** (public repo = no
     token needed to clone it),
   - runs the game's build (`npm run build:web` → `dist/`),
   - copies everything into a folder called `_site/`
     (`_site/index.html` = landing page, `_site/ambernic/` = built game),
   - hands `_site/` to GitHub Pages, which puts it live.

   The built game files are **never committed** to this repo — they only exist
   inside the build. That's on purpose: one source of truth (the game repo).

The workflow runs when:

| Trigger | When |
|---|---|
| `push` to `main` here | you push a change to this repo |
| `workflow_dispatch` (API call from the game repo, or the **Run workflow** button) | the game repo finished a build (see permissions below) |
| `repository_dispatch` (`ambernic-updated`) | legacy alias, kept harmless |

## One-time setup (manual, in the browser — cannot be scripted for you)

Do these in order. Steps 2–3 are the "permissions between the projects".

### 1. Tell Pages to use Actions (not a branch)

Repo `1simusray.github.io` → **Settings → Pages → Build and deployment →
Source: GitHub Actions**.

(The older option, "Deploy from a branch", just serves files committed to a
branch — it cannot build the game, so don't use it here.)

### 2. Create a token that lets the game repo poke this repo

A workflow's built-in `GITHUB_TOKEN` only works inside its own repo, so the
game repo needs a personal access token (PAT) to trigger this repo's workflow.

1. Go to <https://github.com/settings/personal-access-tokens/new> **or**
   Settings (your profile) → Developer settings → Personal access tokens →
   **Fine-grained tokens → Generate new token**.
2. Name: e.g. `ambernic-deploy-dispatch`. Set an expiry (they can't be
   permanent — pick e.g. 1 year and diarise renewing it).
3. **Repository access:** "Only select repositories" → `1simusray.github.io`
   (only this repo — never give a token access to repos it doesn't need).
4. **Permissions → Repository permissions:** `Actions: Read and write`
   (needed to dispatch this repo's deploy workflow) and
   `Contents: Read-only`.
   _(Fallback if GitHub rejects the dispatch: create a classic token at
   <https://github.com/settings/tokens> with the `repo` and `workflow`
   scopes ticked. Broader, but works.)_
5. Generate it and **copy it immediately** — GitHub shows it only once.

### 3. Give that token to the game repo (as a secret)

Repo `cool-ambernic-game` → **Settings → Secrets and variables → Actions →
New repository secret**:

- Name: `PAGES_DISPATCH_TOKEN`
- Value: the token from step 2

Secrets are encrypted, are only readable by workflows in that repo, and are
masked in logs. Never commit a token into any file.

### 4. Push both repos, then check

```bash
# in cool-ambernic-game/  (or ../1simusray.github.io/)
git push
```

After pushing the game repo, watch its **Actions** tab: "Build Dungeon Fall"
should pass, then "Deploy GitHub Pages (with Dungeon Fall)" should appear/start
in **this** repo's Actions tab. When green, play at
<https://1simusray.github.io/ambernic/> (first deploy can take a minute or two).

Every later push to the game's `main` repeats this automatically — no manual
steps. To rebuild the site by hand, use the **Run workflow** button here.

## Permissions at a glance

| Who | Can do what | How |
|---|---|---|
| This repo's workflow | Deploy to Pages | auto `GITHUB_TOKEN` with `pages: write`, `id-token: write`, `contents: read` (declared in the workflow) |
| This repo's workflow | Read the public game repo | no token needed (public) |
| Game repo's workflow | Trigger this repo's workflow | `PAGES_DISPATCH_TOKEN` secret (fine-grained PAT, this repo only) |
| Game repo's workflow | Nothing else | its own `GITHUB_TOKEN` is `contents: read` only |
