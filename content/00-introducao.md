# 00 - Introdução ao Docker

Docker é uma ferramenta para criar, distribuir e executar aplicações em containers.

Um container é um ambiente isolado que carrega tudo que uma aplicação precisa para rodar: sistema base, bibliotecas, arquivos, variáveis de ambiente e comando de inicialização.

Na prática, Docker ajuda a responder perguntas como:

- "Como rodo esse projeto sem instalar tudo na minha máquina?"
- "Como garanto que o banco usado no time é o mesmo para todo mundo?"
- "Como testo minha aplicação em um ambiente parecido com produção?"
- "Como publico minha aplicação de um jeito mais previsível?"

## O problema clássico

Imagine que um projeto precisa de:

- Node.js 22;
- PostgreSQL 16;
- Redis;
- uma variável de ambiente chamada `DATABASE_URL`;
- uma pasta local para salvar arquivos temporários.

Sem Docker, cada pessoa precisa instalar e configurar tudo isso manualmente. Em pouco tempo aparecem diferenças de versão, portas ocupadas, bibliotecas faltando e comandos que funcionam em uma máquina, mas falham em outra.

Com Docker, o ambiente passa a ser descrito em arquivos. Isso não remove todos os problemas, mas torna o processo mais repetível.

## Conceitos principais

### Imagem

Uma imagem é um pacote pronto para criar containers. Ela funciona como um molde.

Exemplos:

- `nginx`
- `postgres`
- `redis`
- `node`
- `ubuntu`

### Container

Um container é uma instância em execução de uma imagem.

Se a imagem é o molde, o container é o processo rodando a partir desse molde.

### Dockerfile

Um `Dockerfile` é um arquivo com instruções para criar uma imagem.

Exemplo de instruções:

- qual imagem usar como base;
- quais arquivos copiar;
- quais comandos executar;
- qual porta expor;
- qual comando iniciar.

### Registry

Um registry é um lugar onde imagens Docker são publicadas e baixadas.

O mais conhecido é o Docker Hub: <https://hub.docker.com>.

### Volume

Um volume é uma forma de persistir dados fora do ciclo de vida do container.

Isso é importante porque containers podem ser apagados e recriados. Se os dados estiverem somente dentro do container, eles podem sumir junto.

### Rede

Docker permite criar redes internas para containers conversarem entre si.

Com isso, uma API pode conversar com um banco usando o nome do serviço, em vez de depender de um endereço complicado.

### Docker Compose

Docker Compose é uma ferramenta para definir e rodar vários containers com um arquivo `compose.yml`.

Exemplo comum:

- uma API;
- um banco PostgreSQL;
- um Redis;
- uma ferramenta de administração.

## Docker não é uma máquina virtual

Essa confusão é comum.

Uma máquina virtual simula um computador inteiro, incluindo um sistema operacional completo. Um container compartilha o kernel do sistema hospedeiro e isola processos, arquivos, rede e configurações.

Por isso containers costumam ser mais leves e rápidos que máquinas virtuais.

## O que você vai aprender

Neste guia, você vai aprender a:

- instalar e testar Docker;
- rodar containers prontos;
- entender imagens e containers;
- criar sua primeira imagem com Dockerfile;
- mapear portas;
- persistir dados com volumes;
- conectar serviços com redes;
- usar Docker Compose;
- evitar alguns erros comuns de iniciante.

## Para ir além

Se quiser uma introdução mais aprofundada sobre como containers funcionam por baixo dos panos, vale a leitura:

- [Introdução a containers](https://caioau.net/blog/intro-containers/) — artigo da comunidade explicando os conceitos com mais detalhes.

## Exercício rápido

Antes de seguir, tente explicar com suas palavras:

1. O que é uma imagem?
2. O que é um container?
3. Por que volumes são importantes?
4. Por que Docker ajuda em projetos com várias dependências?

Não precisa acertar perfeitamente agora. Volte a essas perguntas depois dos próximos capítulos.

---

<div align="center">

[Índice](../README.md#roadmap) — [01 - Instalação »](01-instalacao.md)

</div>
