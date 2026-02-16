# Regiones y Progresion

Flujo recomendado para jugar en grupo:

- Inicio: `Kanto`
- Orden oficial: `Johto -> Hoenn -> Sinnoh`
- `Unova` solo como contenido custom opcional si tienes datapacks compatibles.

## Cambio de region (cuando todos terminen su cup)

1. Mover datapacks de la nueva region desde `data/datapacks/extra/` a `data/datapacks/`.
2. Ejecutar setup regional por RCON.
3. Reiniciar una vez.

## Comandos

```bash
docker exec cobbleverse-docker rcon-cli "datapack list"
docker exec cobbleverse-docker rcon-cli "function setup:johto"
docker exec cobbleverse-docker rcon-cli "function setup:hoenn"
docker exec cobbleverse-docker rcon-cli "function setup:sinnoh"
docker compose restart cobbleverse-docker
```
