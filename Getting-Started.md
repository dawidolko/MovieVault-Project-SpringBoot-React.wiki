# Getting Started

## Prerequisites

- Docker with Docker Compose (recommended path)
- Without Docker: JDK 21 (`<java.version>21</java.version>` in `pom.xml`), Maven or the bundled `./mvnw`, Node.js (README: 18 or newer), and MariaDB or MySQL

## Run with Docker

```bash
git clone https://github.com/dawidolko/MovieVault-Project-SpringBoot-React.git
cd MovieVault-Project-SpringBoot-React
docker compose up --build -d
```

| Service | URL |
| --- | --- |
| App (Nginx) | http://localhost |
| API | http://localhost:8080 |
| MariaDB | localhost:3307 |

The compose file sets `APP_DB_SEED=true`, so the backend seeds roles, genres, people, movies, users and reviews on first start. The demo accounts (admin, critic, user) are listed in the README's "Demo Accounts" table and created by `backend/src/main/java/com/movievault/seed/UserSeeder.java`.

![Catalogue with search, filters by genre, decade and length, and a grid of posters with two scores each](https://raw.githubusercontent.com/dawidolko/MovieVault-Project-SpringBoot-React/main/docs/screenshots/movies.webp)

## Run without Docker

Create a `movievault` database, then check `backend/src/main/resources/application.properties` (it expects `jdbc:mysql://localhost:3306/movievault` as `root`, with seeding off).

```bash
# Terminal 1: backend on http://localhost:8080
cd backend
./mvnw spring-boot:run

# Terminal 2: frontend on http://localhost:5173
cd frontend
npm install
npm run dev
```

Pass `APP_DB_SEED=true` to the backend once to load demo data. The Vite dev server passes `/api` on to `http://127.0.0.1:8080`.

## Build

```bash
cd backend && ./mvnw clean install      # builds the jar and runs the tests
cd frontend && npm run build            # tsc && vite build
```

## Frontend scripts

| Command | Script |
| --- | --- |
| `npm run dev` | `vite` |
| `npm run build` | `tsc && vite build` |
| `npm run preview` | `vite preview` |
| `npm run lint` | `eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0` |
| `npm run format` | `prettier --write .` |
| `npm test` | `jest` |

## Tests

```bash
cd backend && ./mvnw test
```

The tests use a database in memory, so nothing has to run. In `frontend/`, `npm run lint` and `npm run build` check the pages.
