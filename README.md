# rootless
A collection of rootless containers


## Redis/Valkey
Both containers start as UID:GID `1000:1000`, and contrary to the upstream image they no longer need root to initialize the container. If you need a custom image with custom UID/GID values, change the compose file and build it with `docker compose build -t my-image-tag:latest valkey` or redis.
One caveat is that the storage permissions must be set beforehand, starting the container with storage owned by someone else will not automatically set the permissions.

We build the :latest-tags from alpine in this repo, to build from another source tag you can use:
```sh
docker build --build-arg SOURCE_VERSION=alpine \
  --build-arg UID=1001 --build-arg GID=1001 \
  -t rootless/redis redis/
docker build --build-arg SOURCE_VERSION=alpine \
  --build-arg UID=1001 --build-arg GID=1001 \
  -t rootless/valkey valkey/
```

The :latest images can be fetched at:

```
cr.osshield.eu/rootless/redis:latest
cr.osshield.eu/rootless/valkey:latest

ghcr.io/osshield/rootless/redis:latest
ghcr.io/osshield/rootless/valkey:latest
```

## CI publishing

The build workflow publishes both images for `linux/amd64` and `linux/arm64`
on pushes to `main`, daily at 03:10 UTC, or via a manual run on `main`.
It refreshes the upstream Alpine images and pushes `latest` to both registries.

OSShield registry login uses
[`scheiblingco/redskap-actions/docker-login@v2`](https://github.com/scheiblingco/redskap-actions/tree/v2/docker-login)
with OIDC against `https://pkg.osshield.eu` and registry vhost `cr.osshield.eu`.
Configure a Redskap trust binding with write access for `OSShield/rootless`,
ref `refs/heads/main`, and workflow `.github/workflows/build-latest.yml`, allowing
the `push`, `schedule`, and `workflow_dispatch` events. The OIDC audience defaults
to `https://pkg.osshield.eu` and must match the server configuration.

GHCR authentication uses the workflow's `GITHUB_TOKEN` with `packages: write`;
no registry password or personal access token is required.
