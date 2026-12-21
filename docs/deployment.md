# Deployment

This document describes how to deploy the YeRide website.

## Overview

The YeRide website is deployed to **GitHub Pages** via GitHub Actions. The deployment is automated on pushes to the `main` branch.

## Deployment Architecture

```
GitHub Repository (main branch)
        ↓
GitHub Actions Workflow
        ↓
Build Astro Site
        ↓
GitHub Pages
        ↓
www.yeride.com
```

## Prerequisites

### Repository Settings

1. **GitHub Pages enabled**
   - Go to **Settings** → **Pages**
   - Source: **GitHub Actions**

2. **Required Secrets**
   - Go to **Settings** → **Secrets and variables** → **Actions**
   - Add the following secret:

   The six secret names are exactly the six variable names in `.env.example`,
   and exactly the six written by `deploy-all.yml`'s "Create env file" step.
   `npm run checks` fails on a pull request where any of those three and
   `scripts/env-required.mjs` disagree.

   All six are required, not just `PUBLIC_API_URL` — the build fails on a missing
   or empty one (`scripts/check-env.mjs`). A secret that has been renamed or
   never created interpolates to the empty string, which is the case that check
   exists to catch — and since the workflow line is now asserted on every pull
   request (`scripts/check-deploy-env.mjs`, #90), a failure there means the
   secret rather than the line.

### Custom Domain

The site uses a custom domain configured via:

- `public/CNAME` file containing `www.yeride.com`
- DNS records pointing to GitHub Pages

## GitHub Actions Workflow

**File:** `.github/workflows/deploy-all.yml`

### What it runs, and where that is written

`deploy-all.yml` is the authoritative description of the deploy, and this
document does not restate it. It used to. A "Full Workflow" listing lived here
until #71, and by then it had drifted from the real file in **every one of the
seven steps it showed** — all four action versions, the Node version, four
step names, the `NPM_TOKEN` the private registry needs — as well as in the
workflow's own name and its missing `concurrency:` block, and it omitted the
fee-label check entirely. The `.env` step was the one that bit: a single `echo`
with `>` under a comment saying there are six lines, so a reader who followed
the comment literally ended up with a `.env` holding only the last variable and
then hit the failure the comment was warning them about. Nothing asserted the
sample, which is why it drifted; the real step **is** asserted on every pull
request (`scripts/check-deploy-env.mjs`, #90) and is one click away, so the copy
bought nothing it did not also cost.

Read it there. What is worth writing down here is what the steps are _for_.

- **Create env file** — one `echo` per secret into `.env`, the first redirecting
  with `>` and the five after it appending with `>>`. Astro inlines these at
  build time, so this step is the only thing that puts a value into the deploy's
  environment. The step itself is checked on every pull request by
  `scripts/check-deploy-env.mjs` (#90): the six names must agree with
  `scripts/env-required.mjs`, each must come from its own same-named secret, and
  a second `>` — which would truncate the file back to one variable — fails.
  `.env.example` is held to that same one list by a separate gate,
  `scripts/check-env-example.mjs` (#70). Both run in `npm run checks`.
- **Fee-label coverage** — `scripts/check-fee-labels.mjs` (#56). It needs the
  network, so it cannot live inside `npm run build`. It fails the deploy on a
  charge, area or ride tier id the site cannot name, and skips loudly rather
  than passing quietly when the endpoint is unreachable.
- **Install dependencies** — `npm ci`. Every dependency, `@yeapptech/yeride-brand`
  included, comes from the public npm registry, so the step needs no secret.
- **Build Astro site** — `npm run build`, which is the whole gate chain
  (CLAUDE.md lists it). This is where a renamed or deleted secret becomes a red
  deploy rather than a live site with a dead pre-registration form.
- **Upload artifact**, then **Deploy to GitHub Pages** — publish `dist/`.

Trigger: a manual dispatch only, from `main`, naming the full 40-character SHA
of a commit on `main` (yeapptech/yeride-mobile#3663). A merge deploys nothing.
The `gate` job refuses a short SHA, a dispatch from any other ref, a commit
that `git merge-base --is-ancestor` does not find on `main`, and a commit that
is not on `main`'s first-parent line, before any step reads a secret. That
last check matters because PRs can land with merge commits: every commit inside
a merged branch is an ancestor of `main`, but only the merge result was reviewed
as a whole, so a branch commit that added and a later one that removed
something would pass the ancestor check alone. A squash commit lands on the
first-parent line with its whole tree reviewed, so it passes as it should. A
rebase merge (still enabled on this repo) puts each PR commit on the first-parent line, so the check does not
cover that path. `build` then checks out that exact commit and asserts both
checks again.
The `github-pages` environment admits branch `main` only, so a dispatch from a
branch whose copy of the workflow has no gate cannot deploy either. That
copy's `build` job still runs, though, and writes the six `PUBLIC_*` secrets
into `.env` on the runner: they are repository secrets, readable from any
branch. They are also inlined into the public site, so nothing secret leaks,
but "cannot deploy" does not mean "does nothing".

The rule is that the owner dispatches. GitHub enforces less than that: anyone
with write access can dispatch, and the `github-pages` environment has no
required reviewer. A run pushed to `main` before this change can also still be
re-run within GitHub's 30-day window, under the old workflow file. It can only
redeploy a `main` commit.

## Manual Deployment

### Build Locally

```bash
# Install dependencies
npm ci

# Create environment file — all six PUBLIC_* variables
cp .env.example .env

# Now fill in the five secret values. Not optional here: the placeholders are
# non-empty and well-formed, so check-env.mjs passes them — it checks that a
# value exists, never that it works — and the build goes green against five
# fake keys, serving a site whose map, fare estimate and rate card are dead.

# Build the site
npm run build

# Preview locally
npm run preview
```

### Deploy to GitHub Pages

A merge to `main` does not deploy. Deploy a commit that is on `main` by
dispatching the workflow from `main` with its full SHA:

```bash
gh workflow run deploy-all.yml -R yeapptech/yeride-website --ref main -f sha=<full 40-character SHA on main>
```

From the **Actions** tab: select **Deploy Website** (`deploy-all.yml`), click
**Run workflow**, keep `main` as the branch, paste the SHA, and run it. An
older `main` SHA is accepted, which is how a rollback is deployed. The steps
come from `main`'s workflow file, but the gate scripts (`npm run build`, the
fee-label check) come from that older tree, so a rollback runs the gates that
commit had. A commit older than `scripts/check-fee-labels.mjs` fails the
deploy at that step.

## Troubleshooting

### Build Failures

**TypeScript Errors**

```bash
npm run astro check
```

Fix any reported type errors before pushing.

**Missing Dependencies**

```bash
rm -rf node_modules package-lock.json
npm install
```

**Environment Variable Issues**

- Verify all six `PUBLIC_*` secrets are set in repository settings — the build
  fails naming the ones it could not find (`scripts/check-env.mjs`)
- Check that the URL ends with a trailing slash

### Deployment Failures

**Pages Not Updating**

- Check Actions tab for workflow status
- Verify the workflow completed successfully
- Clear browser cache or try incognito mode

**404 Errors**

- Verify `public/.nojekyll` file exists
- Check that routes match page file names
- Ensure `astro.config.mjs` has correct `site` URL

**Custom Domain Issues**

- Verify `public/CNAME` contains correct domain
- Check DNS configuration with your domain registrar
- Wait for DNS propagation (up to 48 hours)

### Viewing Logs

1. Go to **Actions** tab
2. Click on the failed workflow run
3. Expand the failed step to view logs

## Rollback

To rollback to a previous version:

1. Go to **Actions** tab
2. Find a successful previous deployment
3. Click **Re-run all jobs**

Or revert the commit:

```bash
git revert HEAD
git push origin main
```

## Environment-Specific Configuration

### Production

- URL: `https://www.yeride.com`
- API: Production API endpoint

### Staging (if applicable)

- Create a separate branch (e.g., `staging`)
- Configure separate GitHub Pages deployment
- Use staging API endpoint

## Security Checklist

- [ ] All six `PUBLIC_*` secrets are set (see CLAUDE.md; a missing one fails the build)
- [ ] No sensitive data in committed files
- [ ] HTTPS enforced on custom domain
- [ ] `.env` file in `.gitignore`

## Related Documentation

- [Getting Started](./getting-started.md) - Local development setup
- [API Integration](./api-integration.md) - Backend configuration
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Astro Deployment Guide](https://docs.astro.build/en/guides/deploy/github/)
