# Estrutura de Projeto Sui

## Módulos e Pacotes Sui

- Um módulo Sui é um conjunto de funções e tipos que o desenvolvedor publica em um endereço específico, empacotados todos juntos

- A biblioteca padrão da Sui é publicada com endereço `0x2`, já os módulos publicados pelo usuário recebem um endereço randomico da Sui Move VM

- O módulo começa com a palavra `module` e na sequência o nome do módulo e entre chaves está o conteúdo do módulo:

  ```move
  module hello_world::hello_world;
  // conteúdo do módulo
  ```

- Módulos uma vez publicados tornam-se objetos Sui imutáveis. Um objeto imutável é um objeto que não pode sofrer alterações, ser transferido ou apagado. Devido a imutabilidade, o objeto não pertence a ninguém, mas pode ser utilizado por todos.

- Um paocte Move é um conjunto de módulos com um arquivo de manifesto Move.toml

## Inicializando um Pacote Sui Move

Para começar um pacote base da Sui, utilize a Sui CLI com o seguinte comando:

`sui move new <PACKAGE NAME>`

Para o exemplo que faremos agora, começaremos com um pacote Hello World:

`sui move new hello_world`

Isso criará para você:

- Projeto `hello_world`
- Arquivo de manifesto `Move.toml` contendo todos os metadados do seu pacote
- Uma sub-pasta `sources/` contendo o código fonte dos Smart Contracts em Sui Move
- Uma sub-pasta `tests/` contendo testes para o pacote criado. Todo código dentro desta sub-pasta não serão publicados on-chain e ficam disponíveis somente para testes durante o desenvolvimento

### Estrutura do Manifesto `Move.toml`

`Move.toml` é o arquivo de manifesto para um pacote e é gerado automaticamente na pasta principal do projeto.

O arquivo `Move.toml` contém algumas seções:

- `[package]` Características do pacote como nome (utilizado na importação do pacote), versão (para gestão de entregas) e edição (qual a versão da linguagem Move, atualmente 2024)
- `[dependencies]` Aqui você verá as dependências específicas do projeto. Cada dependência pode ser um repositório git ou uma pasta local. Pacotes também importam endereços das dependências
- `[dev-dependencies]` Seção utilizada para sobrescrever dependências em tempo de desenvolvimento e testes. Por exemplo, você pode adicionar dependências customizadas dentro da seção [dev-dependencies]
- `[addresses]` É possível adicionar um apelido para um endereço e isto pode ser utilizado como uma forma mais prática de referenciar endereços
- `[dev-addresses]` Permite sobrescrever apelidos de endereços somente para modos de desenvolvimento e testes. Não é possível adicionar novos apelidos, você pode somente sobrescrever apelidos existentes.

#### Exemplo do arquivo `Move.toml`

Este é um arquivo `Move.toml` gerado através do Sui CLI com o pacote de nome `hello_world`:

```toml
[package]
name = "hello_world"
edition = "2024.beta" # edition = "legacy" para utilizar a versão Move (pre-2024)
# license = ""           # e.g., "MIT", "GPL", "Apache 2.0"
# authors = ["..."]      # e.g., ["Joe Smith (joesmith@noemail.com)", "John Snow (johnsnow@noemail.com)"]

[dependencies]
# Para importar um repositório remoto, utilize `{ git = "...", subdir = "...", rev = "..." }`.
# Revisão pode ser uma branch, uma tag ou um commit hash.
# MyRemotePackage = { git = "https://some.remote/host.git", subdir = "remote/path", rev = "main" }

# Para dependências locais utilize `local = path`. Onde path é o caminho relativo para o pacote
# Local = { local = "../path/to" }

# Para resolver um conflito de versão e forçar uma versão específica para uma dependência
# soberscreva utilizando `override = true`
# Override = { local = "../conflicting/version", override = true }

[addresses]
hello_world = "0x0"

# Apelidos para Endereços podem ser acessados no Move com `@name`. Eles também são exportados:
# por exemplo, `std = "0x1"` é exportado pela Biblioteca Padrão.
# alice = "0xA11CE"

[dev-dependencies]
# Nesta seção você pode sobrescrever dependências para os modos de `--test` e
# `--dev`. Você pode colocar aqui dependências somente para testes.
# Local = { local = "../path/to/dev-build" }

[dev-addresses]
# Aqui você pode sobrescrever endereços referenciados por apelidos para os modos de `--test`
# e `--dev`.
# alice = "0xB0B"
```

## Dependências

A seção `[dependencies]` é utilizada para listar as dependências do projeto. Cada dependência possui uma chave e valor, onde a chave é o nome da dependência e o valor é a especificação da dependência, podendo ser a URL do repositório git ou o caminho para o diretório local.

```toml
# repositório git
Example = { git = "https://github.com/example/example.git", subdir = "path/to/package", rev = "framework/testnet" }

# diretório local
MyPackage = { local = "../my-package" }
```

Pacotes importam também endereços de outros pacotes. Por exemplo, uma dependência Sui adiciona os endereços `std` e `sui` ao projeto. Desta forma podem ser utilizados dentro do código como um apelido para o endereço.

A partir da versão 1.45 do Sui CLI, os pacotes Sui (`std`, `sui`, `system`, `bridge` e `deepbook`) serão depdendências adicionadas automaticamente se nenhuma delas for explicitamente lisada.

### Resolvendo conflitos de versão com a função Override

Em determinados momentos, dependências que apontam para o mesmo pacote podem apresentar conflito de versões. Por exemplo, se você tem duas dependências com diferentes versões do pacote Example, você pode sobrescrever a dependência na seção `[dependencies]`. Para fazer isto, adicione o campo `override` na dependência e observe que a dependência utilizada será a  relacionada em `[dependencies]`.

```toml
[dependencies]
Example = { override = true, git = "https://github.com/example/example.git", subdir = "crates/sui-framework/packages/sui-framework", rev = "framework/testnet" }
```

## Módulo Sui e Nome de Pacote

- A convenção de nomes para pacotes e módulos Sui Move utilizam snaka case, por exemplo, isto_eh_snake_case.

- Módulos Sui utilizam o separador do Rust `::` para separar o nome do pacote e o nome do módulo, exemplos:

  1. `modulo_um::hello_world` - módulo `hello_world` dentro do pacote `modulo_um`
  2. `capy::capy` - módulo `capy` dentro do pacote `capy`

- Para mais informações sobre a convenção de nomes da linguagem Move, por favor verifique no Move book através do [the style section](https://move-language.github.io/move/coding-conventions.html#naming)