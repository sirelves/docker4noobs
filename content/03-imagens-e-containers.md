# 03 - Imagens e containers

Imagens e containers são dois dos conceitos mais importantes do Docker.

## Imagem

Uma imagem é um pacote imutável usado para criar containers.

Ela contém camadas com arquivos, dependências e instruções.

Exemplos:

```bash
docker pull nginx
docker pull postgres
docker pull node
```

Para listar imagens baixadas:

```bash
docker images
```

## Container

Um container é criado a partir de uma imagem.

Você pode criar vários containers usando a mesma imagem:

```bash
docker run -d --name nginx-1 -p 8081:80 nginx
docker run -d --name nginx-2 -p 8082:80 nginx
```

Agora acesse:

```text
http://localhost:8081
http://localhost:8082
```

Os dois containers usam a mesma imagem, mas são instâncias diferentes.

Limpe:

```bash
docker stop nginx-1 nginx-2
docker rm nginx-1 nginx-2
```

## Tags

Imagens podem ter tags.

Exemplo:

```bash
docker pull node:22
docker pull node:22-alpine
docker pull postgres:16
```

A tag fica depois dos dois pontos.

Quando você usa apenas `node`, Docker assume `node:latest`.

Evite depender de `latest` em projetos reais, porque ela pode mudar com o tempo. Prefira tags explícitas, como `node:22` ou `postgres:16`.

## Baixando imagens

```bash
docker pull redis:7
```

Depois:

```bash
docker images
```

## Removendo imagens

Para remover uma imagem:

```bash
docker rmi redis:7
```

Se existir algum container baseado nela, mesmo parado, Docker pode impedir a remoção. Nesse caso, remova o container primeiro.

## Inspecionando

Veja detalhes de uma imagem:

```bash
docker image inspect nginx
```

Veja detalhes de um container:

```bash
docker run -d --name inspecionar-nginx nginx
docker inspect inspecionar-nginx
```

Limpe:

```bash
docker stop inspecionar-nginx
docker rm inspecionar-nginx
```

## O ciclo básico

O ciclo mais comum é:

1. baixar ou criar uma imagem;
2. executar um container;
3. ver logs;
4. parar o container;
5. remover o container;
6. atualizar a imagem ou configuração;
7. repetir.

## Exercício

1. Baixe a imagem `redis:7`.
2. Rode um container chamado `meu-redis`.
3. Confira se ele está em execução.
4. Pare o container.
5. Remova o container.
6. Remova a imagem.

---

<div align="center">

[« 02 - Primeiros comandos](02-primeiros-comandos.md) — [Índice](../README.md#roadmap) — [04 - Dockerfile »](04-dockerfile.md)

</div>
