# ApiAgenda

Microsserviço REST para gerenciamento de agendamentos, desenvolvido com **Java 21** e **Spring Boot**, como parte de uma aplicação baseada em microsserviços.

O projeto foi desenvolvido durante a formação Full Stack e integra o ecossistema **WebAgenda**, juntamente com o frontend Angular/TypeScript e o microsserviço de autenticação.

## 🚀 Tecnologias

* Java 21
* Spring Boot 3.5.4
* Spring Web
* PostgreSQL 16
* JWT
* Lombok
* OpenAPI / Swagger
* Maven
* Docker
* Docker Compose
* JUnit / Spring Boot Test

## 🏗️ Arquitetura

O `ApiAgenda` atua como o microsserviço responsável pelas funcionalidades relacionadas aos agendamentos.

```text
                     WebAgenda
                         │
                         ▼
                Angular + TypeScript
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
        ApiAgenda            ApiAutenticacao
      Java + Spring Boot     Java + Spring Boot
              │
              ▼
         PostgreSQL 16
```

## 📁 Estrutura do projeto

```text
src/main/java/br/com/cotiinformatica
│
├── configurations
├── controllers
├── dtos
├── entities
├── enums
├── factories
├── filters
├── repositories
├── sql
└── AgendaApiApplication.java
```

A organização separa diferentes responsabilidades da aplicação, incluindo controladores REST, DTOs, entidades, repositórios, filtros, configurações e componentes auxiliares.

## 🔐 Autenticação

O projeto utiliza **JWT (JSON Web Token)** para trabalhar com autenticação entre os componentes da aplicação.

A implementação utiliza a biblioteca **JJWT** para criação e validação dos tokens.

## 🗄️ Banco de dados

O projeto utiliza **PostgreSQL 16** como banco de dados.

Durante a execução com Docker, o PostgreSQL é executado em um container separado e utiliza um volume para persistência dos dados.

```text
ApiAgenda
    │
    │ Docker Network
    ▼
PostgreSQL 16
    │
    └── Volume persistente
```

## 🐳 Docker

A aplicação possui configuração para execução utilizando **Docker e Docker Compose**.

O ambiente é composto por:

* Container da API
* Container PostgreSQL
* Rede Docker dedicada
* Volume para persistência do banco

### Containers

| Container              | Tecnologia         | Porta |
| ---------------------- | ------------------ | ----: |
| `springboot-agendaapi` | Java / Spring Boot |  8081 |
| `agenda_postgres`      | PostgreSQL 16      |  5432 |

## ▶️ Como executar

### Pré-requisitos

* Java 21
* Docker
* Docker Compose

### Executando com Docker Compose

Clone o repositório:

```bash
git clone https://github.com/Michel-Gomes/ApiAgenda.git
```

Entre no diretório:

```bash
cd ApiAgenda
```

Execute:

```bash
docker compose up --build
```

A API será executada na porta:

```text
http://localhost:8081
```

## 📚 Documentação da API

A API utiliza **OpenAPI/Swagger** para documentação dos endpoints.

Após iniciar a aplicação, a documentação pode ser acessada através da interface disponibilizada pelo SpringDoc.

## 🧪 Testes

O projeto possui configuração para testes utilizando **Spring Boot Test**.

Para executar os testes:

```bash
./mvnw test
```

No Windows:

```bash
mvnw.cmd test
```

## 🔗 Projeto relacionado

O `ApiAgenda` faz parte do projeto **WebAgenda**, composto por diferentes aplicações e microsserviços:

* **ApiAgenda** — gerenciamento de agendamentos
* **ApiAutenticacao** — autenticação
* **WebAgenda** — frontend desenvolvido com Angular e TypeScript

## 🎯 Objetivo do projeto

Projeto desenvolvido durante a formação Full Stack com o objetivo de praticar:

* Desenvolvimento de APIs REST
* Arquitetura baseada em microsserviços
* Desenvolvimento backend com Java e Spring Boot
* Integração com PostgreSQL
* Autenticação utilizando JWT
* Documentação de APIs
* Containerização com Docker
* Organização e separação de responsabilidades

## 👨‍💻 Autor

**Michel Gomes**

[GitHub](https://github.com/Michel-Gomes)
