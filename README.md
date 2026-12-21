# YeRide Website

The official marketing website for YeRide - a community-driven ridesharing platform.

[![Deploy to GitHub Pages](https://github.com/yeapptech/yeride-website/actions/workflows/deploy-all.yml/badge.svg)](https://github.com/yeapptech/yeride-website/actions/workflows/deploy-all.yml)

**Live Site:** [www.yeride.com](https://www.yeride.com)

## Tech Stack

- **[Astro](https://astro.build)** - Static site generator
- **[Tailwind CSS](https://tailwindcss.com)** - Utility-first CSS framework
- **[TypeScript](https://www.typescriptlang.org)** - Type safety

## Quick Start

Needs **Node 22.22.3 or later** (or 24.16 or later) — not 20.x, and the reason is in
[Getting Started](docs/getting-started.md#prerequisites).

```bash
# Clone the repository
git clone https://github.com/yeapptech/yeride-website.git
cd yeride-website

# Install dependencies
npm install

# Set up environment variables — .env.example lists all six
cp .env.example .env    # then fill in the five secret values

# Start development server
npm run dev
```

The site will be available at [http://localhost:4321](http://localhost:4321).

## Scripts

| Command           | Description                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| `npm run dev`     | Start development server                                                                       |
| `npm run verify`  | The pull-request gate: typecheck, lint, format check, `checks`, a build and the dist copy gate |
| `npm run checks`  | The gates a pull request must pass — no dependencies, no secrets                               |
| `npm run build`   | The whole gate chain, then `astro build`                                                       |
| `npm run preview` | Preview production build                                                                       |

The full list is in [Getting Started](docs/getting-started.md#available-scripts).
`npm run build` is the deploy gate, and it is a chain: what each link asserts, and
why, is in [CLAUDE.md](CLAUDE.md). Run `npm run verify` before opening a pull
request — it is what the required `verify` check runs.

## Project Structure

The tree, annotated, is one place: **[Directory Structure](docs/architecture.md#directory-structure)**.
It is not repeated here — a second copy is a second thing to keep true, and nothing
asserts either.

## Documentation

- [Getting Started](docs/getting-started.md) - Setup and installation
- [Architecture](docs/architecture.md) - Project structure and design
- [Components](docs/components.md) - Component reference
- [Copy map](docs/copy-map.md) - **Every string on the site, EN and ES.** The source
  of truth for copy: §5 is the gated list both copy gates enforce
- [API Integration](docs/api-integration.md) - The two backends
- [Deployment](docs/deployment.md) - CI/CD and hosting
- [Contributing](docs/contributing.md) - Development workflow

## Environment Variables

The list lives in [`.env.example`](.env.example) — copy it to `.env` and fill in the
values. All six `PUBLIC_*` variables are required: `npm run build` fails on a missing
or empty one. `npm run dev` needs none of them.

What each variable is for, and what specifically breaks without it, is in
[CLAUDE.md](CLAUDE.md) and in `scripts/env-required.mjs`.

## Deployment

The site deploys automatically to GitHub Pages when changes are pushed to `main`. See the [Deployment Guide](docs/deployment.md) for details.

## Related Repositories

- [yeride-admin-api](https://github.com/yeapptech/yeride-admin-api) - Pre-registration (`v1/auth/register`)
- [yeride-functions](https://github.com/yeapptech/yeride-functions) - `getFeeSchedule` (the `/fees` rate card) and the `estimateFares` callable
- [yeride-brand](https://github.com/yeapptech/yeride-brand) - Tokens, assets and the binding copy/design docs

## License

Copyright (c) YeApp Tech. All rights reserved.
