# java-spring-template

Template de projeto Spring Boot para a NullPointer-Lab Software Factory.

## Stack

- Java 21
- Spring Boot 3.x
- Gradle
- JUnit 5 + Mockito
- Jacoco (cobertura mínima 80%)
- Docker
- GitHub Actions CI/CD

## Como usar

Este é um repositório template. Para criar um novo projeto a partir dele:

```bash
gh repo create NullPointer-Lab/<nome-do-projeto> \
  --template NullPointer-Lab/java-spring-template \
  --private
```

## GitFlow

| Branch | Propósito |
|---|---|
| `main` | Produção — apenas via PR aprovado |
| `develop` | Integração contínua |
| `feature/<nome>` | Desenvolvimento de features |
| `release/<versão>` | Preparação de release |
| `hotfix/<nome>` | Correções urgentes em produção |

## CI/CD

O pipeline é acionado em push para `feature/**` e `develop`:

1. Build + Testes (JUnit 5)
2. Jacoco — falha se cobertura < 80%
3. Docker build + push Docker Hub (apenas em `develop` e `release/**`)

## Secrets necessários (nível de organização)

| Secret | Descrição |
|---|---|
| `DOCKERHUB_USERNAME` | Usuário do Docker Hub |
| `DOCKERHUB_TOKEN` | Access token do Docker Hub |

## Estrutura

```
src/
  main/java/com/nullpointerlab/<projeto>/
    Application.java
  main/resources/
    application.yml
  test/java/com/nullpointerlab/<projeto>/
.github/workflows/
  ci.yml
Dockerfile
build.gradle
```
