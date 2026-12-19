# CHILL – Movie Streaming App

**Mission Advance Front End 2 | Harisenin.com**

CHILL adalah aplikasi Movie Streaming berbasis React yang dikembangkan sebagai kelanjutan dari Mission Advance Front End 1. Pada mission ini, fokus pengembangan adalah penerapan **Redux Toolkit untuk state management** dan integrasi REST API untuk mengelola data Daftar Saya.

## Live Demo

[CHILL – Mission Advance Front End 2](https://mission-advance-front-end-2.vercel.app)

## Repository

[GitHub – Mission Advance Front End 2](https://github.com/rivalandaputra/mission-advance-front-end-2)

## Features

- Login dan Register interface.
- Movie catalog dengan beberapa kategori film.
- Search movie berdasarkan judul.
- Continue Watching section.
- Daftar Saya (My List).
- Add movie to My List.
- Update status tontonan film.
- Delete movie dari My List.
- Sinkronisasi data melalui REST API.
- Global state management menggunakan Redux Toolkit.

## Tech Stack

- React JS
- Vite
- JavaScript
- React Router DOM
- Redux Toolkit
- React Redux
- Axios
- MockAPI
- CSS

## State Management

Aplikasi menggunakan Redux Toolkit untuk mengelola data Daftar Saya secara global.

Struktur Redux:

```text
src/
└── store/
    └── redux/
        ├── movieReducer.js
        └── store.js
```

## API Integration

Integrasi REST API menggunakan Axios dan MockAPI.

Operasi API yang diimplementasikan:

| Method | Function | Description |
|---|---|---|
| GET | getMovies | Mengambil data film |
| POST | addMovie | Menambahkan film |
| PUT | updateMovie | Memperbarui status film |
| DELETE | deleteMovie | Menghapus film |

Data hasil GET disimpan ke Redux Store dan ditampilkan melalui komponen React menggunakan `useSelector`.

## Installation

Clone repository:

```bash
git clone https://github.com/rivalandaputra/mission-advance-front-end-2.git
```

Masuk ke folder project:

```bash
cd mission-advance-front-end-2
```

Install dependencies:

```bash
npm install
```

Buat file `.env` di root project:

```env
VITE_API_URL=https://6b003d627fc363ccff09f64f.mockapi.io
```

Jalankan aplikasi:

```bash
npm run dev
```

## Build & Lint

Production build:

```bash
npm run build
```

Lint:

```bash
npm run lint
```

## Deployment

Aplikasi di-deploy menggunakan Vercel dan terhubung dengan repository GitHub Mission Advance Front End 2.

**Live URL:** https://mission-advance-front-end-2.vercel.app

## Project Information

- Project: CHILL Movie Streaming App
- Program: Harisenin.com
- Mission: Advance Front End 2
- Developer: Rival Andaputra
- Repository: `mission-advance-front-end-2`

---

*Developed as part of the Harisenin.com Front End Development Mission.*