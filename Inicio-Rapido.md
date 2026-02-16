# Inicio Rapido

## 1) Clonar

```bash
git clone https://github.com/eztato/cobbleverse-docker.git
cd cobbleverse-docker
```

## 2) Crear `.env`

```bash
cp .env.example .env
```

Edita `.env` y cambia `RCON_PASSWORD` por una clave fuerte.

## 3) Iniciar servidor

```bash
docker compose up -d
```

## 4) Ver logs

```bash
docker logs -f cobbleverse-docker
```

## 5) Estado

```bash
docker compose ps
```

## Modo local liviano (opcional)

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d
```
