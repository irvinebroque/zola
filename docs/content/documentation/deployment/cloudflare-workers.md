+++
title = "Cloudflare Workers"
weight = 60
+++

[Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) hosts static sites directly on Cloudflare's global network. You can deploy your built Zola site from the command line using the [`cf` CLI](https://developers.cloudflare.com/cf/) or connect a Git repository for automatic deployments on every push with [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/).

## Deploy from the command line

1. Install the [`cf` CLI](https://developers.cloudflare.com/cf/) (requires Node.js) and sign in:

```sh
npm install --global cf
cf auth login
```

2. Build your Zola site (which writes static files to `./public`) and deploy it directly:

```sh
zola build
cf deploy ./public
```

`cf deploy ./public` requires no configuration files and works out of the box in Zola repositories without a `package.json` (you can also run `npx -y cf deploy ./public` without installing `cf` globally). `cf` names the Worker after your project directory or the `name` field in `package.json`.

### Local preview and custom 404 pages

To preview your built assets locally in the Workers runtime or customize routing (such as serving Zola's `public/404.html`), run `cf init .` after `zola build`:

```sh
zola build
cf init .
```

`cf init .` detects the `./public` output directory, adds `cf` as a dev dependency with `"type": "module"` in `package.json`, and generates [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) along with `dev`, `build`, and `deploy` scripts. You can then run:

```sh
cf dev      # Preview locally in the Workers runtime
cf deploy   # Deploy ./public to Cloudflare Workers
```

Remember to run `zola build` before `cf deploy` whenever your site content changes.

To serve Zola's generated `public/404.html` for unmatched routes, add `assets.notFoundHandling` to `cloudflare.config.ts`:

```ts
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-zola-site",
    compatibilityDate: "2026-11-27",
    observability: {
      enabled: true,
    },
    assets: {
      notFoundHandling: "404-page",
    },
  },
});
```

See [Static Site Generation and custom 404 pages](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/) for additional routing options such as `htmlHandling`. Once deployed, set `base_url` in `zola.toml` to your custom domain or `*.workers.dev` URL.

## Automatic deploys with Workers Builds

The [Workers Builds image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/) runs Ubuntu 24.04 (`x86_64`) with Node.js, `curl`, and `git` preinstalled, but does not preinstall Zola.

### 1. Add a build script

Add a `build.sh` script at the root of your repository that downloads Zola from GitHub Releases, updates Git submodules (needed if your theme is a submodule), and builds your site:

```bash
#!/usr/bin/env bash
set -euo pipefail

ZOLA_VERSION="${ZOLA_VERSION:-0.23.6}"

curl -fsSL "https://github.com/getzola/zola/releases/download/v${ZOLA_VERSION}/zola-v${ZOLA_VERSION}-x86_64-unknown-linux-gnu.tar.gz" | tar -xz

git submodule update --init --recursive

./zola build
```

Reading `ZOLA_VERSION` from the environment lets you pin or upgrade Zola in the dashboard without editing `build.sh`.

### 2. Connect your repository

1. Sign in to the [Cloudflare dashboard](https://dash.cloudflare.com/) and go to **Workers & Pages** > **Create application** > **Import a repository**.
2. Select the GitHub or GitLab repository containing your Zola website.
3. Configure the build settings:
   - **Build command**: `bash ./build.sh`
   - **Deploy command**: `npx cf deploy` if you ran `cf init .` and committed `cloudflare.config.ts` and `package.json`, or `npx -y cf deploy ./public` for a Zola-only repository without `package.json`.
   - **Preview command** *(optional, for branch/PR previews)*: `npx cf previews deploy` (or `npx -y cf previews deploy ./public`).
   - **Build variables and secrets** *(optional)*: add `ZOLA_VERSION` (for example, `0.23.6`) to pin a specific Zola version.
4. Click **Deploy**.

Your site is now built and deployed automatically on every push. You can attach a custom domain or adjust settings from the Worker's **Settings** tab in the dashboard.

For custom CI pipelines such as GitHub Actions, see [Use `cf` in CI](https://developers.cloudflare.com/cf/ci/) and run `zola build` followed by `npx cf deploy ./public` with `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
