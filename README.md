# Edusity

A responsive university landing page built with **React 19** and **Vite**. Designed as a clean, modern single-page application showcasing academic programs, campus life, student testimonials, and a functional contact form.

## Features

- **Responsive Navigation:** Sticky navbar that transitions on scroll, collapsible mobile drawer, and smooth section scrolling via `react-scroll`.
- **Interactive Video Modal:** Click-to-play campus introduction video overlay with backdrop dismissal.
- **Testimonials Carousel:** Horizontal card slider for student reviews.
- **Contact Form:** Integrated with the [Web3Forms API](https://web3forms.com/) for client-side form submission and status feedback.
- **Modular Component Architecture:** Organized into dedicated sections (`Navbar`, `Hero`, `Programs`, `About`, `Campus`, `Testimonials`, `Contact`, `Footer`, `VideoPlayer`).

## Tech Stack

- **Frontend:** React 19, JavaScript (ES6+), CSS3 (responsive media queries)
- **Build & Tooling:** Vite 7, ESLint 9
- **Libraries & APIs:** `react-scroll`, Web3Forms

## Getting Started

```bash
git clone https://github.com/elia-etzanidi/Edusity.git
cd Edusity
npm install
npm run dev
```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start local development server |
| `npm run build` | Build production bundle |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint checks |
