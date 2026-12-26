# Architecture

Diagrams: [`docs/diagrams/app-layer.svg`](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/docs/diagrams/app-layer.svg) and [`docs/diagrams/architecture.svg`](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/docs/diagrams/architecture.svg).

## Folder structure

```text
MovieVault-Project-SpringBoot-React/
├── backend/
│   ├── src/main/java/com/movievault/
│   │   ├── config/        # SecurityConfig, JwtConfig, WebConfig (avatar files)
│   │   ├── controller/    # Auth, Movie, Review, Watchlist, User, Person, Genre, Admin, ApiErrors
│   │   ├── demo/          # what the public demo changes: guests, refused writes
│   │   ├── dto/           # request and response payloads
│   │   ├── model/         # Movie, Review, ReviewLike, Watchlist, User, Role, Genre, Person,
│   │   │                  # MovieCast, MovieDirector
│   │   ├── repository/    # Spring Data JPA
│   │   ├── security/      # JWT filter, limits per address, password hashing
│   │   ├── seed/          # Role, Genre, Person, Movie, User, Review seeders, films of the demo
│   │   └── service/       # catalogue, scores, reviews, analytics, e-mail
│   ├── src/main/resources/application.properties, application-demo.properties
│   ├── src/test/              # accounts, catalogue, reviews, limits, demo
│   ├── Dockerfile
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── services/api.ts   # Axios client, baseURL "/api"
│   │   ├── contexts/ hooks/ components/ utils/ styles/
│   │   └── views/            # one file per page, administration in Admin/
│   ├── nginx.conf            # serves dist/, proxies /api and /avatars
│   └── Dockerfile
├── deploy/                   # the public demo in one container
├── docs/                     # diagrams, screenshots
└── docker-compose.yml
```

## API

| Base path | Endpoints |
| --- | --- |
| `/api/auth` | `POST /login`, `POST /register`, `POST /password/reset-request`, `POST /password/reset` |
| `/api/movies` | `GET /` with `search`, `genre`, `decade`, `length`, `sort`, `page`, `size`; `GET /filters`, `GET /{id}`, `GET /{id}/scores`, `GET /{id}/similar`, `GET /featured`, `GET /top-rated`, `GET /latest`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| `/api/reviews` | `GET /movie/{movieId}`, `GET /user/{userId}`, `POST /`, `PUT /{id}`, `DELETE /{id}`, `POST /{id}/like` |
| `/api/watchlist` | `GET /`, `POST /{movieId}`, `DELETE /{movieId}`, `GET /check/{movieId}` |
| `/api/users` | `GET /me`, `PUT /me`, `GET /{id}`, `PUT /{id}/password`, `PUT /{id}/email`, `POST /{id}/avatar`, `DELETE /{id}/avatar` |
| `/api/persons` | `GET /{id}`, `GET /search`, `POST /`, `PUT /{id}` |
| `/api/genres` | `GET /` |
| `/api/demo` | `POST /login`, only in the demo: makes a guest account |
| `/api/admin` | `GET /analytics/{overview, top-movies, reviews-per-month, genre-distribution, user-registrations, critic-vs-user, most-active-reviewers}`, `GET /users`, `PUT /users/{id}/role`, `DELETE /users/{id}` |

Access (`SecurityConfig`): `/api/auth/**`, `/avatars/**` and `/actuator/health` are open; `GET` on movies, genres, persons, movie reviews, a user by id and watchlist checks is open; `/api/admin/**` and every change of a movie or a person need the `ADMIN` role; everything else needs a valid JWT.

## Ratings

`ReviewService` marks a review as a critic review when its author has the `CRITIC` role. `MovieService` computes `averageUserRating` and `averageCriticRating` separately, `GET /api/movies/{id}/scores` gives the spread of both, and the statistics compare the overall averages. A search reads at most six words and 100 characters, and no query may run longer than five seconds.

## Request flow

```mermaid
flowchart LR
    B[Browser] -->|:80| N[Nginx in movievault-frontend]
    N -->|static files| B
    N -->|/api/*, /avatars/*| S[Spring Boot :8080]
    S -->|JWT filter, JPA| DB[(MariaDB 11)]
    S -->|password reset| M[SMTP]
    B -->|posters of the local sample data| T[image.tmdb.org]
```

![Application Architecture](https://raw.githubusercontent.com/dawidolko/MovieVault-Project-SpringBoot-React/main/docs/diagrams/architecture.svg)
