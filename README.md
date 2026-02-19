# Biblioteca API

REST API para gerenciamento de uma biblioteca — cadastro de livros, usuários e controle de empréstimos.

## Tecnologias

| Tecnologia        | Versão |
|-------------------|--------|
| Java              | 21     |
| Spring Boot       | 3      |
| MySQL             | 8      |
| Docker Compose    | —      |
| Lombok            | —      |

## Endpoints

### Livros — `/livros`

| Método | Rota          | Descrição                  |
|--------|---------------|----------------------------|
| GET    | `/livros`     | Lista todos os livros      |
| GET    | `/livros/{id}`| Busca livro por ID         |
| POST   | `/livros`     | Cadastra um novo livro     |
| PUT    | `/livros/{id}`| Atualiza um livro          |
| DELETE | `/livros/{id}`| Remove um livro            |

### Usuários — `/usuarios`

| Método | Rota             | Descrição                    |
|--------|------------------|------------------------------|
| GET    | `/usuarios`      | Lista todos os usuários      |
| GET    | `/usuarios/{id}` | Busca usuário por ID         |
| POST   | `/usuarios`      | Cadastra um novo usuário     |
| PUT    | `/usuarios/{id}` | Atualiza um usuário          |
| DELETE | `/usuarios/{id}` | Remove um usuário            |

### Empréstimos — `/emprestimos`

| Método | Rota                               | Descrição                              |
|--------|------------------------------------|----------------------------------------|
| GET    | `/emprestimos`                     | Lista todos os empréstimos             |
| GET    | `/emprestimos/{id}`                | Busca empréstimo por ID                |
| GET    | `/emprestimos/usuario/{usuarioId}` | Lista empréstimos de um usuário        |
| POST   | `/emprestimos`                     | Registra um novo empréstimo            |
| PUT    | `/emprestimos/{id}`                | Atualiza dados do empréstimo           |
| PUT    | `/emprestimos/{id}/devolucao`      | Registra a devolução do livro          |
| DELETE | `/emprestimos/{id}`                | Remove um empréstimo                   |

## Como executar

**Pré-requisito:** Docker instalado.

```bash
docker compose up
```

A API estará disponível em `http://localhost:8080`.
