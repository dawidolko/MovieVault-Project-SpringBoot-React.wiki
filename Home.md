# MovieVault

![MovieVault: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/MovieVault-Project-SpringBoot-React/images/banner.jpg)

MovieVault is a web application for people who watch films. Critics and ordinary viewers score every movie separately, and the pages show both averages side by side with the spread of the votes, so the two can be compared. Around that there is a catalogue with search and filters, pages of directors and actors, reviews, a watchlist and statistics for the administrator.

It is a Spring Boot REST API secured with JWT, a React and TypeScript single-page app, and a MariaDB database, run together with Docker Compose. Nginx in the frontend container serves the app and proxies the API calls.

**Live demo:** [movievault.dawidolko.pl](https://movievault.dawidolko.pl) · **Version:** 2.0.0, see the [changelog](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/CHANGELOG.md) · **Video of version 1:** [YouTube walkthrough](https://youtu.be/ooIoa_PGRzk)

## Features

- Two scores for every movie, critics and viewers, with the spread of both and a list of the movies they disagree on most
- Search by title, director or actor; filters by genre, decade and length; sorting by either score, the gap between them, date, length or title. Every choice stays in the address
- Movie pages with a poster, a still, facts, cast and similar movies; pages of people with what they directed and played
- Registration, login and password reset by e-mail, with JWT authentication
- Reviews rated 1-10 and review likes
- Personal watchlist with the time the whole list takes
- Profile settings: name, e-mail, password, avatar upload (PNG, JPEG or WebP up to 2 MB)
- Light and dark theme that follow the device until one is chosen
- Statistics for the administrator with ApexCharts, and user management: roles and accounts
- Limits per address: 240 requests and 10 sign-in attempts a minute
- An accessibility panel on every page (text size, contrast, font, motion)

![First page of MovieVault: a large still from A Trip to the Moon with its two scores](https://raw.githubusercontent.com/dawidolko/MovieVault-Project-SpringBoot-React/main/docs/screenshots/home.webp)

![Statistics with totals, scores given each month, movies by genre and the most active reviewers](https://raw.githubusercontent.com/dawidolko/MovieVault-Project-SpringBoot-React/main/docs/screenshots/admin-dashboard.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | Java 21, Spring Boot 3.4.13 (web, data-jpa, security, actuator, mail), JJWT 0.11.5, Lombok, MySQL Connector/J, Maven wrapper |
| Frontend | React 18, TypeScript 5, Vite 5, react-router 7, own stylesheet with Sofia Sans, ApexCharts, Axios |
| Frontend tooling | ESLint, Prettier, Jest with React Testing Library |
| Database | MariaDB 11; the public demo runs on H2 in memory |
| Runtime | Docker Compose, Nginx |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## Credits and license

Code: MIT, see [LICENSE](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/LICENSE). The public demo shows 34 movies that are out of copyright in the United States, with pictures from Wikimedia Commons. The sample data of a local installation links posters and photos from TMDB; they belong to their owners. This product uses the TMDB API but is not endorsed or certified by TMDB. Everything is listed in [CREDITS.md](https://github.com/dawidolko/MovieVault-Project-SpringBoot-React/blob/main/CREDITS.md).
