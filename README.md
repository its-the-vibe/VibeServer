# VibeServer

[![CI](https://github.com/its-the-vibe/VibeServer/actions/workflows/ci.yaml/badge.svg)](https://github.com/its-the-vibe/VibeServer/actions/workflows/ci.yaml)

A small Go HTTP server for serving static files. By default, it serves files from
`dist` on port `8080`. The repository includes a sample page in `html/`.

## Run locally

Install Go 1.27.4 or later, then run the server with the sample page:

```sh
DIST_DIR=html go run ./cmd/vibeserver
```

Open [http://localhost:8080](http://localhost:8080). You can override the
listening port with `PORT` and the directory served with `DIST_DIR`.

To build or test the project:

```sh
make build
make test
```

The built binary is written to `bin/vibeserver`.

## Run with Docker Compose

Copy the example environment file and start the service:

```sh
cp .env.example .env
docker compose up --build
```

Compose publishes the configured host `PORT` to the server's port `8080` and
mounts `html/` as the served directory. Set `PORT` in `.env` to change the host
port.
