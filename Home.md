# Cobbleverse Docker Wiki

Bienvenido. Esta wiki esta hecha para que cualquier persona pueda montar y administrar el servidor sin experiencia previa.

## Empieza aqui

1. [[Inicio Rapido]]
2. [[Configuracion y Capas]]
3. [[Regiones y Progresion]]
4. [[Operacion y Mantenimiento]]
5. [[FAQ]]

## Resultado esperado

Con este proyecto obtienes:

- Minecraft `1.21.1` con modpack `CobbleVerse`
- Descarga automatica de mods por Modrinth
- Pregeneracion automatica de chunks
- Backups diarios
- Flujo por regiones oficial (Kanto -> Johto -> Hoenn -> Sinnoh)
- Unova y otras regiones quedan como contenido custom opcional

## Atajo rapido

```bash
cp .env.example .env
docker compose up -d
docker logs -f cobbleverse-docker
```

Si quieres entender que esta pasando por dentro, ve a [[Configuracion y Capas]].

## Repositorio

- Codigo: `https://github.com/eztato/cobbleverse-docker`
