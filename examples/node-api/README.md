# API Node.js

Este exemplo cria uma API HTTP simples usando apenas módulos nativos do Node.js.

## Build

```bash
docker build -t docker4noobs-node-api .
```

## Run

```bash
docker run --rm -p 3000:3000 docker4noobs-node-api
```

Teste:

```bash
curl http://localhost:3000
curl http://localhost:3000/health
```
