<div align="center">

# My Planet

[Português](README.md) | English

A platform to store and showcase personal projects like a notebook: each user has their own "planet", with projects organized by category, media, public or private visibility, and comments.

![Angular](https://img.shields.io/badge/Angular_14-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

## About

My Planet came from wanting a simple place to record one's own projects: name, description, link, cover image, videos and category. Each project can be public, showing up for anyone who visits the profile, or private, working as a personal note.

Besides organizing their own work, users can search for other people, see their public projects and comment on them.

The system has two parts:

- **my.planet.web**: an Angular 14 SPA with SCSS.
- **my.planet.api**: a Java 17 REST API with Spring Boot, Spring Security with JWT, JPA and PostgreSQL.

## Features

- Sign up, login and account editing, with profile picture and description.
- Creating, editing and deleting projects in a popup form with category selection.
- Toggling each project between public and private.
- Media per project: an image and up to two YouTube videos, with links validated and converted for display.
- Project search by name and category filter on the profile.
- User search and viewing other profiles' public projects.
- Comment section on each project.
- Feedback messages and alerts, an animated loader and a 404 page.

## Architecture

```mermaid
flowchart LR
    User["User"] --> Web["my.planet.web<br/>Angular 14"]
    Web -- "HTTP + JWT (interceptor)" --> API["my.planet.api<br/>Spring Boot :8080"]
    API --> Sec["Spring Security<br/>JWTFilter + BCrypt"]
    API --> JPA["Spring Data JPA"]
    JPA --> DB[("PostgreSQL")]
    API --> Img["Image compressor<br/>Python / Pillow"]
```

### Data model

```mermaid
erDiagram
    USERS ||--o{ PERSONAL_WORK : owns
    CATEGORY ||--o{ PERSONAL_WORK : classifies
    PERSONAL_WORK ||--o{ MEDIA_PERSONAL_WORK : has
    PERSONAL_WORK ||--o{ COMMENTARY : receives
    USERS ||--o{ COMMENTARY : writes
```

## Tech stack

### Frontend (my.planet.web)

| Technology | Used for |
|---|---|
| Angular 14 + TypeScript | SPA with components, services and routing modules |
| Angular Router + guards | `AuthGuard`, `LoggedGuard`, `UserRouteGuard` and `ExpiredGuard` control access, expired sessions and routes only the profile owner can open |
| HttpClient + `HttpInterceptor` | Attaches the JWT to every request |
| @auth0/angular-jwt | Reading the token and checking its validity |
| Reactive Forms + custom validators | Email, password and YouTube link validation |
| RxJS | Async flows in the services |
| SCSS | Per-component styling |
| Jasmine + Karma | Test setup |

### Backend (my.planet.api)

| Technology | Used for |
|---|---|
| Java 17 + Spring Boot | REST API organized into controller, service, dao and model |
| Spring Security + JJWT | Stateless authentication with a custom JWT filter |
| BCrypt | Password hashing |
| Spring Data JPA + native queries | Repositories and queries such as public projects per user |
| PostgreSQL | Database |
| Multipart + `ImageUtil` | Uploading and storing profile, project and media images |
| Python + Pillow (PyInstaller) | Compressing uploaded images |
| Lombok | Less boilerplate in the models |
| Docker + Docker Compose | API and database in containers |

## Technical highlights

**Permission-based authorization.** Each user has a permission (`u` for user, `a` for admin). `WebSecurity` defines which routes are public, such as login, sign-up and reading profiles, and which require `hasAnyAuthority("u", "a")`, such as editing, deleting and changing visibility.

**Combined guards in Angular.** Private routes use several guards at once: one checks for a session, another checks whether the token has expired and another checks whether the route `id` belongs to the logged-in user. So `/perfil/:id` and `/projetos/:id` only open for the owner, while `/user/:id` shows the public version of any profile.

**Public and private projects.** The API has separate routes for all of a user's projects and for public ones only (`/personal-work/user/public/{id}`), plus a `PATCH` to toggle visibility.

**YouTube videos.** A validator accepts both `youtube.com/watch?v=` and `youtu.be/` formats, and a utility extracts the video id to show the thumbnail and the player.

**Optimized images.** Images sent as multipart are saved by `ImageUtil`, which then calls a Python executable (Pillow, packaged with PyInstaller) to compress them.

## Project structure

```
my.planet/
├── my.planet.web/                  # Angular frontend
│   └── src/app/
│       ├── pages/                  # home, login, sign-up, profile, projects, users, account
│       ├── components/             # project banner and popup, comments, search, header
│       ├── services/               # user, personal-works, media, category, commentary, login
│       ├── security/               # interceptor, auth, jwt and guards
│       └── utils/                  # validators, images and YouTube
├── my.planet.api/                  # Spring Boot backend
│   └── src/
│       ├── main/java/site/my/planet/
│       │   ├── controller/         # user, login, personal-work, media, category, commentary
│       │   ├── service/
│       │   ├── dao/                # JPA repositories
│       │   ├── model/
│       │   ├── security/           # WebSecurity, JWTFilter, JWTAutentication
│       │   └── util/               # ImageUtil and Python compressor
│       └── migrations.sql
└── docker-compose.yml
```

## Getting started

### Backend

1. Create the database with `my.planet.api/src/migrations.sql`.
2. Set the variables from `my.planet.api/.env.example`, or fill in the values in `docker-compose.yml`.
3. Start the API:

```bash
# with Docker (API on 8080, PostgreSQL on 5434)
docker compose up -d --build

# or locally
cd my.planet.api
./mvnw spring-boot:run
```

### Frontend

```bash
cd my.planet.web
npm install
npm start
```

The app opens at http://localhost:4200.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
