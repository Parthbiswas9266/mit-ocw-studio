# MIT 6.100L OpenCourse Studio

A distraction-free, two-view Learning Management System (LMS) web application built around **MIT 6.100L: Introduction to CS and Programming Using Python**. Designed with a focused two-page flow, persistent client-side progress tracking, and custom editorial/technical typography rather than generic dashboard templates.

**Live Demo:** [https://parthbiswas9266.github.io/mit-ocw-studio/](https://parthbiswas9266.github.io/mit-ocw-studio/)

---

## Key Features

* **Two-Page LMS Flow:** Moves cleanly between a structured course landing & module overview and a widescreen 16:9 lecture player view.
* **Complete 26-Lecture Curriculum:** Organizes all 26 lectures of MIT 6.100L across 6 modules with durations, completion toggles, and direct YouTube video embedding (`<iframe>`).
* **Customizable Player Workspace:** Includes a 26-lecture sidebar that can be collapsed or flipped between right and left sides, paired with viewport-locked height and hidden-scrollbar scrolling.
* **Light & Dark Themes:** Defaults to **Light Mode** on initial load with a persistent theme switcher powered by CSS custom properties and `localStorage`.
* **Client-Side State Persistence:** Saves active lecture selection, completed lectures, completion percentage, and theme preference locally in the browser with zero backend or login overhead.
* **Custom Typography & Brand Identity:** Pairs **Space Grotesk** and **IBM Plex Mono** with a custom `OCW` SVG favicon (`./favicon.svg`).

---

## Tech Stack & Architecture

* **Frontend:** React 19, Vite
* **Styling:** Custom CSS with dynamic theme variables (`--bg-page`, `--bg-surface`, `--text-main`, `--border-color`)
* **Fonts:** Google Fonts (`Space Grotesk`, `IBM Plex Mono`)
* **Data Layer:** Static structured curriculum dataset (`src/data/mit6100l.jsx`)
* **Deployment & Workflow:** Two-repository Git workflow separating source control (`mit-ocw-studio-dev`) from static GitHub Pages hosting (`mit-ocw-studio`) via `gh-pages`

### Project Structure

```text
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── CoursePlayerPage.jsx
│   │   ├── Footer.jsx
│   │   ├── Header.jsx
│   │   └── HomePage.jsx
│   ├── data/
│   │   └── mit6100l.jsx
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

---

## Local Development & Deployment

### Run Locally
```bash
npm install
npm run dev
```

### Build & Deploy to GitHub Pages
```bash
npm run build
npm run deploy
```

---

## Attribution & Course Content

Course lectures and syllabus structure belong to **MIT OpenCourseWare (MIT 6.100L: Introduction to CS and Programming Using Python)**, streamed via official YouTube embeds. Built by **Parth Biswas** (`Parthbiswas9266`).
