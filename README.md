## 👋 Welcome to alpine 🚀  

alpine base image, published as `casjaysdev/alpine`.
It ships no services of its own; use it directly or as a `FROM` base.  
  
  
## Install my system scripts  

```shell
 sudo bash -c "$(curl -q -LSsf "https://github.com/systemmgr/installer/raw/main/install.sh")"
 sudo systemmgr --config && sudo systemmgr install scripts  
```
  
## Automatic install/update  
  
```shell
dockermgr update os alpine
```
  
## Install and run container
  
```shell
mkdir -p "/srv/root/docker/casjaysdev/alpine/latest"
git clone "https://github.com/dockermgr/alpine" "$HOME/.local/share/CasjaysDev/dockermgr/alpine"
cp -Rfva "$HOME/.local/share/CasjaysDev/dockermgr/alpine/rootfs/." "/srv/root/docker/casjaysdev/alpine/latest/"
docker run -d \
--restart always \
--privileged \
--name casjaysdev-alpine-latest \
--hostname alpine \
-e TZ=${TIMEZONE:-America/New_York} \
-v "/srv/root/docker/casjaysdev/alpine/latest/data:/data:z" \
-v "/srv/root/docker/casjaysdev/alpine/latest/config:/config:z" \
casjaysdev/alpine:latest
```
  
## via docker-compose  
  
```yaml
version: "2"
services:
  ProjectName:
    image: casjaysdev/alpine
    container_name: casjaysdev-alpine-latest
    environment:
      - TZ=America/New_York
      - HOSTNAME=alpine
    volumes:
      - "/srv/root/docker/casjaysdev/alpine/latest/data:/data:z"
      - "/srv/root/docker/casjaysdev/alpine/latest/config:/config:z"
    restart: always
```

## Tags

Images are built for `linux/amd64` and `linux/arm64`.

| Tag | Dockerfile | Built from |
|-----|------------|------------|
| `latest` | `Dockerfile` | `alpine:latest` |
| `3.14` | `Dockerfile.3.14` | `alpine:3.14` |
| `3.15` | `Dockerfile.3.15` | `alpine:3.15` |
| `3.16` | `Dockerfile.3.16` | `alpine:3.16` |
| `3.17` | `Dockerfile.3.17` | `alpine:3.17` |
| `3.18` | `Dockerfile.3.18` | `alpine:3.18` |
| `3.19` | `Dockerfile.3.19` | `alpine:3.19` |
| `3.20` | `Dockerfile.3.20` | `alpine:3.20` |
| `3.21` | `Dockerfile.3.21` | `alpine:3.21` |
| `3.22` | `Dockerfile.3.22` | `alpine:3.22` |
| `3.23` | `Dockerfile.3.23` | `alpine:3.23` |
| `edge` | `Dockerfile.edge` | `alpine:edge` |
| `testing` | `Dockerfile.testing` | `alpine:testing` |

The default build also pushes a year-month tag (`yymm`) with `latest`.

- `latest` is built from `alpine:latest` with the apk repositories
  set to `edge`; this is intentional.
- `testing` pulls `alpine:testing`, which Docker Hub did not list when
  this was written, so that variant cannot currently be built.

## Commands

| Command | Result |
|---------|--------|
| none | runs any `init.d` service scripts, then stays running |
| any program, e.g. `bash -c '...'` | replaces the entrypoint; its exit status is the container's |
| `shell [args]` | login shell, or `sh` with the given arguments |
| `exec <cmd>` | runs the command |
| `init` | prepares the container and exits |
| `healthcheck` | runs the health check |

## Supported environment variables

Pass these with `docker run -e` or compose `environment`. Files in
`/config/env/*.sh` are read afterwards and override them.

| Variable | Default | Effect |
|----------|---------|--------|
| `TZ` | `America/New_York` | time zone, applied on first start |
| `LANG` | `en_US.UTF-8` | locale; `LC_ALL` follows it |
| `ENTRYPOINT_MESSAGE` | `yes` | `no` silences the startup lines |
| `DEBUGGER` | unset | `on` enables script tracing |
| `DEBUGGER_OPTIONS` | unset | extra `set` flags when debugging |
| `HEALTH_ENABLED` | `yes` | any other value makes the health check pass without checking |
| `CUSTOM_DNS` | unset | `yes` keeps the container's `/etc/resolv.conf`; otherwise it is replaced on first start |
| `EMAIL_RELAY` | unset | mail relay as `host[:port]` (else `172.17.0.1:25`), written to `/config/msmtp/msmtprc` if that file is absent |

Set the host name with `--hostname`; an `-e HOSTNAME` value is
overwritten.

The image also sets `TERM`, `PATH`, `SHELL`, `USER`, `CONTAINER_NAME`,
`WWW_ROOT_DIR` and `DISTRO_VERSION` (the image version, such as
`latest`).

Executables placed in `/config/bin` or `/data/bin` are linked into
`/usr/local/bin` on first start. A derived image can set its own
defaults in `/usr/local/etc/docker/functions/*.sh` with
`export VAR="${VAR:-value}"`.

## Build arguments

| Argument | Purpose |
|----------|---------|
| `PULL_URL`, `DISTRO_VERSION` | base image and tag |
| `PACK_LIST` | packages installed at build time |
| `TIMEZONE`, `LANGUAGE` | default time zone and locale |

## Get source files  
  
```shell
dockermgr download src os alpine
```
  
## Build container  
  
```shell
git clone "https://github.com/dockersrc/alpine" "$HOME/Projects/github/dockersrc/alpine"
cd "$HOME/Projects/github/dockersrc/alpine" && buildx all 
```
  
## Authors  
  
🤖 casjay: [Github](https://github.com/casjay) 🤖  
⛵ casjaysdev: [Github](https://github.com/dockersrc) [Docker](https://hub.docker.com/u/casjaysdev) ⛵
