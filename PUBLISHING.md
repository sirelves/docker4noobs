# Publicação no índice 4noobs

Este arquivo ajuda a preparar o PR no repositório principal `he4rt/4noobs`.

Antes de abrir PR, valide a ideia no canal `#4noobs` do Discord da HE4RT, como indicado no template de issues do projeto.

## Checklist do PR

- [x] O guia está finalizado.
- [x] O README segue o template de roadmap do 4noobs.
- [x] O conteúdo não fere direitos autorais.
- [x] A entrada foi adicionada no `README.MD` do `he4rt/4noobs`.
- [x] A entrada foi adicionada em `.github/config.json` do `he4rt/4noobs`.
- [x] Os links apontam para o repositório publicado.

## Entrada para o README.MD

Sugestão para a seção `Ferramentas`:

```md
| Docker | Aprenda Docker do zero: containers, imagens, Dockerfile, volumes, redes e Docker Compose para ambientes de desenvolvimento mais previsíveis. | [Elves S.](https://github.com/sirelves) | [Clique aqui ➡️](https://github.com/sirelves/docker4noobs) |
```

## Entrada para .github/config.json

Use este bloco como base para adicionar o guia em `.github/config.json`.

```json
{
  "name": "Docker4noobs",
  "tags": ["DevOps", "Containers", "Ambientes"],
  "image": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg",
  "description": "Aprenda Docker do zero: containers, imagens, Dockerfile, volumes, redes e Docker Compose para ambientes de desenvolvimento mais previsíveis.",
  "category": "Ferramentas",
  "author": {
    "name": "Elves S.",
    "username": "sirelves",
    "avatar_url": "https://github.com/sirelves.png"
  },
  "url": "https://github.com/sirelves/docker4noobs"
}
```
