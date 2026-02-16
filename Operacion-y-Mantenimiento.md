# Operacion y Mantenimiento

## Politica de versiones

Este proyecto usa versiones pinneadas por tag para reproducibilidad:

- `itzg/minecraft-server:java21`
- `itzg/mc-backup:2026.2.0`

Cuando quieras actualizar, primero valida en una ventana controlada y luego vuelve a pinnear.

## Actualizar con seguridad

```bash
./scripts/update-safe.sh
```

## Rollback rapido

```bash
./scripts/rollback-last-update.sh
```

## Revisar pregeneracion

```bash
docker exec cobbleverse-docker rcon-cli "chunky progress"
```

## Logs

```bash
docker logs -f cobbleverse-docker
```
