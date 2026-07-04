# 🎬 CineHub – Movie & Series App

CineHub is a modern Angular application that lets users explore **movies and TV series**, search across both, and manage a personal **wishlist**.
The app is powered by the **TMDB API** and built with a clean, responsive UI.

---

## ✨ Features

- 🔍 Search movies **and** TV series together
- 🎬 Browse trending movies
- 📺 Browse TV series
- 🗂️ Browse by categories
- ❤️ Add / remove movies & series from wishlist
- 💾 Wishlist persisted with `localStorage`
- ⚡ Fast, responsive UI
- 🖼️ Graceful handling of missing posters or titles

---

## 🛠️ Tech Stack

| Layer         | Technology                     |
|---------------|----------------------------------|
| Framework     | Angular (standalone components) |
| Language      | TypeScript                       |
| Reactivity    | RxJS                             |
| Data source   | TMDB API                         |
| Icons         | FontAwesome                      |
| Styling       | CSS (custom)                     |

---

## 📁 Project Structure

```
src/
├── app/
│   ├── components/
│   │   ├── movie-card/
│   │   ├── series-card/
│   │   ├── wishlist/
│   │   ├── head-bar/
│   │   └── search-bar/
│   ├── services/
│   │   └── movie-service.ts
│   ├── interfaces/
│   │   └── movie.ts
│   └── app.routes.ts
└── environments/
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js 18+ and npm
- Angular CLI (`npm install -g @angular/cli`)
- A free [TMDB API key](https://www.themoviedb.org/settings/api)

### 1. Clone the repository

```bash
git clone https://github.com/BrahmiFidaa/movie-app.git
cd movie-app
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure your TMDB API key

Add your TMDB API key to the environment file(s) under `src/environments/`, for example:

```ts
// src/environments/environment.ts
export const environment = {
  production: false,
  tmdbApiKey: 'YOUR_TMDB_API_KEY',
  tmdbBaseUrl: 'https://api.themoviedb.org/3',
};
```

> ⚠️ Never commit your real API key to a public repo. Add `environment.ts` to `.gitignore` and provide an `environment.example.ts` with placeholder values instead, so other people can set up the project without exposing your key.

### 4. Run the development server

```bash
ng serve
```

The app will be available at `http://localhost:4200`.

---

## 🧭 Possible Improvements

- [ ] User authentication to sync wishlist across devices
- [ ] Movie/series detail page (cast, trailer, ratings)
- [ ] Pagination / infinite scroll on browse pages
- [ ] Unit tests for components and services
- [ ] Deploy live (e.g. Vercel, Netlify, or GitHub Pages) and link it here

---

## 👩‍💻 Author

**Fidaa Brahmi**
Feel free to reach out via GitHub for any questions about this project.
