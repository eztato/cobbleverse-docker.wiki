# Configuracion y Capas

Para evitar caos en updates, el proyecto usa capas:

## Capa 1: Infraestructura

Archivo: `docker-compose.yml`

Aqui van RAM, puertos, backups, RCON y automatizaciones.

## Capa 2: Overrides versionados

Carpeta: `config/`

Aqui van ajustes permanentes que quieres guardar en git.

Ejemplo:

- `config/cobblemon/main.json` (incluye `playerDamagePokemon=true`)

## Capa 3: Runtime generado

Carpeta: `data/`

Aqui se generan mundo, logs, configs runtime y mods descargados.

## Promover una config runtime a override

```bash
./scripts/promote-config.sh data/config/cobblemon/main.json
```

Luego aplica:

```bash
docker compose restart cobbleverse-docker
```
