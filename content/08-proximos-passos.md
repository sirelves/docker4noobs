# 08 - Próximos passos

Se você chegou até aqui, já tem uma base para usar Docker em projetos simples.

Agora você pode escolher um caminho de aprofundamento.

## Para desenvolvimento backend

Estude:

- Docker Compose com banco de dados;
- variáveis de ambiente;
- healthchecks;
- logs;
- scripts de inicialização;
- conexão entre API e banco.

Exercício sugerido:

Crie uma API simples que conecta em um PostgreSQL usando Compose.

## Para frontend

Estude:

- imagens Node.js;
- build de aplicações;
- servir arquivos estáticos com Nginx;
- diferença entre ambiente de build e ambiente de runtime.

Exercício sugerido:

Crie uma aplicação frontend, gere o build e sirva os arquivos com Nginx em um container.

## Para QA

Estude:

- containers para testes;
- bancos descartáveis;
- Selenium, Playwright ou Cypress em containers;
- ambientes reproduzíveis para CI.

Exercício sugerido:

Suba uma aplicação e rode testes end-to-end contra ela usando Compose.

## Para DevOps

Estude:

- publicação de imagens em registries;
- Docker Hub;
- GitHub Container Registry;
- pipelines com GitHub Actions;
- segurança de imagens;
- deploy em servidores.

Exercício sugerido:

Crie uma pipeline que faz build de uma imagem e publica em um registry.

## Assuntos para aprender depois

- multi-stage builds;
- healthchecks;
- Docker contexts;
- BuildKit;
- Docker Scout;
- segurança de containers;
- rootless Docker;
- Kubernetes;
- Podman;
- container registries;
- observabilidade.

## Links úteis

- Documentação do Docker: <https://docs.docker.com/>
- Docker Hub: <https://hub.docker.com/>
- Dockerfile reference: <https://docs.docker.com/reference/dockerfile/>
- Compose file reference: <https://docs.docker.com/reference/compose-file/>

## Projeto final

Monte um ambiente com:

- uma API;
- um banco PostgreSQL;
- um volume para persistir dados;
- uma rede interna;
- um `Dockerfile`;
- um `compose.yml`;
- um README ensinando a rodar.

Se você conseguir explicar cada parte desse ambiente para outra pessoa, você deixou de ser noob nesse pedaço.

---

<div align="center">

[« 07 - Boas práticas](07-boas-praticas.md) — [Índice](../README.md#roadmap) — [Glossário »](glossario.md)

</div>
