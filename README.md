# Products API (Spring Boot) — CRUD + JPA + HATEOAS

Projeto em **Java + Spring Boot** com uma API REST para **CRUD de produtos**, persistindo dados via **Spring Data JPA** e retornando links HATEOAS nos recursos.

---

## ✅ O que este serviço faz

A API expõe endpoints para:

- **Criar produto** (`POST /products`)
- **Listar produtos** (`GET /products`)
- **Buscar produto por ID** (`GET /products/{id}`)
- **Atualizar produto** (`PUT /products/{id}`)
- **Remover produto** (`DELETE /products/{id}`)

Os produtos são persistidos na tabela `TB_PRODUCTS` e usam **UUID** como identificador (`idProduct`).

---

## 🧱 Tecnologias

- Java + Spring Boot
- Spring Web (REST)
- Spring Data JPA
- Bean Validation (Jakarta Validation)
- Spring HATEOAS
- Banco SQL (depende da sua configuração: Postgres, MySQL, H2, etc.)

---

## 📦 Estrutura (resumo)

- `SpringbootApplication` → start da aplicação
- `ProductController` → endpoints REST
- `ProductModel` → entidade JPA (`TB_PRODUCTS`) + HATEOAS
- `ProductRepository` → JPA repository
- `ProductRecordDto` → DTO de entrada (`name`, `value`)

---

## ⚙️ Pré-requisitos

- Java (a versão do seu projeto)
- Maven
- Um banco SQL configurado no `application.properties`

---

## 🔧 Configuração (application.properties)

Configure seu datasource (exemplo PostgreSQL):

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/seu_banco
spring.datasource.username=postgres
spring.datasource.password=1234

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
ddl-auto=update cria/atualiza automaticamente a tabela TB_PRODUCTS.
---## 🚀 Rodando a aplicação
1. Clone o repositório
2. Configure o banco de dados
3. Execute `mvn spring-boot:run` ou rode a classe `Springboot
Application` no IDE
4. Acesse os endpoints via Postman ou curl (ex: `http://localhost:8080/products`)
5. Teste as operações CRUD e veja os links HATEOAS nos retornos
6. Pronto! Sua API de produtos está funcionando!
