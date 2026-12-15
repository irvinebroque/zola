+++
title = "Cloudflare Workers"
weight = 60
+++

[Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) hosts static sites directly on Cloudflare's global network. You can deploy your built Zola site from the command line using the [`cf` CLI](https://developers.cloudflare.com/cf/) or connect a Git repository for automatic deployments on every push with [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/).

## Deploy from the command line

1. Install the [`cf` CLI](https://developers.cloudflare.com/cf/) (use a current Node.js LTS release) and sign in:

```sh
npm install --global cf@latest
cf auth login
```

2. Build your Zola site (which writes static files to `./public`) and deploy it directly:

```sh
zola build
cf deploy ./public
```

`cf deploy ./public` requires no configuration files and works out of the box in Zola repositories without a `package.json` (you can also run `npx -y cf@latest deploy ./public` without installing `cf` globally). `cf` names the Worker after your project directory or the `name` field in `package.json`.

### Local preview and custom 404 pages

Preview your site locally with `zola serve`. To customize routing (such as serving Zola's `public/404.html`), run `cf init .` after `zola build`:

```sh
zola build
cf init .
```

`cf init .` detects the `./public` output directory, adds `cf` as a dev dependency in `package.json`, and generates [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) and a `deploy` script.

Remember to run `zola build` before `cf deploy ./public` whenever your site content changes.

To serve Zola's generated `public/404.html` for unmatched routes, add `assets.notFoundHandling` to `cloudflare.config.ts`:

```ts
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-zola-site",
    compatibilityDate: "2026-12-08",
    observability: {
      enabled: true,
    },
    assets: {
      notFoundHandling: "404-page",
    },
  },
});
```

See [Static Site Generation and custom 404 pages](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/) for additional routing options such as `htmlHandling`. Set `base_url` in `zola.toml` to your custom domain or `*.workers.dev` URL and rebuild before deploying.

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

1. Sign in to the [Cloudflare dashboard](https://dash.cloudflare.com/) and go to **Workers & Pages** > **Create application**.
2. Select the GitHub or GitLab repository containing your Zola website.
3. Configure the build settings:
   - **Build command**: `bash ./build.sh`
   - **Deploy command**: `npx cf deploy ./public` if you committed the files from `cf init .`, or `npx -y cf@latest deploy ./public` for a Zola-only repository without `package.json`.
   - **Preview command** *(optional, for branch/PR previews)*: `npx cf previews deploy ./public` (or `npx -y cf@latest previews deploy ./public` without a local CLI).
   - **Build variables and secrets** *(optional)*: add `ZOLA_VERSION` (for example, `0.23.6`) to pin a specific Zola version.
4. Select **Save and Deploy**.

Your site is now built and deployed automatically on every push. You can attach a custom domain or adjust settings from the Worker's **Settings** tab in the dashboard.

For custom CI pipelines such as GitHub Actions, see [Use `cf` in CI](https://developers.cloudflare.com/cf/ci/) and run `zola build` followed by `npx -y cf@latest deploy ./public` with `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
