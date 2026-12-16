---
title: Installation
summary: Run WSBro with Docker or as a single binary and open its dashboard.
order: 1
---

# Installation

## Docker

```bash
docker run -d --name wsbro -p 6001:6001 \
  -e WSBRO_APP_ID=my-app \
  -e WSBRO_APP_KEY=my-key \
  -e WSBRO_APP_SECRET=my-secret \
  -e WSBRO_DASHBOARD_PASSWORD=change-me \
  ghcr.io/axvilab/wsbro
```

The image runs on `amd64` and `arm64`.

## Without Docker

Download the program for your system from [Releases](https://github.com/axvilab/wsbro/releases), or build it with Go:

```bash
go install github.com/axvilab/wsbro@latest
```

```bash
WSBRO_APP_ID=my-app WSBRO_APP_KEY=my-key WSBRO_APP_SECRET=my-secret \
WSBRO_DASHBOARD_PASSWORD=change-me wsbro
```

## See that it works

```bash
curl http://localhost:6001/health
```

answers `{"status":"ok"}`. Then open <http://localhost:6001/dashboard> with the password you set; any user name will do.

The ID, the key and the secret are yours to choose. Laravel needs the same three.

Next: [point Laravel at it](laravel.md). For a real server read [Deployment](../guide/deployment.md).
