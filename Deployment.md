# Deployment

## The public demo

[movievault.dawidolko.pl](https://movievault.dawidolko.pl) runs from the folder [`deploy/`](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/tree/main/deploy): one container of at most 384 MB with nginx, the built pages and the API. The database is H2 in the memory of the API (Spring profile `demo`), so there is no database server and nothing to back up. The API starts again every night at 02:00 UTC, and the sample data with it. `release.sh` builds a commit, starts it, checks two pages and goes back when they do not answer. The steps are in [`deploy/README.md`](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/deploy/README.md).

One button makes a guest account. Registration, the profile and every change of the catalogue are refused by the server there, there is no administrator, and only its author sees the review of a guest.

There is no CI workflow in the repository.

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
| `JWT_SECRET`, `jwt.expirationTime` | JWT signing key, at least 32 characters, and lifetime (86400000 ms = 24 h). Without a key every start makes a new one and signs everybody out |
| `APP_URL` | The public address of the pages, used in the password reset message |
| `MAIL_FROM`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP for password reset e-mails |
| `MARIADB_ROOT_PASSWORD`, `MARIADB_DATABASE` | MariaDB container setup |

Actuator exposes only `/actuator/health`, without details.

For any public deployment set `JWT_SECRET`, the database password and the mail account through environment variables instead of using the values in the compose file.
