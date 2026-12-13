<div align="center">

# Programming Coffee

**Small multi-page front-end app: sign up, profile, to-do list and a profile README maker.**

<a href="https://karam-samer.github.io/ProgrammingCoffee/"><img src="https://img.shields.io/badge/Live%20demo-fb923c?style=for-the-badge&labelColor=1d1d21" alt="Live demo" /></a> <a href="https://github.com/Karam-Samer/ProgrammingCoffee"><img src="https://img.shields.io/badge/Source%20code-3a3a40?style=for-the-badge&labelColor=1d1d21" alt="Source code" /></a>

<img src="https://img.shields.io/github/last-commit/Karam-Samer/ProgrammingCoffee?style=flat-square&labelColor=1d1d21&color=fb923c" alt="Last commit" /> <img src="https://img.shields.io/github/languages/top/Karam-Samer/ProgrammingCoffee?style=flat-square&labelColor=1d1d21&color=fb923c" alt="Top language" /> <img src="https://img.shields.io/github/repo-size/Karam-Samer/ProgrammingCoffee?style=flat-square&labelColor=1d1d21&color=fb923c" alt="Repo size" />

</div>

## Table of contents

- [About](#about)
- [Screenshot](#screenshot)
- [Features](#features)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [Author](#author)

## About

A multi-page front-end project in plain JavaScript. Users can sign up and sign in, edit their profile (with image upload), manage a to-do list and generate a GitHub profile README. Everything is stored in the browser with `localStorage`.

## Screenshot

<p align="center"><img src="docs/screenshot.webp" alt="Programming Coffee screenshot" width="860" /></p>

## Features

- **Registration page.** Sign in / sign up panels with form validation on blur.
- **User profile.** Edit profile data and upload a picture (read with `FileReader`).
- **To-do list.** Add tasks to a list persisted in `localStorage`.
- **README maker.** Generates a profile README from the signed-in user's data.
- **Session.** Current user is kept in `localStorage`.

## Tech stack

<img src="https://img.shields.io/badge/HTML5-1d1d21?style=flat-square&logo=html5&logoColor=fb923c" alt="HTML5" /> <img src="https://img.shields.io/badge/CSS3-1d1d21?style=flat-square&logo=css3&logoColor=fb923c" alt="CSS3" /> <img src="https://img.shields.io/badge/JavaScript-1d1d21?style=flat-square&logo=javascript&logoColor=fb923c" alt="JavaScript" /> <img src="https://img.shields.io/badge/Bootstrap-1d1d21?style=flat-square&logo=bootstrap&logoColor=fb923c" alt="Bootstrap" /> <img src="https://img.shields.io/badge/Font_Awesome-1d1d21?style=flat-square&logo=fontawesome&logoColor=fb923c" alt="Font Awesome" /> <img src="https://img.shields.io/badge/localStorage-1d1d21?style=flat-square" alt="localStorage" />

## How it works

```mermaid
flowchart LR
  A[Registration.html] -->|users, currentUser| D[(localStorage)]
  B[user.html<br/>profile + image] <--> D
  C[list.html<br/>to-do list] <-->|allTasks| D
  E[readme.html<br/>README maker] --> D
```

## Getting started

**Prerequisites:** A modern browser.

```bash
git clone https://github.com/Karam-Samer/ProgrammingCoffee.git
cd ProgrammingCoffee
npx serve .      # then open /HTML/Registration.html
```

## Project structure

<details>
<summary>Show folders</summary>

```
HTML/   Registration, user, list, readme pages
CSS/    global + per-page styles
JS/     Registration.js, user.js, list/, readme.js
```

</details>

## Known limitations

- Everything is stored in the browser; there is no server, so accounts do not exist across devices.
- Passwords are kept in `localStorage` for the demo; do not use a real password.

## Author

**Karam Samer**, full-stack developer (Angular, Laravel) in Cairo, Egypt.

[Portfolio](https://karamsamer.me) · [LinkedIn](https://www.linkedin.com/in/karam-samer-alatwan) · [GitHub](https://github.com/Karam-Samer)

<p align="right"><a href="#">Back to top</a></p>
