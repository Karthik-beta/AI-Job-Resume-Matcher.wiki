# CI/CD and Releases

Job Matcher uses two GitHub Actions workflows. `CI` ([ci.yml](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/.github/workflows/ci.yml)) runs the full check suite and a Docker stack test on every pull request and every push to `master`, and on release tags it also builds multi-architecture images and publishes them to the GitHub Container Registry. `Pages` ([pages.yml](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/.github/workflows/pages.yml)) deploys the static marketing site. This page walks through each job, the branch protection on `master`, the release procedure and the versioning scheme.

## Job graph

```mermaid
flowchart LR
  subgraph ci["CI workflow (ci.yml)"]
    check["check<br/>lint, typecheck, tests, e2e"]
    docker["docker<br/>build images, boot compose, run install.sh"]
    publish_amd["publish (amd64)<br/>ubuntu-24.04"]
    publish_arm["publish (arm64)<br/>ubuntu-24.04-arm"]
    manifest["publish-manifest<br/>multi-arch version and latest tags"]
    check --> publish_amd
    docker --> publish_amd
    check --> publish_arm
    docker --> publish_arm
    publish_amd --> manifest
    publish_arm --> manifest
  end
  subgraph pages["Pages workflow (pages.yml)"]
    deploy["deploy<br/>upload site/ to GitHub Pages"]
  end
```

`publish` and `publish-manifest` run only for tags matching `v[0-9]+.[0-9]+.[0-9]+`. On pull requests and pushes to `master`, only `check` and `docker` run.

## CI workflow

### Triggers and settings

| Setting | Value |
| --- | --- |
| `on.push.branches` | `master` |
| `on.push.tags` | `v[0-9]+.[0-9]+.[0-9]+` |
| `on.pull_request` | All pull requests |
| Default `permissions` | `contents: read` |
| `concurrency` | Group `ci-${{ github.ref }}`; a new push to a pull request cancels its older run (`cancel-in-progress` only for `pull_request` events). Runs on `master` and tags always finish. |
| Allowed actions | Only GitHub-owned actions (`actions/*`). Bun is installed with its own installer script for this reason. |

### Job: `check`

Runs on `ubuntu-24.04` and is the required status check for `master`.

**Service containers**

| Service | Image | Port | Health check |
| --- | --- | --- | --- |
| `postgres` | `postgres:17` (user and password `postgres`, database `job_matcher`) | 5432 | `pg_isready -U postgres -d job_matcher`, every 2 s, 30 retries |
| `redis` | `redis:8` | 6379 | `redis-cli ping`, every 2 s, 30 retries |

**Environment**

| Variable | Value |
| --- | --- |
| `DATABASE_URL` | `postgresql://postgres:postgres@localhost:5432/job_matcher` |
| `BETTER_AUTH_SECRET` | `ci-only-secret-not-used-in-production` |
| `BETTER_AUTH_URL` | `http://localhost:3000` |
| `API_PORT` | `4000` |
| `REDIS_URL` | `redis://localhost:6379` |
| `OPENROUTER_MODEL` | `nvidia/nemotron-3-super-120b-a12b:free` |

No provider keys are set; the tests run on fake providers (see [Testing](Testing)).

**Steps**

| # | Step | Detail |
| --- | --- | --- |
| 1 | `actions/checkout@v7` | |
| 2 | `actions/setup-node@v7` | Node.js `26.11` |
| 3 | Install Bun | `curl -fsSL https://bun.sh/install \| bash -s "bun-v1.4.3"`, then adds `~/.bun/bin` to `GITHUB_PATH` |
| 4 | `bun install --frozen-lockfile` | Fails if `bun.lock` is out of date; runs `prisma generate` |
| 5 | `bun x --bun prisma migrate deploy` | Applies migrations to the service database |
| 6 | Install Chromium | `bun x playwright install --with-deps chromium` |
| 7 | `bun run lint` | Biome |
| 8 | `bun run typecheck` | `tsc` in every workspace |
| 9 | `bun run test` | API and web tests with coverage thresholds |
| 10 | `bun run test:e2e` | Playwright; with `CI` set it builds the web app for production and retries a failed test once |
| 11 | `actions/upload-artifact@v7` | Unless cancelled: uploads `playwright-report/` and `test-results/` as `playwright` (ignored if absent) |

