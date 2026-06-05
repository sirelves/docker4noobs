# 05 - Volumes, portas e redes

Containers são ótimos para isolar aplicações, mas eles precisam conversar com o mundo de algum jeito.

Neste capítulo, vamos ver três peças importantes:

- portas;
- volumes;
- redes.

## Portas

Quando uma aplicação roda dentro de um container, ela está isolada da sua máquina.

Para acessar essa aplicação pelo navegador ou por outro programa local, você mapeia uma porta:

```bash
docker run --rm -p 8080:80 nginx
```

Formato:

```text
porta_local:porta_do_container
```

Neste exemplo:

- `8080` é a porta da sua máquina;
- `80` é a porta dentro do container.

## Volumes

Containers podem ser removidos. Se você salva dados somente dentro deles, esses dados podem desaparecer.

Volumes ajudam a persistir dados.

### Criando um volume

```bash
docker volume create dados-postgres
```

Listando volumes:

```bash
docker volume ls
```

### Usando um volume

```bash
docker run -d \
  --name postgres-dev \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=app \
  -v dados-postgres:/var/lib/postgresql/data \
  postgres:16
```

O trecho importante:

```bash
-v dados-postgres:/var/lib/postgresql/data
```

Isso liga o volume `dados-postgres` à pasta onde o PostgreSQL guarda os dados dentro do container.

Pare e remova o container:

```bash
docker stop postgres-dev
docker rm postgres-dev
```

O volume continua existindo.

Para remover o volume:

```bash
docker volume rm dados-postgres
```

## Bind mounts

Um bind mount liga uma pasta da sua máquina a uma pasta dentro do container.

Exemplo:

```bash
docker run --rm \
  -p 8080:80 \
  -v "$PWD":/usr/share/nginx/html \
  nginx
```

Isso serve os arquivos da pasta atual usando Nginx.

No Windows PowerShell, o caminho pode ser diferente:

```powershell
docker run --rm -p 8080:80 -v ${PWD}:/usr/share/nginx/html nginx
```

## Redes

Containers podem se comunicar usando redes Docker.

Crie uma rede:

```bash
docker network create app-network
```

Suba um Redis nessa rede:

```bash
docker run -d --name redis --network app-network redis:7
```

Um container dentro da mesma rede pode acessar Redis pelo nome `redis`.

Liste redes:

```bash
docker network ls
```

Inspecione:

```bash
docker network inspect app-network
```

Limpe:

```bash
docker stop redis
docker rm redis
docker network rm app-network
```

## Quando usar cada um?

Use portas quando sua máquina precisa acessar algo dentro do container.

Use volumes quando dados precisam sobreviver depois que o container for removido.

Use redes quando containers precisam conversar entre si.

## Exercício

1. Suba um Nginx na porta `8080`.
2. Crie um volume chamado `meus-dados`.
3. Crie uma rede chamada `minha-rede`.
4. Suba um Redis conectado nessa rede.
5. Remova tudo ao final.

---

<div align="center">

[« 04 - Dockerfile](04-dockerfile.md) — [Índice](../README.md#roadmap) — [06 - Docker Compose »](06-docker-compose.md)

</div>
