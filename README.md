

# API Java Spring Boot

Este projeto é uma API REST desenvolvida em Java com Spring Boot. Ela permite o cadastro de usuários, autenticação via JWT e proteção de endpoints, servindo como base para sistemas que precisam de controle de acesso seguro. Ideal para aplicações web, mobile ou integração entre sistemas.

## Status do Projeto
✔️ Estrutura Spring Boot criada
✔️ Conexão com banco H2 (JPA/Hibernate)
✔️ Autenticação JWT com Spring Security
✔️ CRUD de usuários (endpoint de criação)
✔️ Teste unitário básico funcionando

## Como rodar
1. Certifique-se de ter Java 17+ e Maven instalados.
2. No diretório `api`, execute:
	```bash
	mvn spring-boot:run
	```


## Endpoints da API

### Criar Usuário
`POST /api/usuarios`

**Request Body:**
```json
{
	"username": "usuario1",
	"password": "senha123"
}
```
**Resposta:**
```json
{
	"id": 1,
	"username": "usuario1",
	"password": "$2a$10$..."
}
```

---

### Login (Autenticação)
`POST /api/auth/login`

**Request Body:**
```json
{
	"username": "usuario1",
	"password": "senha123"
}
```
**Resposta:**
```json
{
	"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6..."
}
```

---

### Como acessar endpoints protegidos
Após o login, use o token JWT retornado no header das requisições:
```
Authorization: Bearer <token>
```
Assim, apenas usuários autenticados conseguem acessar recursos protegidos.

## Banco de Dados
Por padrão, usa H2 em memória. Configuração em `src/main/resources/application.properties`.

## Testes
Execute:
```
mvn test
```
# java-auth-rest-api
