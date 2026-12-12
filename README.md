[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fnextcloud-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/nextcloud) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/nextcloud)](https://hub.docker.com/r/readystack/nextcloud)

# Nextcloud: ReadyStack build kit

The offline build kit for the Docker image `readystack/nextcloud:v35.0.3-CE-ubuntu24.04-r10`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v35.0.3-CE-ubuntu24.04-r10](https://github.com/readystack-dev/nextcloud/releases/tag/v35.0.3-CE-ubuntu24.04-r10)
- Image: [`docker.io/readystack/nextcloud:v35.0.3-CE-ubuntu24.04-r10`](https://hub.docker.com/r/readystack/nextcloud/tags), manifest digest `sha256:35f3c6a2a551e688696247c1285e3a3c6ea8d4f9625752ade08fd1cf845ce129`
- Product page: https://readystack.dev/products/nextcloud
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=nextcloud

## The image

Single container (Apache + mod_php, one foreground process) running Nextcloud Server. SELF-CONTAINED: the database is a self-managed EMBEDDED SQLite file (owncloud.db) under /var/www/html/data — the image IS the complete running instance, no external DB and no sidecar required. (The image contains only the SQLite database driver; it cannot be pointed at an external MySQL/MariaDB or PostgreSQL database.) NOT a multi-service cluster, NOT docker-compose/Kubernetes-only.

## Who uses Nextcloud and why

Households, companies and public organisations that want file sync and sharing, calendars and contacts on a server they choose.

Nextcloud stores files, contacts and calendars on your own server, keeps them in sync across devices, and lets you share them, with apps such as calendar, mail and video chat.

A typical use: A small firm wants its documents off personal laptops and in one place it controls. With Nextcloud each person's files sync between the server and their devices, projects get shared folders, and a client gets access to just the files meant for them.

From the upstream project's own description: https://github.com/nextcloud/server.

Nextcloud is distributed under its upstream licence (AGPL-3.0-or-later); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v35.0.3-CE-ubuntu24.04-r10 release](https://github.com/readystack-dev/nextcloud/releases/tag/v35.0.3-CE-ubuntu24.04-r10): `ReadyStack-nextcloud-v35.0.3-CE-ubuntu24.04-r10.tar.gz` (375.4 MB), SHA-256 `5a94b0ef4ff2adb333171403472f8baa5a12738ca99bea30cb6131507379510a`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-nextcloud-v35.0.3-CE-ubuntu24.04-r10.rebuild.json.sigstore ReadyStack-nextcloud-v35.0.3-CE-ubuntu24.04-r10.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-nextcloud-v35.0.3-CE-ubuntu24.04-r10.tar.gz
cd v35.0.3-CE-ubuntu24.04-r10
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-nextcloud-v35.0.3-CE-ubuntu24.04-r10.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/nextcloud/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
