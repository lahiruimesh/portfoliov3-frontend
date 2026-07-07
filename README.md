# Portfolio V3 Frontend

A personal portfolio built with React and Vite. The site presents a cinematic landing experience with a hero section, navigation, about section, skills, projects, education, career scale, and contact section.

## Tech Stack

- React 19
- Vite
- GSAP for motion and timeline-based hero transitions
- Tailwind CSS 4

## Features

- Full-screen hero with looping background video
- Animated content transitions across the landing section
- Responsive navigation and section layout
- Dedicated sections for skills, projects, education, career history, and contact details

## Getting Started

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

Run lint checks:

```bash
npm run lint
```

## Project Structure

- `src/main.jsx` - application entry point
- `src/App.jsx` - page composition and section order
- `src/components/Hero.jsx` - animated landing hero
- `src/components/Navbar.jsx` - site navigation
- `src/components/About.jsx` - about content
- `src/components/Skills.jsx` and `src/components/SkillsRadar.jsx` - skills presentation
- `src/components/Projects.jsx` - featured projects
- `src/components/Education.jsx` - education timeline
- `src/components/CareerScale.jsx` - career progression section
- `src/components/Contact.jsx` - contact section

## Notes

The hero section uses GSAP timelines and a background video from `public/video/one.mp4`. Static assets are stored in `public/images` and `public/video`.
