# Nexus Docker

Docker deployment for Nexus Network prover node.

## Quick Start

```bash
# Start prover
docker-compose up -d

# Check logs
docker-compose logs -f nexus-prover

# Stop
docker-compose down
```

## Configuration

Edit `docker-compose.yml` to set:
- `PROVER_ID` — Your prover ID
- `LOG_LEVEL` — Logging level (default: info)

## Files

- `Dockerfile` — Custom prover build
- `Dockerfile.official` — Official Nexus image
- `docker-compose.yml` — Service orchestration

## Requirements

- Docker 20.10+
- Docker Compose v2
- 2+ CPU cores recommended
- 4GB+ RAM

## Monitoring

```bash
# Check container status
docker ps | grep nexus

# Resource usage
docker stats nexus-prover
```
