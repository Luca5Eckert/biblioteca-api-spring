# Biblioteca API

REST API para gerenciamento de uma biblioteca, desenvolvida com Spring Boot e MySQL.

## Tecnologias

- Java 21
- Spring Boot 3
- MySQL 8
- Docker / Docker Compose
- Lombok

## Recursos

| Recurso      | Endpoint          |
|--------------|-------------------|
| Livros       | `/livros`         |
| Usuários     | `/usuarios`       |
| Empréstimos  | `/emprestimos`    |

Todos os recursos suportam as operações básicas: **GET**, **POST**, **PUT** e **DELETE**.

## Como executar

**Pré-requisito:** Docker instalado.

```bash
docker compose up
```

A API estará disponível em `http://localhost:8080`.
