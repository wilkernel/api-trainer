# Trainer API

API REST para gestão de alunos e agendamentos de treino, com autenticação JWT.

**Stack:** Java 17 · Spring Boot 3 · Spring Security · PostgreSQL · OpenAPI

## Funcionalidades

- Cadastro e login de usuários com senha em BCrypt e token JWT
- CRUD de alunos
- Agendamentos com consulta por período e status (`AGENDADO`, `REALIZADO`, `CANCELADO`)
- Erros padronizados por um `GlobalExceptionHandler`
- Documentação interativa em Swagger UI

## Executar

Pré-requisitos: Java 17 e PostgreSQL.

```bash
createdb -U postgres dbtrainer

export JWT_SECRET="$(openssl rand -base64 64)"
export DB_PASSWORD="sua-senha"

./mvnw spring-boot:run
```

A API sobe em `http://localhost:8081`. Swagger UI: `http://localhost:8081/swagger-ui.html`.

| Variável | Uso | Padrão |
|---|---|---|
| `JWT_SECRET` | Chave HMAC dos tokens (obrigatória) | — |
| `DB_URL` | URL JDBC do PostgreSQL | `jdbc:postgresql://localhost:5432/dbtrainer` |
| `DB_USERNAME` / `DB_PASSWORD` | Credenciais do banco | `postgres` / `postgres` |

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/auth/register` | Cria usuário |
| `POST` | `/api/auth/login` | Retorna o token JWT |
| `GET` `POST` | `/api/alunos` | Lista e cria alunos |
| `GET` `PUT` `DELETE` | `/api/alunos/{id}` | Consulta, atualiza e remove aluno |
| `GET` | `/agendamentos?start=&end=` | Agendamentos no período |
| `POST` | `/agendamentos` | Cria agendamento |
| `PUT` `DELETE` | `/agendamentos/{id}` | Atualiza e remove agendamento |

Rotas fora de `/api/auth` exigem o cabeçalho `Authorization: Bearer <token>`.

## Estrutura

```
src/main/java/br/com/trainer/api
├── controller   # contratos HTTP
├── service      # regras de negócio
├── repository   # Spring Data JPA
├── entity, dto  # modelo de dados e objetos de transferência
├── security     # filtro e provedor JWT
└── exception    # tratamento global de erros
```
