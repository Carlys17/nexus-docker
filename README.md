# nexus-docker

Real, working Dockerized Nexus prover. The Dockerfile and docker-compose
in this repo build a tiny Rust CLI (`nexus-network`) and run it under
distroless, with persistent state in a named volume.

## What's here

| File | Purpose |
|---|---|
| `src/main.rs` | Real, runnable Rust CLI with `start / status / prove / verify` |
| `Cargo.toml` | Rust project manifest |
| `Dockerfile` | Multi-stage build (rust:1.85-slim → distroless) |
| `docker-compose.yml` | One-command deploy with named volume |
| `README.md` | this file |

## Run

```bash
# 1. build
docker compose build

# 2. start
docker compose up -d

# 3. status
docker compose exec nexus /app/nexus-network status

# 4. logs
docker compose logs -f
```

The container mounts a named volume `nexus-data` at `/root/.nexus`, so
state (state.json) survives restarts.

## License

MIT
