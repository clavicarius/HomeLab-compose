# Arcane

Arcane is a web-based manager for Docker containers and Compose projects.

## Requirements

* Docker Engine and Docker Compose
* A merged `.env` file in this directory

Create the environment file from the shared and Arcane-specific examples:

```bash
cd arcane
../scripts/create-env.sh
```

Set `ARCANE_APP_URL` to the URL clients and managed agents can use to reach
Arcane, and replace `ARCANE_ENCRYPTION_KEY` with a unique random key before
starting the service. For example, generate a key with
`openssl rand -base64 32`.

The default app URL uses the Traefik hostname
`https://arcane.${HOMELAB_DOMAIN}`. Ensure that hostname resolves to Traefik,
and keep `ARCANE_IP` within the configured `SUBNET` without colliding with
another service.

## Start

```bash
docker compose pull
docker compose up -d
```

Arcane is available at `ARCANE_APP_URL`.

## Persistent data

Arcane's application data and managed Compose projects are stored at the host
paths configured by `ARCANE_DATA_PATH` and `ARCANE_PROJECTS_PATH`. The Docker
socket is mounted so Arcane can manage the local Docker Engine.

The CLI password reset command is enabled, and Arcane analytics are disabled.
