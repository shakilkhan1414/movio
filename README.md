<div align="center">

<img src=".github/assets/banner.svg" width="100%" alt="Movio: movie and TV discovery"/>

<br/>

<a href="https://movio.shakildev.com"><img src="https://img.shields.io/badge/Live%20demo-movio.shakildev.com-3ddc84?style=for-the-badge&labelColor=0a111e" alt="Live demo"/></a>

<img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18"/>
<img src="https://img.shields.io/badge/Vite-4-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 4"/>
<img src="https://img.shields.io/badge/React%20Router-6-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router 6"/>
<img src="https://img.shields.io/badge/TMDB-API-01B4E4?style=flat-square&logo=themoviedatabase&logoColor=white" alt="TMDB API"/>
<img src="https://img.shields.io/badge/Swiper-9-6332F6?style=flat-square&logo=swiper&logoColor=white" alt="Swiper"/>
<img src="https://img.shields.io/badge/SCSS-CC6699?style=flat-square&logo=sass&logoColor=white" alt="SCSS"/>

</div>

**Movio** is a React app for discovering movies and TV shows. It uses **The Movie Database (TMDB) API** to show trending titles, trailers, cast and similar titles, and adds **IMDb, Rotten Tomatoes and Metacritic** ratings on each detail page.

<p align="center">
  <a href="https://movio.shakildev.com"><img src=".github/assets/screenshot-home.webp" width="100%" alt="Movio home page"/></a>
</p>

## ✨ Features

- 🎬 **Hero slider:** popular movies with autoplay and a **trailer modal** (YouTube)
- 🔥 **Carousels:** popular and top-rated movies, popular and top-rated TV
- 🔎 **Catalog with search** and *Load more* pagination for movies and TV
- 📄 **Detail page**
  - poster, backdrop, genres and overview
  - runtime, budget and revenue for movies; seasons, episodes and next air date for TV
  - cast, production companies, trailers and similar titles
- ⭐ **Third-party ratings:** IMDb, Rotten Tomatoes and Metacritic, plus director, writer and awards
- 📱 Responsive layout with SCSS variables, mixins and breakpoints

## 🏗️ How it works

```mermaid
flowchart LR
  P[Pages<br/>Home · Catalog · Detail] --> C[Components<br/>HeroSlide · MovieList · MovieGrid · Modal]
  C --> T[tmdbApi.js]
  T --> AX[axiosClient<br/>adds api_key]
  AX --> TMDB[(TMDB API v3)]
  P --> CA[(CollectAPI<br/>IMDb ratings)]
```

**Routes:** `/` · `/:category` (movie | tv) · `/:category/search/:keyword` · `/:category/:id`

## 🚀 Getting started

```bash
git clone https://github.com/shakilkhan1414/movio.git
cd movio
npm install
cp .env.example .env     # add your API keys
npm run dev              # http://localhost:5173
```

| Variable | Required | Where to get it |
|---|---|---|
| `VITE_TMDB_API_KEY` | ✅ | [TMDB → Settings → API](https://www.themoviedb.org/settings/api) (free) |
| `VITE_COLLECTAPI_KEY` | optional | [CollectAPI IMDb API](https://collectapi.com/api/imdb/imdb-api), for the ratings block |

## 📁 Project structure

```
src/
├── api/          # apiConfig, axiosClient, tmdbApi
├── components/   # hero-slide, movie-list, movie-grid, movie-card, modal, header, footer
├── pages/        # Home, Catalog, detail/ (Detail, CastList, VideoList, Ratings…)
├── config/       # routes
└── scss/         # variables, mixins, breakpoints
```

<div align="center">
<br/>

Built by **[MD Shakil Khan](https://github.com/shakilkhan1414)** · [Portfolio](https://shakildev.com) · [LinkedIn](https://www.linkedin.com/in/shakilkhan19/)

<sub>This product uses the TMDB API but is not endorsed or certified by TMDB.</sub>

</div>
