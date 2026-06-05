# 01 - Instalação e primeiro teste

Neste capítulo, vamos instalar Docker e verificar se ele está funcionando.

## Windows

No Windows, a forma mais comum é usar o Docker Desktop com WSL 2.

Passos gerais:

1. Instale o WSL 2.
2. Instale uma distribuição Linux, como Ubuntu.
3. Instale o Docker Desktop.
4. Ative a integração com WSL nas configurações do Docker Desktop.
5. Abra um terminal e teste os comandos.

Link oficial: <https://docs.docker.com/desktop/setup/install/windows-install/>

> 💡 **Nunca mexeu com WSL?** O WSL (Windows Subsystem for Linux) é o que permite rodar Linux dentro do Windows, e o Docker Desktop se apoia nele. Se quiser entender o WSL com calma antes de seguir, vale a pena dar uma olhada no [WSL4noobs](https://github.com/Salandin/wsl4noobs).

## macOS

No macOS, use o Docker Desktop.

Link oficial: <https://docs.docker.com/desktop/setup/install/mac-install/>

Depois da instalação, abra o Docker Desktop e aguarde o serviço iniciar.

## Linux

No Linux, você pode instalar o Docker Engine.

Link oficial: <https://docs.docker.com/engine/install/>

Em muitas distribuições, também é possível instalar Docker pelos pacotes do sistema. Para evitar versões antigas, prefira a documentação oficial da sua distro ou do Docker.

### Docker Engine ou Docker Desktop?

No Linux você não fica preso só ao terminal. Existem duas opções:

- **Docker Engine**: roda direto na linha de comando. É a forma tradicional, mais leve e a que este guia usa nos exemplos.
- **Docker Desktop para Linux**: além de incluir o Engine, traz uma interface gráfica para visualizar e gerenciar imagens, containers e volumes. Em distribuições suportadas — como **Ubuntu, Debian e Fedora** — ele pode facilitar bastante o início de quem está aprendendo, porque dá para enxergar o que está acontecendo sem precisar decorar comandos.

Se você está começando e gosta de uma interface visual, vale instalar o Docker Desktop. Se prefere o terminal ou quer algo mais enxuto, o Docker Engine resolve. Os comandos deste guia funcionam igual nas duas opções.

Link oficial do Docker Desktop para Linux: <https://docs.docker.com/desktop/setup/install/linux/>

## Testando a instalação

Rode:

```bash
docker --version
```

Você deve ver uma saída parecida com:

```text
Docker version 27.0.0, build abcdef
```

Agora teste um container:

```bash
docker run hello-world
```

Esse comando faz três coisas:

1. procura a imagem `hello-world` localmente;
2. baixa a imagem se ela ainda não existir;
3. cria e executa um container com essa imagem.

Se tudo funcionou, você verá uma mensagem explicando que a instalação está correta.

## Testando Docker Compose

Este guia usa o comando moderno:

```bash
docker compose version
```

Se esse comando não existir no seu ambiente, tente:

```bash
docker-compose --version
```

Algumas instalações ainda usam o binário antigo `docker-compose`. Quando isso acontecer, você pode adaptar os comandos do guia trocando `docker compose` por `docker-compose`.

## Verificando containers

Liste containers em execução:

```bash
docker ps
```

Liste todos os containers, incluindo os parados:

```bash
docker ps -a
```

O container `hello-world` deve aparecer como finalizado.

## Erros comuns

### Docker daemon is not running

Isso significa que o serviço do Docker não está iniciado.

No Windows e macOS, abra o Docker Desktop. No Linux, verifique o serviço:

```bash
sudo systemctl status docker
```

Para iniciar:

```bash
sudo systemctl start docker
```

### Permission denied

No Linux, seu usuário talvez não tenha permissão para usar Docker sem `sudo`.

Consulte a documentação oficial sobre o grupo `docker`:

```bash
sudo groupadd docker
sudo usermod -aG docker $USER
```

Se o grupo `docker` já existir, o primeiro comando pode mostrar uma mensagem de erro dizendo isso. Nesse caso, siga para o próximo comando.

Depois disso, faça logout e login novamente. Em algumas instalações, reiniciar a sessão do terminal não basta; você precisa sair da sessão do sistema operacional.

Importante: adicionar seu usuário ao grupo `docker` dá permissões elevadas. Faça isso apenas em uma máquina confiável.

## Checklist

Antes de continuar, confirme:

- `docker --version` funciona;
- `docker run hello-world` funciona;
- `docker compose version` ou `docker-compose --version` funciona;
- `docker ps -a` mostra o container finalizado;
- você sabe iniciar o Docker Desktop ou o serviço do Docker.

---

<div align="center">

[« 00 - Introdução](00-introducao.md) — [Índice](../README.md#roadmap) — [02 - Primeiros comandos »](02-primeiros-comandos.md)

</div>
