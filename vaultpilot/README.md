# VaultPilot Umbrel Package Source

This directory contains the VaultPilot Umbrel app package source. It is intended
for submission to the Umbrel app catalog after the backend container image is
published and pinned by digest.

## Runtime Defaults

- The Umbrel deterministic app password is used as `VAULTPILOT_API_KEY`.
- `VAULTPILOT_OWNER_UI_ENABLED` is forced to `false`.
- The package creates a local age identity at `/data/age/vaultpilot.agekey` on
  first start.
- Backup archives are stored in `/data/backups`.
- The default backup source is `/data/sources/default`.
- Schedules are disabled by default so the first run remains operator-driven.

## Submission Gate

Before submitting this package:

1. Publish the backend image to a public registry.
   `scripts/distribution/build-push-umbrel-image.sh` builds the backend image,
   pushes it to GHCR, and prints the immutable digest to use below.
   The default GHCR path requires:

   ```bash
   gh auth refresh -h github.com -s write:packages
   gh auth token | sudo -n docker login ghcr.io -u sebhosting --password-stdin
   DOCKER_CMD='sudo -n docker' scripts/distribution/build-push-umbrel-image.sh
   ```

2. Replace `REPLACE_WITH_PUBLISHED_DIGEST` in `docker-compose.yml` with the
   immutable image digest.
3. In GitHub Packages, set `vaultpilot-backend` visibility to public. Anonymous
   users must be able to pull the pinned GHCR image.
4. Run `scripts/distribution/validate-umbrel-package.sh`.
5. Run `DOCKER_CMD='sudo -n docker' scripts/distribution/verify-ghcr-public-pull.sh`
   to verify anonymous GHCR pull access for the pinned image.
6. Run `DOCKER_CMD='sudo -n docker' scripts/distribution/smoke-umbrel-container.sh`
   to verify the pinned image starts with Umbrel-like volumes and env.
7. Test install in a clean Umbrel development environment.
8. Add gallery screenshots that do not expose private hostnames, paths, license
   values, customer data, or operator infrastructure.

Do not submit this package while the image digest placeholder is present.

For a package shaped like the Umbrel app-store repository, run:

```bash
scripts/distribution/export-umbrel-package.sh
```

The exported directory is `release/umbrel-app-store/vaultpilot` by default.

To prepare the ignored local submission package with a clean gallery screenshot,
run:

```bash
scripts/distribution/export-umbrel-submission-assets.sh
```

This generates `dashboard-umbrel-gallery.png` from fixture data and adds it to
the exported manifest gallery.

To copy the validated export into an existing Umbrel app-store checkout, run:

```bash
scripts/distribution/prepare-umbrel-submission-branch.sh /path/to/umbrel-apps
```
