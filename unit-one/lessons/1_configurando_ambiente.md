# Configurando o ambiente de desenvolvimento

Bemvindo ao curso de introdução a linguagem Sui Move. Vamos te guiar nesta primeira etapa no processo de configurar o ambiente de desenvolvimento para trabalhar com Sui Move e também criar um projeto básico de Olá Mundo para que você possa se familiarizar com o ecossistema Sui.

## Instalando Sui

Move é uma linguagem de programação compilada, isto quer dizer que você precisa de um compilador para conseguir escrever e rodar programas Move. O compilador faz parte do binário que você pode obter das formas descritas abaixo.

### Instalando via suiup (Recomendado)

A melhor forma de instalar Sui é através do `suiup`. Desta forma você consegue facilmente instalar binários e gerenciar versões diferentes de binários para o seu ambiente (por exemplo testnet e mainnet).

Instruções detalhadas de instalação para `suiup` você encontra no [aqui](https://github.com/MystenLabs/suiup).

Após instalar o `suiup`, para instalar Sui, rode o seguinte comando:

```bash
suiup install sui
```

### Baixando o Binário

Você pode baixar a última versão do binário Sui através da [página de releases](https://github.com/MystenLabs/sui/releases). O binário esta disponível para macOS, Linux and Windows. Para fins educacionais ou desenvolvimento, recomendamos utilizar a versão mainnet.

### Instalação utilizando Homebrew (macOS)

Você pode instalar Sui utilizando o gerenciador de pacotes Homebrew.

```bash
brew install sui
```

### Instalação utilizando Chocolatey (Windows)

Você pode instalar Sui utilizando o gerenciador de pacotes do Windows Chocolatery.

```bash
choco install sui
```

### Build utilizando Cargo (macOS, Linux)

Você pode instalar e fazer build Sui localmente utilizando o gerenciador de pacotes Cargo (necessário possuir Rust instalado)

```bash
cargo install --git https://github.com/MystenLabs/sui.git sui --branch mainnet
```

Dependendo do ambiente desejado, altere o target branch para `testnet` ou `devnet`.

Valide que você possui a versão mais recente do Rust instalada com o comando abaixo:

```bash
rustup update stable
```

### Valide sua instalação

Verifique se os binários foram instalados com sucesso:

```bash
sui --version
```

Se tudo deu certo até aqui, você verá o número da versão no seu terminal.

### Solução de problemas

Para diagnosticar o processo de instalação, utilize como referência o [Guia de instalação Sui](https://docs.sui.io/build/install).

## Utilizando imagem Docker com os Binários Sui Pré-instalados

1. [Instalando Docker](https://docs.docker.com/get-docker/)

2. Obtenha a imagem docker oficial da Sui

   `docker pull mysten/sui-tools:devnet`

3. Inicialize e acesse o terminal do container Docker:

   `docker run --name suidevcontainer -itd mysten/sui-tools:devnet`

   `docker exec -it suidevcontainer bash`

_💡Nota: Caso a imagem Docker acima não seja compatível com a arquitetura do seu processador, você pode optar por uma imagem Docker que contenha o [Rust](https://hub.docker.com/_/rust) de acordo com a arquitetura do seu processador. E então, instale os binários da Sui e todos os pré-requisitos mencionados acima.\_

## (Opcional) Configure o plugin Move Analyzer para VS Code

1. Instale o [plugin Move Analyzer](https://marketplace.visualstudio.com/items?itemName=move.move-analyzer) através VS Marketplace

2. Adicione a compatibilidade para o estilo de endereços de carteira da Sui:

   `cargo install --git https://github.com/move-language/move move-analyzer --features "address20"`

## Comandos básicos para o terminal Sui

[Referências](https://docs.sui.io/build/cli-client)

### Iniciando

- Digite `Y` para `do you want to connect to a Sui Full node server?` e pressione `Enter` para obter a instalação padrão de um full node Sui Devnet
- Digite `0` para selecionar o esquema de chaves [`ed25519`](https://ed25519.cr.yp.to/)

### Gerenciando Redes

- Alternando redes: `sui client switch --env [localnet|devnet]`
- Redes disponíveis:
  - localnet: http://0.0.0.0:9000
  - devnet: https://fullnode.devnet.sui.io:443
- Listar redes configuradas: `sui client envs`
- Adicionar uma nova rede: `sui client new-env --alias <ALIAS> --rpc <RPC>`
  - Adicionando testnet: `sui client new-env --alias testnet --rpc https://fullnode.testnet.sui.io:443`

### Verificando endereçõs ativos e objetos de Gas

- Verificando endereços disponíveis: `sui client addresses`
- Verificando endereços ativos: `sui client active-address`
- Listar todos os objetos de gas: `sui client gas`

## Obtendo Sui Tokens para Devnet ou Testnet

1. [Entre no Sui Discord](https://discord.gg/sui)
2. Conclua os passos de verificação da sua conta
3. Para tokens Devnet entre no canal [`#devnet-faucet`](https://discord.com/channels/916379725201563759/971488439931392130) e para tokens Testnet entre no canal [`#testnet-faucet`](https://discord.com/channels/916379725201563759/1037811694564560966)
4. Digite `!faucet <ENDEREÇO DA SUA CARTEIRA>`
