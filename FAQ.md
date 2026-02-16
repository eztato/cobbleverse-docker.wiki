# FAQ

## El compose no arranca y pide `RCON_PASSWORD`

Crea `.env` desde `.env.example` y define `RCON_PASSWORD`.

## Cambie una config y no se aplica

Reinicia el servicio:

```bash
docker compose restart cobbleverse-docker
```

## No aparecen estructuras de nueva region

- Verifica datapacks cargados.
- Ejecuta `function setup:*` de la region.
- Reinicia una vez.

## Quiero mantener una config entre updates

Promovela a `config/` con:

```bash
./scripts/promote-config.sh data/config/ruta-del-archivo
```
