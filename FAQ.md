# FAQ

### `npm run dev` starts, but every API call fails.

`frontend/src/services/api.ts` uses `baseURL: "/api"`, and `frontend/vite.config.ts` has no proxy. In Docker, Nginx forwards `/api` to the backend; with the Vite dev server the requests hit port 5173 and fail. Add a `server.proxy` entry for `/api` (and `/avatars`) pointing to `http://localhost:8080`, or use the Docker stack.

### The catalogue is empty.

Seeding runs only when `app.db.seed` is true. It is `true` in `docker-compose.yml` (`APP_DB_SEED`) and `false` in `application.properties`, so a local `./mvnw spring-boot:run` starts with an empty database unless you pass `APP_DB_SEED=true`.

### Port 80 is already in use.

The frontend container binds host port 80. Change `"80:80"` in `docker-compose.yml`, for example to `"8081:80"`. The API uses 8080 and MariaDB 3307.

### Why are some images missing offline?

Posters and actor photos are URLs on `image.tmdb.org`, not files in the repository. They need internet access.

### Password reset e-mails do not arrive.

Reset mails go through the SMTP settings in `application.properties` (`spring.mail.*`, `mail.from`). Set your own SMTP host and credentials through environment variables.

### Where are uploaded avatars stored?

In `uploads/avatars` relative to the backend's working directory (`WebConfig`), served at `/avatars/**`. In Docker this folder is inside the container and is not on a volume, so avatars are lost when the container is recreated.

### `npm test` fails with "No tests found".

Jest is configured (`jest.config.cjs`, `babel.config.cjs`), but the repository contains no test files yet. The backend has no tests either; the Docker build skips them with `-DskipTests`.

### The README shows `POST /api/watchlist`. Is that right?

The controller maps it as `POST /api/watchlist/{movieId}` (and `DELETE /api/watchlist/{movieId}`). See [[Architecture]] for the full list.

### Is it a desktop app?

No. The GitHub description calls it a desktop application, but the code is a web app: a React SPA served by Nginx and a Spring Boot API.
