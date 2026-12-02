# Clever Team — Smart Logistic Solutions

A landing page for **Clever Team**, a multimodal logistics company from Odesa. Clean Swiss-style layout — white space, a thin grid, one green accent — brought to life with GSAP animations and a CSS 3D shipping box.



https://github.com/user-attachments/assets/566f12a3-0f02-4041-86ee-220ed5c4d65a



> 🔊 Turn the sound on. The promo is a standalone GSAP animation built from the site's real copy, colours, fonts and icons, with a soundtrack synthesized in code.

## Tech stack

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=white)

## What's on the page

- **Hero** — "Глобальний Рух." headline next to an interactive CSS 3D box that floats and follows the cursor.
- **Stats** — counters that run up when the section scrolls into view.
- **Services** — sea, air, rail, road, consolidated cargo, relocation, in-port handling and customs, each with its own line icon.
- **Partners** — a grid of client companies with a "Можливо Ви?" card that jumps to the contact form.
- **Careers** — a bold green "Працюй з кращими." block linking to open vacancies.
- **Contacts** — a lead form with validation, plus the office on Google Maps.
- UA / EN / CH language switcher in the navigation; fully responsive layout.

## Getting started

```bash
git clone https://github.com/Arteran/CleverTeam_white.git
cd CleverTeam_white
npm install
npm run dev
```

| Script | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build to `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Lint with oxlint |

## Project structure

```
src/
  components/      page sections (Hero, About, InteractiveStats, ServicesReveal, Partners, Vacancies, Contacts, Nav, Footer)
  components/ui/   logo and dropdown
  context/         UI state (language)
  data/            services, stats and contact details
  hooks/           scroll-triggered counter
  pages/Home.tsx   section order
```