### Job: `docker`

Runs on `ubuntu-24.04` in parallel with `check`. It catches problems that only show up in the production images and the installer.

**Environment:** `COMPOSE_FILE=deploy/compose.yml:deploy/compose.build.yml` (so every `docker compose` command builds from the checkout) and `WEB_PORT=8080`.

| # | Step | Detail |
| --- | --- | --- |
| 1 | Checkout | |
| 2 | Lint install.sh | `shellcheck install.sh` |
| 3 | Write `deploy/.env` | Random `POSTGRES_PASSWORD` and `BETTER_AUTH_SECRET` (`openssl rand -hex 32`), `BETTER_AUTH_URL=http://localhost:8080`, `API_PORT=4000`, the free model, `PROVIDERS=fake` |
| 4 | `docker compose build` | Builds the `api` target (for `migrate`, `api`, `worker`) and the `web` target with `API_URL=http://api:4000`. The images are tagged `ghcr.io/karthik-beta/job-matcher-{api,web}:latest`. |
| 5 | Start the stack | `docker compose up -d --no-build --wait --wait-timeout 120` |
| 6 | Check the API through the web proxy | `curl -fsS --retry 10 --retry-delay 2 --retry-all-errors http://localhost:8080/api/health` |
| 7 | Compose status and logs | Unless cancelled: `docker compose ps -a` and `docker compose logs --no-color` |
| 8 | Install with install.sh | See below |

**Installer test.** Step 8 runs the real installer against the images just built:

1. `docker compose down -v` removes the first stack and its volumes (the installer uses the same project name, `job-matcher`).
2. Retags both images from `:latest` to `:ci`.
3. Runs `sh install.sh` with `JOB_MATCHER_NONINTERACTIVE=1`, `JOB_MATCHER_VERSION=ci`, `JOB_MATCHER_DIR=$HOME/job-matcher` and `JOB_MATCHER_REF` set to the pull request's head commit (or `GITHUB_SHA` on a push). Because `ci` is not an `X.Y.Z` version, the image tag `ci` is used and the compose files come from that commit on GitHub. The installer's `--pull missing` uses the local `:ci` images.
4. Under `umask 022`, asserts that `.env` has mode `600`, that it contains `PROVIDERS=fake` (no keys were given), and that `<BETTER_AUTH_URL>/api/health` answers.
5. Runs the installer a second time as an upgrade, after making `.env` world-readable (`chmod 644`), and asserts that `.env` is unchanged (`diff`) and back to mode `600`.

The PowerShell installer is not exercised in CI.

### Job: `publish`

Runs only on release tags, after both `check` and `docker` pass.

| Setting | Value |
| --- | --- |
| `if` | `startsWith(github.ref, 'refs/tags/v')` |
| `needs` | `check`, `docker` |
| Matrix | `amd64` on `ubuntu-24.04`, `arm64` on `ubuntu-24.04-arm` (native builds, no emulation) |
| `permissions` | `contents: read`, `packages: write` |

Steps:

1. Checkout.
2. Log in to `ghcr.io` with the job's `GITHUB_TOKEN` as `GITHUB_ACTOR`.
3. For `api` and `web`: `docker build --target <target>` with labels `org.opencontainers.image.version=<version>` and `org.opencontainers.image.revision=$GITHUB_SHA`, tagged `ghcr.io/karthik-beta/job-matcher-<target>:<version>-<arch>`, then `docker push`. `<version>` is the tag name without its leading `v`.

The web image is built with the Dockerfile's default `API_URL=http://api:4000`.

### Job: `publish-manifest`

Runs on `ubuntu-24.04` after both `publish` matrix jobs, with `permissions: packages: write`. It logs in to GHCR and, for each target, runs:

