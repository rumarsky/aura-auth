# aura-auth

Сервис аутентификации и авторизации на `Spring Boot`, `JWT`, `PostgreSQL` и `Liquibase`.

Проект собран как multi-module Maven repository и разделен на API-контракты, общий auth-код, Spring Boot starter и исполняемый сервис.

## Модули

- `aura-auth-api` - REST API интерфейсы и DTO.
- `aura-auth-common` - общая JWT-логика, парсинг токенов, валидаторы, фабрика auth-ошибок.
- `aura-auth-starter` - автоконфигурация Spring Security, JWT filter, CORS, обработчики auth-ошибок.
- `aura-auth-service` - исполняемое приложение, JPA-сущности, репозитории, бизнес-логика, Liquibase-миграции.

## Стек

- Java 21
- Spring Boot 3.3.10
- Spring Security
- Spring Data JPA
- Springdoc OpenAPI
- PostgreSQL
- Liquibase
- JJWT
- Maven

## API

Основные endpoints:

- `POST /login` - аутентификация пользователя.
- `POST /register` - регистрация пользователя.
- `POST /refresh` - обновление пары access/refresh JWT.
- `POST /logout` - завершение текущей сессии по access token.
- `POST /logout/all` - завершение всех активных сессий пользователя.

Swagger доступен по `swagger-ui` после запуска приложения.

## Конфигурация

Основные переменные окружения:

- `JWT_PRIVATE_KEY` - приватный ключ для подписи JWT.
- `JWT_PUBLIC_KEY` - публичный ключ для верификации JWT.
- `ACCESS_TOKEN_EXPIRATION_SECONDS` - TTL access token, по умолчанию `300`.
- `REFRESH_TOKEN_EXPIRATION_SECONDS` - TTL refresh token, по умолчанию `604800`.
- `JWT_ISSUER` - issuer токенов, по умолчанию `aura-auth`.
- `JWT_DEFAULT_USER_ROLE` - роль по умолчанию при регистрации, по умолчанию `ROLE_USER`.
- `CORS_ALLOWED_ORIGINS` - список разрешенных origins.
- `DB_URL` - JDBC URL базы данных.
- `DB_NAME` - имя базы данных в дефолтном JDBC URL.
- `DB_USER` - пользователь базы данных.
- `DB_PASS` - пароль базы данных.
- `SERVER_PORT` - HTTP-порт сервиса.

Основной runtime-конфиг расположен в [aura-auth-service/src/main/resources/application.properties](/Users/glebmlakir/IdeaProjects/aura-auth/aura-auth-service/src/main/resources/application.properties).

## Ошибки

Проект использует `aura-exception-starter` для унифицированного ответа в формате `ProblemDetail`.

Пример auth-ошибки:

```json
{
  "type": "about:blank",
  "title": "Invalid credentials",
  "status": 401,
  "detail": "Неверный логин или пароль",
  "instance": "/login",
  "timestamp": "2026-03-25T10:04:40.703537Z"
}
```

Для неожиданных ошибок starter добавляет `errorId`.

## Локальный запуск

Нужно подготовить:

- Java 21
- Maven
- PostgreSQL
- JWT key pair

Пример запуска:

```bash
mvn clean verify
mvn -pl aura-auth-service spring-boot:run
```

Или через Docker Compose, если окружение проекта настроено под локальный контейнерный запуск:

```bash
docker compose up --build
```

## База данных

Liquibase changelog находится в `aura-auth-service/src/main/resources/db/changelog.yaml`.

Миграции создают:

- схему `aura_auth`
- таблицы пользователей
- таблицы ролей
- таблицу credentials
- таблицу token sessions

## Тесты

В проекте есть unit-тесты для auth service и обработки auth-ошибок.

Запуск тестов:

```bash
mvn test
```
