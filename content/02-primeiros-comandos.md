# 02 - Primeiros comandos

Agora que Docker está instalado, vamos rodar alguns containers simples.

## Rodando um container interativo

Execute:

```bash
docker run -it ubuntu bash
```

O que esse comando faz:

- `docker run`: cria e executa um container;
- `-it`: abre um terminal interativo;
- `ubuntu`: imagem usada;
- `bash`: comando executado dentro do container.

Dentro do container, rode:

```bash
cat /etc/os-release
```

Para sair:

```bash
exit
```

## Listando containers

Containers em execução:

```bash
docker ps
```

Todos os containers:

```bash
docker ps -a
```

## Nomeando um container

```bash
docker run --name meu-ubuntu -it ubuntu bash
```

Se você sair e tentar criar outro container com o mesmo nome, Docker vai reclamar. Nomes precisam ser únicos.

Remova o container:

```bash
docker rm meu-ubuntu
```

## Rodando em segundo plano

Suba um Nginx em background:

```bash
docker run -d --name meu-nginx nginx
```

O `-d` vem de detached mode. O container roda em segundo plano.

Veja se está rodando:

```bash
docker ps
```

Pare o container:

```bash
docker stop meu-nginx
```

Remova:

```bash
docker rm meu-nginx
```

## Mapeando portas

Suba o Nginx expondo a porta 80 do container na porta 8080 da sua máquina:

```bash
docker run -d --name site -p 8080:80 nginx
```

Abra no navegador:

```text
http://localhost:8080
```

O formato é:

```text
porta_da_sua_maquina:porta_do_container
```

Pare e remova:

```bash
docker stop site
docker rm site
```

## Vendo logs

Rode novamente:

```bash
docker run -d --name site -p 8080:80 nginx
```

Veja os logs:

```bash
docker logs site
```

Para acompanhar em tempo real:

```bash
docker logs -f site
```

Use `Ctrl+C` para parar de acompanhar os logs. Isso não para o container.

## Executando comandos em um container rodando

```bash
docker exec -it site sh
```

Dentro do container:

```bash
ls
exit
```

## Limpando

```bash
docker stop site
docker rm site
```

## Comandos que você usou

```bash
docker run
docker ps
docker ps -a
docker stop
docker rm
docker logs
docker exec
```

## Exercício

1. Suba um container chamado `web` com Nginx na porta `3000`.
2. Acesse `http://localhost:3000`.
3. Veja os logs do container.
4. Entre no container com `docker exec`.
5. Pare e remova o container.

---

<div align="center">

[« 01 - Instalação](01-instalacao.md) — [Índice](../README.md#roadmap) — [03 - Imagens e containers »](03-imagens-e-containers.md)

</div>
