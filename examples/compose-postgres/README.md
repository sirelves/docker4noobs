# PostgreSQL com Docker Compose

Este exemplo sobe um PostgreSQL com volume persistente.

Se o seu ambiente usa o binário antigo, troque `docker compose` por `docker-compose`.

## Subir

```bash
docker compose up -d
```

## Ver status

```bash
docker compose ps
```

## Entrar no banco

```bash
docker compose exec db psql -U postgres -d app
```

## Parar

```bash
docker compose down
```

## Parar e remover dados

```bash
docker compose down -v
```
