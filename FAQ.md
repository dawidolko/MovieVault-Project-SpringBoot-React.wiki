# FAQ

### `npm run dev` starts, but every API call fails.

`frontend/vite.config.ts` passes `/api` on to `http://127.0.0.1:8080`. Start the backend first, or change the address there when it runs elsewhere. Only `/api` is passed on, so uploaded avatars show in the Docker stack and not on the dev server.

### The catalogue is empty.

Seeding runs only when `app.db.seed` is true. It is `true` in `docker-compose.yml` (`APP_DB_SEED`) and `false` in `application.properties`, so a local `./mvnw spring-boot:run` starts with an empty database unless you pass `APP_DB_SEED=true`.

### Port 80 is already in use.

The frontend container binds host port 80. Change `"80:80"` in `docker-compose.yml`, for example to `"8081:80"`. The API uses 8080 and MariaDB 3307.

### Why are some images missing offline?

The sample data of a local installation links posters and photos on `image.tmdb.org`, which need internet access. A movie without a poster gets a plain cover with its title. The pictures of the public demo are files in `frontend/public/films`.

### Password reset e-mails do not arrive.

Reset mails go through the mail server set with `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` and `MAIL_FROM`. None is set by default.

### Where are uploaded avatars stored?

In `uploads/avatars` relative to the backend's working directory (`WebConfig`), served at `/avatars/**`. In Docker this folder is inside the container and is not on a volume, so avatars are lost when the container is recreated.

### Where are the tests?

The backend has tests of the accounts, the catalogue, the reviews, the limits and the demo; run `./mvnw test`. The Docker build skips them with `-DskipTests`. Jest is configured in `frontend/`, but there are no test files yet.

### The README shows `POST /api/watchlist`. Is that right?

The controller maps it as `POST /api/watchlist/{movieId}` (and `DELETE /api/watchlist/{movieId}`). See [[Architecture]] for the full list.

### Is it a desktop app?

No. It is a web app: a React SPA served by Nginx and a Spring Boot API.

### I was signed out after I changed my password.

A new password or address ends every other session and voids a reset link that was sent before. A role that is taken away counts at once.
