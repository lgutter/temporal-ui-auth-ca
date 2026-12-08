# temporal-ui-auth-ca

Builds [temporalio/ui-server](https://github.com/temporalio/ui-server) with
`auth_ca.patch` applied and publishes it as `ghcr.io/lgutter/temporal-ui`.

The patch adds `caFile` and `caData` to each `auth.providers[]` entry, so the
OIDC client can trust a custom CA. In the Docker config they are set with
`TEMPORAL_AUTH_CA` (path or `https://` URL to a PEM bundle) and
`TEMPORAL_AUTH_CA_DATA` (base64 PEM). Setting both is rejected.

Archive this repository once
[temporalio/ui#3044](https://github.com/temporalio/ui/pull/3044) is released.

## Tags

Each build is pushed under two tags:

- `<ui-server version>-auth-ca`, e.g. `v2.59.0-auth-ca`: moves to the newest
  build of that version.
- `<ui-server version>-auth-ca.<n>`, e.g. `v2.59.0-auth-ca.3`: never
  overwritten. `n` counts builds per version.

Each build gets a GitHub release under its numbered tag, with the digest. Only
builds of the latest ui-server release are marked latest.

## Builds

- **daily**: builds the latest ui-server release if it has no image yet.
- **weekly**: rebuilds the latest release, picking up Alpine package fixes.
- **manual**: `gh workflow run build.yaml [-f version=v2.59.0]` always builds.
  Use it to ship a base image fix without waiting for the weekly run.

## Signature

Images are signed with the key in `cosign.pub`, without a transparency log
entry:

```sh
cosign verify --insecure-ignore-tlog --key cosign.pub ghcr.io/lgutter/temporal-ui@<digest>
```

## When the patch no longer applies

The build fails at "Apply patch". Regenerate the patch against the new tag:

```sh
git clone https://github.com/temporalio/ui-server && cd ui-server
git checkout <version>
git apply --3way ../auth_ca.patch   # resolve conflicts
go test ./server/...
git add -A && git diff --cached > ../auth_ca.patch
```
