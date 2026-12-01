# github-workflows

Reusable GitHub Actions workflows for Docker apps: one way to test, release and
promote images, shared by every app repo.

| Workflow | Trigger (in the caller) | What it does |
|---|---|---|
| `docker-ci.yml` | PRs and pushes to `main` | actionlint, hadolint, `compose config`, builds every image, runs `scripts/ci-test.sh` and `scripts/smoke-test.sh` against the built images |
| `docker-candidate.yml` | `bump` button or `vX.Y.Z-rc.N` tag on main | native amd64/arm64 builds → `ghcr.io/<owner>/<repo>/<name>:vX.Y.Z-rc.N` + provenance attestation → smoke test on every platform against the published images → Trivy → GitHub prerelease with `images.json` (optionally moves a channel tag) |
| `docker-channel.yml` | manual | points `stg` or `stable` at an already released version (rollback, seeding); verifies release, digests and provenance first |
| `portainer-rollout.yml` | after docker-channel, on a self-hosted runner inside the stack | pulls `<image>:<tag>`, redeploys the Portainer stack, checks each container runs the digest it pulled (private images: Portainer's stored registry credential) |
| `docker-promote.yml` | manual (`workflow_dispatch`) | checks the RC (prerelease exists, its run passed, digests unmoved, provenance verifies, version unreleased), then re-tags the **same digests** `vX.Y.Z` (+ `latest` and `stable` if newest) and publishes the stable release with `images.json`. `dry-run` = checks only |

## Using `docker-ci.yml`

```yaml
# .github/workflows/ci.yml in the app repo
name: ci
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  docker:
    uses: christancho/github-workflows/.github/workflows/docker-ci.yml@v1.0.0
    with:
      images: '[{"name":"api","context":".","dockerfile":"api/Dockerfile"}]'
      compose-files: docker-compose.yml
```

Inputs:

| Input | Default | Notes |
|---|---|---|
| `images` | (required) | JSON list: `name`, `context`, `dockerfile` (relative to `context`) |
| `compose-files` | `""` | validated with `.env.example` as env file when present |
| `test-script` | `scripts/ci-test.sh` | skipped if missing |
| `smoke-script` | `scripts/smoke-test.sh` | skipped if missing |
| `runner` | `ubuntu-latest` | keep GitHub-hosted for public repos: fork PRs run here |

Both scripts get `IMAGE_<NAME>` (upper-cased, `-` → `_`) pointing at the image
built in this run, so they test the artifact, not the source tree. The smoke
script should be written so it also works with published images; release
candidates reuse it.

## Using `docker-candidate.yml`

```yaml
# .github/workflows/release-candidate.yml
name: release-candidate
on:
  push:
    tags: ["v*-rc.*"]
permissions:
  contents: write
  packages: write
  id-token: write
  attestations: write
jobs:
  candidate:
    uses: christancho/github-workflows/.github/workflows/docker-candidate.yml@v1.1.0
    with:
      images: '[{"name":"api","context":".","dockerfile":"api/Dockerfile"}]'
```

Cut an RC: `git tag v1.2.0-rc.1 origin/main && git push origin v1.2.0-rc.1`.
Verify an image: `gh attestation verify oci://<image>@<digest> -R <owner>/<repo> --signer-repo christancho/github-workflows`
(the signer is this repo, because the build runs in the reusable workflow).

## Using `docker-promote.yml`

```yaml
# .github/workflows/promote.yml
name: promote
on:
  workflow_dispatch:
    inputs:
      candidate: { description: "RC to promote, e.g. v1.4.0-rc.2", required: true, type: string }
      dry-run: { description: "Only run the checks", type: boolean, default: false }
permissions:
  contents: write
  packages: write
  attestations: read
jobs:
  promote:
    uses: christancho/github-workflows/.github/workflows/docker-promote.yml@v1.2.0
    with:
      candidate: ${{ inputs.candidate }}
      dry-run: ${{ inputs.dry-run }}
```

Run it: Actions → promote → Run workflow (from `main`), or
`gh workflow run promote.yml -f candidate=v1.4.0-rc.2`. Only admins/maintainers pass the checks.

## Buttons in the app repo (Actions tab)

| Button (caller) | You choose | What happens |
|---|---|---|
| **new release candidate** (`release-candidate.yml` → docker-candidate, `bump`) | patch / minor / major | next version is computed (v1.0.0 → v1.0.1-rc.1, or rc.N+1), tagged on main, built, smoke-tested, scanned → prerelease. Deploys nothing. Pushing a `vX.Y.Z-rc.N` tag still works too. |
| **deploy stg** (`deploy-stg.yml` → docker-channel `stg`, then portainer-rollout) | version, optional (empty = newest RC) | moves the `stg` tag, then the self-hosted runner inside the app's stack pulls and redeploys it immediately. Older version = rollback. |
| **promote** (`promote.yml` → docker-promote) | candidate, optional (empty = what `stg` runs) | same digests become `vX.Y.Z` + `stable` + `latest`, stable release |

## Channels (moving tags)

| Tag | Moves when | Typical user |
|---|---|---|
| `stg` | deploy stg | the maintainer's own instance |
| `stable` / `latest` | promote (newest stable only), or docker-channel with `channel: stable` | people installing the app |
| `vX.Y.Z`, `vX.Y.Z-rc.N` | never (immutable) | pinning, dev stacks |

## Conventions

- External Actions are pinned to commit SHAs, tool images to digests.
  Dependabot bumps the Actions; tool image digests are bumped by hand.
- Callers pin this repo to a release tag (`@v1.0.0`). Tags are immutable.
- Permissions default to `contents: read`; jobs ask for more only when needed.

## License

MIT
