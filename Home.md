# MovieVault

![MovieVault: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/MovieVault-Project-SpringBoot-React/images/banner.jpg)

MovieVault is a full-stack movie review platform inspired by IMDb and Filmweb. Users browse a movie catalogue, write and rate reviews, like other reviews and keep a personal watchlist. Reviews written by critic accounts are flagged, and each movie shows a separate critic average and user average. Admins get an analytics dashboard and user management.

It is a Spring Boot REST API secured with JWT, a React and TypeScript single-page app, and a MariaDB database, run together with Docker Compose. Nginx in the frontend container serves the app and proxies API calls.

**Video demo:** [YouTube walkthrough](https://youtu.be/ooIoa_PGRzk)

## Features

- Movie catalogue with pagination, genre filter and sorting; featured, top-rated and latest lists
- Movie and person (cast and director) pages; movie posters and actor photos linked from TMDB
- Registration, login and password reset by e-mail, with JWT authentication
- Reviews rated 1-10, review likes, critic and user averages per movie
- Personal watchlist
- Profile settings: name, e-mail, password, avatar upload
- Dark and light theme
- Admin dashboard with ApexCharts: overview, top movies, reviews per month, genre distribution, registrations, critic vs user ratings, most active reviewers
- Admin user management: change roles, delete accounts
- Demo data seeded on first start when `APP_DB_SEED=true`
- An accessibility panel on every page (text size, contrast, font, motion)

![Admin dashboard with totals, genre distribution donut chart, reviews per month bar chart and most active reviewers](https://raw.githubusercontent.com/dawidolko/MovieVault-Project-SpringBoot-React/main/docs/screenshots/admin-dashboard.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | Java 21, Spring Boot 3.4.13 (web, data-jpa, security, actuator, mail), JJWT 0.11.5, Lombok, MySQL Connector/J, Maven wrapper |
| Frontend | React 18, TypeScript 5, Vite 5, react-router 7, Tabler (`@tabler/core`), React Bootstrap, ApexCharts, Axios, Day.js |
| Frontend tooling | ESLint, Prettier, Jest with React Testing Library |
| Database | MariaDB 11 |
| Runtime | Docker Compose, Nginx |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## Credits and license

Code: MIT, see [LICENSE](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/LICENSE). This product uses the TMDB API but is not endorsed or certified by TMDB; posters and actor photos belong to their owners, see [CREDITS.md](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/CREDITS.md).
