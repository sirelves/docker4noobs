# Publicação no índice 4noobs

Este arquivo ajuda a preparar o PR no repositório principal `he4rt/4noobs`.

Antes de abrir PR, valide a ideia no canal `#4noobs` do Discord da HE4RT, como indicado no template de issues do projeto.

## Checklist do PR

- [ ] O guia está finalizado.
- [ ] O README segue o template de roadmap do 4noobs.
- [ ] O conteúdo não fere direitos autorais.
- [ ] A entrada foi adicionada no `README.MD` do `he4rt/4noobs`.
- [ ] A entrada foi adicionada em `.github/config.json` do `he4rt/4noobs`.
- [ ] Os links apontam para o repositório publicado.

## Entrada para o README.MD

Sugestão para a seção `Ferramentas`:

```md
| Docker | Aprenda Docker do zero: containers, imagens, Dockerfile, volumes, redes e Docker Compose para ambientes de desenvolvimento mais previsíveis. | [Seu Nome](https://github.com/seu-usuario) | [Clique aqui ➡️](https://github.com/seu-usuario/docker4noobs) |
```

## Entrada para .github/config.json

Substitua `Seu Nome`, `seu-usuario` e a URL do repositório antes de abrir PR.

```json
{
  "name": "Docker4noobs",
  "tags": ["DevOps", "Containers", "Ambientes"],
  "image": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg",
  "description": "Aprenda Docker do zero: containers, imagens, Dockerfile, volumes, redes e Docker Compose para ambientes de desenvolvimento mais previsíveis.",
  "category": "Ferramentas",
  "author": {
    "name": "Seu Nome",
    "username": "seu-usuario",
    "avatar_url": "https://github.com/seu-usuario.png"
  },
  "url": "https://github.com/seu-usuario/docker4noobs"
}
```