```bash
docker buildx imagetools create --tag "$image:$version" --tag "$image:latest" \
  "$image:$version-amd64" "$image:$version-arm64"
```

This creates the multi-arch `<version>` and `latest` tags from the two per-architecture images.

### Permissions and secrets

| Job | Permissions |
| --- | --- |
| Workflow default | `contents: read` |
| `publish` | `contents: read`, `packages: write` |
| `publish-manifest` | `packages: write` |

Pushing uses only the workflow's own `GITHUB_TOKEN`; there is no personal access token to create or rotate. Each GHCR package must grant this repository write access (package page, Package settings, Manage Actions access), as [CONTRIBUTING.md](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/CONTRIBUTING.md) notes.

## Pages workflow

| Setting | Value |
| --- | --- |
| Triggers | Push to `master` that changes `site/**` or `.github/workflows/pages.yml`; manual `workflow_dispatch` |
| `permissions` | `contents: read`, `pages: write`, `id-token: write` (the OIDC token proves where the artifact came from) |
| `concurrency` | Group `pages`, `cancel-in-progress: false`: a running deploy finishes and a later push queues behind it |
| Environment | `github-pages`, URL from the deploy step |

The single `deploy` job on `ubuntu-latest` checks out the repository, runs `actions/configure-pages@v6`, uploads `site/` as is with `actions/upload-pages-artifact@v5` (there is no build step), and deploys it with `actions/deploy-pages@v5`. The site is published at https://karthik-beta.github.io/AI-Job-Resume-Matcher/. Pages does not run the checks; Biome lints `site/` as part of `check`. See [Marketing Site](Marketing-Site).

## Branch protection

From [CONTRIBUTING.md](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/CONTRIBUTING.md):

- `master` is protected, for administrators too.
- A commit needs a passing `check` job from the `CI` workflow before it can land.
- Force pushes and deletion of `master` are blocked.

The `docker` job runs on every pull request and is a prerequisite for publishing, but the documented required check is `check`. Pull request stacking rules are in [Contributing](Contributing#stacked-pull-requests).

## Versioning

| Item | Scheme |
| --- | --- |
| Releases | Semantic versioning, git tags `vX.Y.Z` (the first release is `v1.0.0`) |
| Per-architecture images | `ghcr.io/karthik-beta/job-matcher-api:<X.Y.Z>-amd64`, `...-arm64`; same for `job-matcher-web` |
| Multi-arch images | `ghcr.io/karthik-beta/job-matcher-api:<X.Y.Z>` and `:latest`; same for `job-matcher-web` |
| Image labels | `org.opencontainers.image.source`, `description`, `licenses` (from the Dockerfile), plus `version` and `revision` (from `publish`) |
| Installer | Resolves the newest GitHub release through the API, unless `JOB_MATCHER_VERSION` is set, and downloads the compose files from that release's tag |
| Self-hosted stack | `JOB_MATCHER_VERSION` in `.env` selects the image tag (default `latest`) |

The `package.json` files carry no version numbers; the git tag is the only version.

## Release procedure

1. Make sure `master` is green and contains everything for the release.
2. Create the release from `master`, which creates the tag:

   ```bash
   gh release create v1.2.0 --generate-notes
   ```

3. The tag push runs `CI` again: `check` and `docker`, then `publish` on both architectures, then `publish-manifest`.
4. When `publish-manifest` finishes, `1.2.0` and `latest` point at the new images. The next run of the installer, or an upgrade, picks up the new release.

If `check` or `docker` fails on the tag, nothing is published. If one `publish` matrix job fails, the other architecture's `<version>-<arch>` image may already be pushed, but `publish-manifest` does not run, so `<version>` and `latest` are not moved. Either re-run the failed jobs, or fix the problem on `master` and cut a new patch version.

### Verifying a release

```bash
docker buildx imagetools inspect ghcr.io/karthik-beta/job-matcher-api:1.2.0
curl -s https://api.github.com/repos/Karthik-beta/AI-Job-Resume-Matcher/releases/latest | grep tag_name
```

The first command should list `linux/amd64` and `linux/arm64` manifests.
