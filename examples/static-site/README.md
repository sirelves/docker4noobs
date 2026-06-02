# Site estático com Nginx

Este exemplo cria uma imagem Nginx que serve um arquivo `index.html`.

## Build

```bash
docker build -t docker4noobs-static-site .
```

## Run

```bash
docker run --rm -p 8080:80 docker4noobs-static-site
```

Acesse:

```text
http://localhost:8080
```
