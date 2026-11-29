<h1 align="center">Nasr Mohamed — Portfolio</h1>

<p align="center">
  My personal portfolio website: who I am, what I build, and how to reach me.<br>
  Built with <b>Angular 20</b> (SSR), animated with <b>GSAP</b>, and available in <b>English, Arabic and German</b>.
</p>

<p align="center">
  <a href="https://nasr-portfolio.vercel.app"><b>🌐 Live site → nasr-portfolio.vercel.app</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white" alt="Angular 20">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white" alt="SCSS">
  <img src="https://img.shields.io/badge/GSAP-3.12-88CE02?logo=greensock&logoColor=black" alt="GSAP">
  <img src="https://img.shields.io/badge/Deployed%20on-Vercel-000000?logo=vercel&logoColor=white" alt="Vercel">
</p>

<p align="center">
  <img src="public/og-image.jpg" alt="Portfolio preview" width="800">
</p>

---

## ✨ Features

| Feature | Details |
|---|---|
| 🌍 **3 languages** | English, Arabic (full RTL layout with the Cairo font) and German, switchable at runtime. |
| 🎨 **3 themes** | Aurora, Ember and Paper — the choice is remembered between visits. |
| ⚡ **Server-side rendering** | Angular SSR for fast first paint and SEO, plus Open Graph image, `sitemap.xml` and `robots.txt`. |
| 🎬 **Animations** | GSAP scroll animations, Lenis smooth scrolling, an animated aurora canvas in the hero and a loading screen. |
| 🖱️ **Micro-interactions** | Custom cursor, magnetic buttons, 3D tilt cards and text-scramble effects, built as reusable Angular directives. |
| 💼 **Projects showcase** | LevelUp, Power Fitness, Meals and Categories — each with screenshots, tech tags, live demo and source links. |
| 📄 **CV & contact** | Downloadable CV, email, WhatsApp and LinkedIn links. |
| 📱 **Responsive** | Works on phones, tablets and desktops, with responsive WebP images. |

## 🧱 Sections

`Hero` · `About` · `Numbers` · `Tech stack` · `Work (projects)` · `Process` · `Contact`

## 🗂️ Project structure

```
src/app/
├── core/       # Services (i18n, theme, animation) and directives (tilt, magnetic, scramble, fit-text)
├── data/       # Projects and contact links
├── i18n/       # en.ts · ar.ts · de.ts
├── layout/     # Nav, footer, loader, custom cursor
├── sections/   # Hero, about, numbers, stack, work, process, contact, marquee
└── shared/     # Reusable UI pieces
```

## 🚀 Run locally

```bash
git clone https://github.com/naiw991uen-collab/nasr-portfolio.git
cd nasr-portfolio
npm install
npm start        # http://localhost:4200
```

Production build:

```bash
npm run build
```

## 📫 Contact

- **Email:** naiw991uen@gmail.com
- **LinkedIn:** [in/nasr-mohamed-dev](https://www.linkedin.com/in/nasr-mohamed-dev)
- **GitHub:** [naiw991uen-collab](https://github.com/naiw991uen-collab)
# NasrPortfolio

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 20.3.42.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
