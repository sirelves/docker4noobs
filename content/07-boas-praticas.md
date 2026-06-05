# 07 - Boas práticas para iniciantes

Docker tem muitos detalhes. Este capítulo reúne práticas simples que evitam dores comuns.

## Use tags explícitas

Evite:

```dockerfile
FROM node:latest
```

Prefira:

```dockerfile
FROM node:22-alpine
```

Tags explícitas tornam builds mais previsíveis.

## Use .dockerignore

Não envie arquivos desnecessários para o build.

Exemplo:

```gitignore
node_modules
.git
.env
coverage
dist
tmp
```

Isso ajuda em:

- velocidade de build;
- tamanho da imagem;
- segurança.

## Não coloque segredos na imagem

Evite colocar senhas, tokens e chaves dentro do `Dockerfile`.

Evite:

```dockerfile
ENV API_TOKEN=token-secreto
```

Prefira passar variáveis no runtime:

```bash
docker run -e API_TOKEN=valor app
```

Ou use arquivos `.env` no Compose, sem versionar segredos reais.

## Separe build e execução

Em projetos maiores, vale separar dependências de desenvolvimento das dependências de produção.

No começo, não precisa dominar builds multi-stage imediatamente. Mas saiba que eles existem e ajudam a criar imagens menores.

## Containers devem ser descartáveis

Pense em containers como processos que podem ser recriados.

Se algo precisa permanecer, use volume.

## Prefira logs no stdout/stderr

Aplicações em container geralmente devem escrever logs na saída padrão.

Assim, você consegue ver com:

```bash
docker logs nome-do-container
```

Ou:

```bash
docker compose logs
```

## Use Compose para ambientes de desenvolvimento

Se o projeto tem mais de um serviço, Compose costuma deixar tudo mais claro.

Um arquivo `compose.yml` no repo ajuda novas pessoas a rodarem o projeto com menos passos.

## Cuidado com imagens muito grandes

Imagens grandes demoram mais para baixar, enviar e publicar.

Algumas formas de reduzir:

- usar imagens base menores quando fizer sentido;
- limpar caches depois de instalar pacotes;
- não copiar arquivos desnecessários;
- separar build de runtime.

## Não rode tudo como root quando não precisar

Muitas imagens rodam como `root` por padrão.

Em produção, prefira configurar um usuário sem privilégios quando possível.

Exemplo:

```dockerfile
RUN addgroup -S app && adduser -S app -G app
USER app
```

## Checklist rápido

Antes de publicar ou compartilhar uma imagem, pergunte:

- A imagem usa tag explícita?
- Existe `.dockerignore`?
- Senhas ficaram fora da imagem?
- A aplicação escreve logs no terminal?
- Dados importantes usam volume?
- As portas estão documentadas?
- O comando de inicialização está claro?

## Para ir além

Quando quiser se aprofundar em segurança de imagens, vale a leitura:

- [Dockerfile hardening](https://caioau.net/blog/dockerfile-hardening/) — boas práticas para deixar seus Dockerfiles mais seguros.

## Exercício

Abra o `Dockerfile` do exemplo `node-api` e responda:

1. Qual imagem base ele usa?
2. Qual porta a aplicação usa?
3. Existe `.dockerignore`?
4. O container roda como root ou usuário comum?
5. O que você melhoraria?

---

<div align="center">

[« 06 - Docker Compose](06-docker-compose.md) — [Índice](../README.md#roadmap) — [08 - Próximos passos »](08-proximos-passos.md)

</div>
