# Console User Registry in Java · CRUD de Usuários em Console

![Java](https://img.shields.io/badge/Java-23-blue.svg) ![Maven](https://img.shields.io/badge/Maven-red.svg)

[English](#english) · [Português](#português)

## English

Console application in plain Java to manage a user registry. Data is kept in memory in matrices and saved to a local text file (`bancoDeDados.txt`).

### Features

- Add one or more users (name, phone, email).
- List all users in a formatted table.
- Update a user by ID.
- Delete a user by ID.
- Data is saved to and loaded from `bancoDeDados.txt`, so nothing is lost between runs.

### Tech stack

Java 23 with only the standard library (`java.io`, `java.util`). Maven for the build.

### Running

Requirements: JDK 23+ and Maven.

```bash
git clone https://github.com/vmordachini/cadastro-usuarios-procedural.git
cd cadastro-usuarios-procedural
mvn package
java -jar target/CadastroDeUsuario-1.0-SNAPSHOT.jar
```

You can also run `CadastroDeUsuario.java` straight from your IDE. The menu opens in the console, and `bancoDeDados.txt` is created in your user's home folder.

## Português

Aplicação de console em Java puro para gerenciar um cadastro de usuários. Os dados ficam em memória em matrizes e são salvos em um arquivo de texto local (`bancoDeDados.txt`).

### Funcionalidades

- Cadastrar um ou mais usuários (nome, telefone, e-mail).
- Listar todos os usuários em uma tabela formatada.
- Atualizar um usuário pelo ID.
- Excluir um usuário pelo ID.
- Os dados são salvos e carregados do `bancoDeDados.txt`, então nada se perde entre execuções.

### Tecnologias

Java 23 só com a biblioteca padrão (`java.io`, `java.util`). Maven para o build.

### Como rodar

Pré-requisitos: JDK 23+ e Maven.

```bash
git clone https://github.com/vmordachini/cadastro-usuarios-procedural.git
cd cadastro-usuarios-procedural
mvn package
java -jar target/CadastroDeUsuario-1.0-SNAPSHOT.jar
```

Também dá para rodar `CadastroDeUsuario.java` direto pela IDE. O menu abre no console e o `bancoDeDados.txt` é criado na pasta do seu usuário.
