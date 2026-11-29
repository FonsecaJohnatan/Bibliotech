# BiblioTech

Sistema de Gerenciamento de Biblioteca Comunitária — MVC com Thymeleaf e API REST em Java com Spring Boot e Spring Data JPA.

## Integrantes

- Iago Henrique Pinto Bogler
- Guilherme Franciel Meiring
- Johnatan Vargas da Fonseca

## Tecnologias

- Java 17+
- Spring Boot 3.3 (Web, Data JPA, Validation)
- Hibernate / JPA
- H2 (desenvolvimento e testes) e PostgreSQL (produção)
- Lombok
- JUnit 5 + AssertJ
- Maven

## Estrutura

```
bibliotech/
├── docs/
│   └── DiagramaClasse.md      diagrama de classes em Mermaid
├── .env.example               exemplo de configuração do administrador inicial
├── pom.xml
└── src/
    ├── main/
    │   ├── java/br/edu/bibliotech/
    │   │   ├── BibliotechApplication.java
    │   │   ├── api/           endpoints REST e tratamento de erros JSON
    │   │   ├── config/        configuração do administrador inicial
    │   │   ├── controller/    controllers das páginas MVC
    │   │   ├── dto/           dados de entrada e saída
    │   │   ├── model/         entidades JPA e enums
    │   │   ├── repository/    repositórios Spring Data JPA
    │   │   └── service/       regras de negócio compartilhadas
    │   └── resources/
    │       ├── static/
    │       │   ├── css/       estilos das páginas
    │       │   ├── img/icones/ ícones do menu em PNG
    │       │   └── js/        interações das telas
    │       ├── templates/     páginas Thymeleaf e pastas de cada entidade
    │       ├── messages.properties
    │       └── application.properties
    └── test/java/br/edu/bibliotech/
        ├── api/               testes dos endpoints REST
        ├── repository/        testes de persistência
        └── service/           testes das regras de negócio
```

## Diagrama de classes

O [diagrama de classes](docs/DiagramaClasse.md) apresenta as entidades, os enums e seus relacionamentos em Mermaid.

## Entidades (6)

| Entidade     | Relacionamentos                                              |
|--------------|--------------------------------------------------------------|
| `Categoria`  | 1:N com `Livro`                                              |
| `Autor`      | N:M com `Livro` (tabela `livro_autor`)                       |
| `Livro`      | N:1 com `Categoria`, N:M com `Autor`, 1:N com `Exemplar`     |
| `Exemplar`   | N:1 com `Livro`, 1:N com `Emprestimo`                        |
| `Usuario`    | 1:N com `Emprestimo`                                         |
| `Emprestimo` | N:1 com `Exemplar`, N:1 com `Usuario`                        |

Enums: `Perfil` (ADMIN, BIBLIOTECARIO, LEITOR) e `StatusExemplar` (DISPONIVEL, EMPRESTADO, INDISPONIVEL).

## Como executar

```bash
# executar os testes
mvn test

# subir a aplicação
mvn spring-boot:run
```

Com a aplicação no ar, o console do H2 fica em <http://localhost:8080/h2-console>
(JDBC URL: `jdbc:h2:mem:bibliotech`, usuário `sa`, senha em branco).

Para criar o primeiro administrador, copie `.env.example` para `.env` na raiz
do projeto e preencha `BIBLIOTECH_ADMIN_EMAIL` e `BIBLIOTECH_ADMIN_SENHA`.

Para usar PostgreSQL, ajuste as propriedades indicadas em `src/main/resources/application.properties`.


## Swagger

Com a aplicação iniciada, abra <http://localhost:8080/swagger-ui.html> para
consultar e testar a API REST.

A especificação OpenAPI está disponível em <http://localhost:8080/v3/api-docs>.
