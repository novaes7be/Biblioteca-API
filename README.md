# Biblioteca API

API REST de uma biblioteca para praticar Spring Boot, JPA e Spring Security com JWT.

## Stack

Java 17, Spring Boot, Spring Data JPA, Spring Security, JWT, PostgreSQL, Docker.

## Rodar

```bash
docker compose up -d
export JWT_SECRET=$(openssl rand -base64 32)
./mvnw spring-boot:run
```

Se a porta 5432 já estiver em uso, ajuste o `docker-compose.yml` e a variável `DB_URL`.

## Endpoints

| Método | Rota | Acesso |
|---|---|---|
| POST | `/auth/register` | público |
| POST | `/auth/login` | público |
| POST | `/loans/create` | autenticado |
| POST | `/loans/{id}/return` | autenticado |
| POST | `/admin/book/create` | ADMIN |
| GET | `/admin/book/list` | ADMIN |
| GET | `/admin/book/{id}` | ADMIN |

## Testes

Usam H2 em memória, sem precisar de banco.

```bash
./mvnw verify
```
