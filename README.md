# Gerenciador de Serviços

Aplicação desktop em JavaFX para gerenciar clientes, orçamentos e informações financeiras de uma empresa de serviços, com persistência em banco de dados MySQL.

## Funcionalidades

- **Login e autenticação** de acesso à aplicação.
- **Cadastro de clientes**, com nome, CPF/CNPJ, endereço, número, bairro, cidade, CEP, tipo de imóvel, telefone e observações — incluindo criação, consulta, atualização e exclusão de registros.
- **Orçamentos**, associando cliente, data, serviço/material, valor e observações.
- **Tela financeira** para acompanhamento das informações do negócio.
- **Persistência em MySQL**, por meio de classes DAO (`clienteDao` e `orcamentoDao`).

## Tecnologias

- Java 23
- JavaFX 25 (Controls e FXML)
- Maven (com Maven Wrapper)
- MySQL Connector/J 9.6.0
- JUnit 5.12.1 (dependência de testes)

## Estrutura do projeto

O código da aplicação fica na pasta `gerenciador/`:

```text
gerenciador/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/main/
    ├── java/org/jrc/gerenciador/
    │   ├── Database/       # Conexão com o MySQL e classes DAO
    │   ├── Models/         # Modelos de cliente e orçamento
    │   ├── *Controller.java
    │   └── HelloApplication.java
    └── resources/org/jrc/gerenciador/
        └── *-view.fxml     # Telas da aplicação
```

## Pré-requisitos

- JDK 23 instalado
- Servidor MySQL acessível, com o banco de dados criado

## Configuração do banco de dados

A conexão com o MySQL é feita pela classe `Database/connection.java`. Antes de executar, ajuste nela os dados de conexão (endereço, banco, usuário e senha) para o seu ambiente local.

> Não versione credenciais reais no repositório.

## Como executar

Na pasta do projeto:

```bash
cd gerenciador
./mvnw clean javafx:run
```

No Windows:

```bat
cd gerenciador
mvnw.cmd clean javafx:run
```

## Licença

Este repositório ainda não define uma licença.
