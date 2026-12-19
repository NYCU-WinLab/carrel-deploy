# carrel-deploy

> Deploy a GitHub repository to a carrel machine or service on every push.

This action uploads a built artifact to a [carrel](https://carrel.zyx.tw/docs) app and
waits until the machine serves it. The run fails when the machine reports a failed deploy.

The action signs in with a GitHub OIDC token. The repository stores no carrel secret.

## Usage

1. Ask your agent to link the repository. It calls the carrel MCP tool `app_create`.
2. Run the returned install line on the machine over SSH.
3. Commit the returned workflow to `.github/workflows/carrel.yml`.

```yaml
name: carrel
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
  id-token: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build && tar czf app.tar.gz -C .next/standalone .
      - uses: NYCU-WinLab/carrel-deploy@v2
        with:
          tenant: alice
          app: site
          artifact: app.tar.gz
```

## Versions

`v2` names the image target `service`, after carrel renamed functions to services. `v1` still deploys apps, and its `function` input talks to an endpoint carrel no longer has.

## Services

A carrel service (an app that sleeps when idle) deploys an image instead of an artifact. Ask your agent to call
`app_update` with `link` after `app_create` with `image`, then commit the returned workflow. It builds the image, pushes
it to ghcr.io and sends its digest:

```yaml
      - uses: docker/setup-buildx-action@v3
      - id: image
        uses: docker/build-push-action@v6
        with:
          push: true
          platforms: linux/amd64
          tags: ghcr.io/alice/hook:${{ github.sha }}
      - uses: NYCU-WinLab/carrel-deploy@v2
        with:
          tenant: alice
          service: hook
          image: ghcr.io/alice/hook@${{ steps.image.outputs.digest }}
```

The new version keeps the service's settings and environment. The run fails when the build
fails. A ghcr.io package is private by default: make it public, or give the service credentials
with `app_update` and `registry`.

## Pull request previews

Call `app_update` with `link` and `previews: true`, and commit the workflow it returns. Each pull request
from the repository itself then deploys to its own service, `pr-<number>-<service>`, at
`https://pr-<number>-<service>.<tenant>.winlab.tw`:

1. Opening or pushing to the pull request builds the preview and comments its URL on the pull
   request, in one comment that each push updates.
2. Closing or merging it runs the `close` job, which removes the preview with
   `close-preview: true`.

A preview starts from the service's settings, without its environment, schedules or registry
credentials. Pull requests from forks get no OIDC token, so they get no preview. Push to the
linked branch once before the first preview.

## Inputs

| Input | Required | Default | Meaning |
|---|---|---|---|
| `tenant` | yes | | carrel tenant that owns the app or service |
| `app` | for an app | | app name given to `app_create` |
| `artifact` | for an app | | `.tar.gz` with what the start command runs, at most 500 MB |
| `service` | for a service | | name of the app that sleeps when idle, given to `app_create` |
| `image` | for a service | | the pushed image named by its digest |
| `url` | no | `https://carrel.winlab.tw` | carrel origin |
| `timeout` | no | `300` | seconds to wait for `live` or `failed` |
| `close-preview` | no | `false` | remove the closed pull request's preview instead of deploying |
| `github-token` | no | `github.token` | comments the preview URL; needs `pull-requests: write` |

## What carrel checks

1. The token comes from GitHub Actions and names this carrel as its audience.
2. The repository and branch match the linked app or service.
3. The event is `push` or `workflow_dispatch`, or exactly `pull_request` for a preview.
4. The repository id matches the first accepted deploy.

The design is in carrel PLAN sections 7.9 (apps) and 7.11 (services).
