<p align="center">
  <img src=".github/banner.jpeg"  alt="Organization Logo" />
</p>

## Description

Blog for the creative writing classes I teach at the university. Home, pagination, blog.

**Live demo:** https://imaginantesfime.netlify.app/

## Screenshots

|  |  |
| :--: | :---: |
| ![previw](/.github/screenshots/screen01.png) | ![previw](/.github/screenshots/screen02.png) |
| ![previw](/.github/screenshots/screen03.png) | ![previw](/.github/screenshots/screen04.png) |


## Tech stack

- [Astro](https://astro.build) with Content Collections
- Plain CSS (no styling frameworks), using the [Inter](https://rsms.me/inter/) typeface
- [pnpm](https://pnpm.io/)

## Commands

All commands are run from the root of the project, from a terminal:

| Command        | Action                                       |
| :------------- | :------------------------------------------- |
| `pnpm install` | Installs dependencies                        |
| `pnpm dev`     | Starts local dev server at `localhost:4321`  |
| `pnpm build`   | Builds the production site to `./dist/`      |

## Project structure

```
src/
├── components/        # Reusable visual components
├── content/
│   └── blog/          # one .md file per post
├── layouts/           # Base layout and metadata
├── pages/             # Astro routes
└── styles/            # Global CSS and component styles
```

## Adding content

### A Post

Create a `.md` file in `src/content/blog/` with this frontmatter:

```md
---
title: Ejercicios Creación Literaria 1
author: Ivan Gutierrez
type: Ejercicio
desc: Comenzamos con 5 ejercicios de creacion literaria para gusto de todos.
date: 2026-04-24
---
```

Change the `type` between `Ejercicio` and `Teoria` to set the post type.


## License

[MIT licensed](https://opensource.org/license/MIT).
