<div align="center">

# My Planet

Português | [English](README.en.md)

Plataforma para guardar e mostrar projetos pessoais como em um caderno de anotações: cada usuário tem o seu "planeta", com projetos organizados por categoria, mídias, visibilidade pública ou privada e comentários.

![Angular](https://img.shields.io/badge/Angular_14-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

## Sobre o projeto

O My Planet nasceu da vontade de ter um lugar simples para registrar os próprios projetos: nome, descrição, link, imagem de capa, vídeos e categoria. Cada projeto pode ser público, aparecendo para quem visita o perfil, ou privado, funcionando como anotação pessoal.

Além de organizar o que é seu, o usuário pode buscar outras pessoas, ver os projetos públicos delas e comentar.

O sistema é dividido em duas partes:

- **my.planet.web**: SPA em Angular 14 com SCSS.
- **my.planet.api**: API REST em Java 17 com Spring Boot, Spring Security com JWT, JPA e PostgreSQL.

## Funcionalidades

- Cadastro, login e edição da conta, com foto de perfil e descrição.
- Criação, edição e exclusão de projetos em um popup com formulário e seleção de categoria.
- Alternância de visibilidade de cada projeto entre público e privado.
- Mídias por projeto: imagem e até dois vídeos do YouTube, com links validados e convertidos para exibição.
- Busca de projetos pelo nome e filtro por categoria no perfil.
- Busca de usuários e visualização dos projetos públicos de outros perfis.
- Seção de comentários em cada projeto.
- Mensagens e alertas de retorno, loader animado e página 404.

## Arquitetura

```mermaid
flowchart LR
    User["Usuário"] --> Web["my.planet.web<br/>Angular 14"]
    Web -- "HTTP + JWT (interceptor)" --> API["my.planet.api<br/>Spring Boot :8080"]
    API --> Sec["Spring Security<br/>JWTFilter + BCrypt"]
    API --> JPA["Spring Data JPA"]
    JPA --> DB[("PostgreSQL")]
    API --> Img["Compressor de imagem<br/>Python / Pillow"]
```

### Modelo de dados

```mermaid
erDiagram
    USERS ||--o{ PERSONAL_WORK : possui
    CATEGORY ||--o{ PERSONAL_WORK : classifica
    PERSONAL_WORK ||--o{ MEDIA_PERSONAL_WORK : tem
    PERSONAL_WORK ||--o{ COMMENTARY : recebe
    USERS ||--o{ COMMENTARY : escreve
```

## Tecnologias

### Frontend (my.planet.web)

| Tecnologia | Para quê |
|---|---|
| Angular 14 + TypeScript | SPA com componentes, serviços e módulos de rotas |
| Angular Router + guards | `AuthGuard`, `LoggedGuard`, `UserRouteGuard` e `ExpiredGuard` controlam acesso, sessão expirada e rotas que só o dono do perfil pode abrir |
| HttpClient + `HttpInterceptor` | Anexa o token JWT a todas as requisições |
| @auth0/angular-jwt | Leitura e validade do token |
| Reactive Forms + validadores próprios | Validação de e-mail, senha e links do YouTube |
| RxJS | Fluxos assíncronos dos serviços |
| SCSS | Estilização de cada componente |
| Jasmine + Karma | Estrutura de testes |

### Backend (my.planet.api)

| Tecnologia | Para quê |
|---|---|
| Java 17 + Spring Boot | API REST organizada em controller, service, dao e model |
| Spring Security + JJWT | Autenticação stateless com filtro JWT próprio |
| BCrypt | Hash de senhas |
| Spring Data JPA + consultas nativas | Repositórios e consultas como projetos públicos por usuário |
| PostgreSQL | Banco de dados |
| Multipart + `ImageUtil` | Upload e armazenamento de imagens de perfil, projetos e mídias |
| Python + Pillow (PyInstaller) | Compressão das imagens enviadas |
| Lombok | Menos código repetitivo nos models |
| Docker + Docker Compose | API e banco em contêineres |

## Destaques técnicos

**Autorização por permissão.** Cada usuário tem uma permissão (`u` para usuário, `a` para administrador). O `WebSecurity` define quais rotas são públicas, como login, cadastro e leitura de perfis, e quais exigem `hasAnyAuthority("u", "a")`, como editar, excluir e alterar a visibilidade.

**Guards combinados no Angular.** As rotas privadas usam vários guards ao mesmo tempo: um verifica se há sessão, outro se o token expirou e outro se o `id` da rota é do próprio usuário. Assim, `/perfil/:id` e `/projetos/:id` só abrem para o dono, enquanto `/user/:id` mostra a versão pública de qualquer perfil.

**Projetos públicos e privados.** A API tem rotas separadas para todos os projetos de um usuário e apenas os públicos (`/personal-work/user/public/{id}`), e um `PATCH` para alternar a visibilidade.

**Vídeos do YouTube.** Um validador aceita os formatos `youtube.com/watch?v=` e `youtu.be/`, e um utilitário extrai o id do vídeo para exibir a miniatura e o player.

**Imagens otimizadas.** As imagens enviadas por multipart são salvas pela `ImageUtil`, que em seguida chama um executável Python (Pillow, empacotado com PyInstaller) para comprimi-las.

## Estrutura do projeto

```
my.planet/
├── my.planet.web/                  # frontend Angular
│   └── src/app/
│       ├── pages/                  # home, login, cadastro, perfil, projetos, usuários, conta
│       ├── components/             # banner e popup de projeto, comentários, busca, header
│       ├── services/               # user, personal-works, media, category, commentary, login
│       ├── security/               # interceptor, auth, jwt e guards
│       └── utils/                  # validadores, imagens e YouTube
├── my.planet.api/                  # backend Spring Boot
│   └── src/
│       ├── main/java/site/my/planet/
│       │   ├── controller/         # user, login, personal-work, media, category, commentary
│       │   ├── service/
│       │   ├── dao/                # repositórios JPA
│       │   ├── model/
│       │   ├── security/           # WebSecurity, JWTFilter, JWTAutentication
│       │   └── util/               # ImageUtil e compressor Python
│       └── migrations.sql
└── docker-compose.yml
```

## Como executar

### Backend

1. Crie o banco com `my.planet.api/src/migrations.sql`.
2. Configure as variáveis a partir de `my.planet.api/.env.example`, ou preencha os valores do `docker-compose.yml`.
3. Suba a API:

```bash
# com Docker (API em 8080, PostgreSQL em 5434)
docker compose up -d --build

# ou localmente
cd my.planet.api
./mvnw spring-boot:run
```

### Frontend

```bash
cd my.planet.web
npm install
npm start
```

A aplicação abre em http://localhost:4200.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
