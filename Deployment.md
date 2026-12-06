# Deployment

There is no CI workflow or hosting config in the repository (`.github/` holds only `FUNDING.yml`). The stack runs locally with Docker Compose; it is shown in a [video demo on YouTube](https://youtu.be/ooIoa_PGRzk).

## Docker Compose

[`docker-compose.yml`](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/docker-compose.yml) at the repository root (a copy with adjusted build paths is in `.tools/docker/`):

| Service | Image / build | Host port | Notes |
| --- | --- | --- | --- |
| `movievault-db` | mariadb:11 | 3307 | health check gates the backend start |
| `movievault-backend` | `backend/Dockerfile`: Maven 3.9 + Temurin 21 build, `eclipse-temurin:21-jre` runtime | 8080 | `mvn package -DskipTests`, creates `uploads/avatars` |
| `movievault-frontend` | `frontend/Dockerfile`: Node 20 build, `nginx:alpine` runtime | 80 | proxies `/api/` and `/avatars/` to the backend |

## Configuration

Spring Boot reads `application.properties` and lets environment variables override any key (relaxed binding, for example `JWT_SECRET` for `jwt.secret`).

| Variable / property | Purpose |
| --- | --- |
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | Database connection (set in compose) |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | Schema handling; `update` in compose and properties |
| `APP_DB_SEED` / `app.db.seed` | Seed demo data on start (`true` in compose, `false` in properties) |
| `jwt.secret`, `jwt.expirationTime` | JWT signing key and lifetime (86400000 ms = 24 h) |
| `mail.from`, `spring.mail.host`, `spring.mail.port`, `spring.mail.username`, `spring.mail.password` | SMTP for password reset e-mails |
| `MARIADB_ROOT_PASSWORD`, `MARIADB_DATABASE` | MariaDB container setup |

Actuator exposes only `/actuator/health` (with probes and details).

For any public deployment, override `jwt.secret`, the database password and the mail credentials through environment variables instead of using the values in `application.properties` and the compose file.
