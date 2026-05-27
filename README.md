# Bopha Portfolio — Vue 3 + Vite

A modern portfolio converted from plain HTML/CSS/JS to **Vue 3** with the **Composition API** and **Vite** as the build tool.

---

## 📁 Project Structure

```
vue-portfolio/
├── index.html                  ← Root HTML (CDN links: Bootstrap, AOS, Vanta, Typewriter)
├── vite.config.js              ← Vite configuration
├── package.json
├── public/
│   └── assets/
│       └── img/                ← All original images & CV (served as static files)
└── src/
    ├── main.js                 ← App entry point, mounts Vue + imports global CSS
    ├── App.vue                 ← Root component: dark mode state, Vanta, AOS init
    ├── assets/
    │   └── css/
    │       └── style.css       ← Your original CSS, untouched (global styles)
    └── components/
        ├── NavbarComponent.vue ← Fixed header + glass nav + dark mode toggle
        ├── HeroSection.vue     ← Intro, Typewriter effect, social tooltip
        ├── AboutSection.vue    ← About me, details list, CV button
        ├── SkillsSection.vue   ← Skills grid with progress bars (data-driven)
        ├── EducationSection.vue← Education timeline (data-driven)
        ├── ProjectsSection.vue ← Project cards (data-driven)
        ├── WhyHireSection.vue  ← Why Hire Me cards (data-driven)
        ├── FunFactsSection.vue ← Hobbies/fun facts cards (data-driven)
        ├── ContactSection.vue  ← Contact form with Formspree + Vue reactive state
        └── FooterComponent.vue ← Footer with links & social icons
```

---

## 🚀 Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Build for production
npm run build

# 4. Preview production build
npm run preview
```

---




## ✅ Key Vue 3 Concepts Used

- `ref()` — dark mode toggle, form submission state
- `reactive()` — contact form fields object
- `computed()` — navbar glider transform style
- `watch()` — sync active nav item with scroll position
- `onMounted()` — initialize AOS, Vanta, Typewriter, IntersectionObserver
- `v-for` — skills, projects, education, facts, footer links
- `v-model` — contact form inputs
- `defineProps` / `$emit` — parent↔child communication (App ↔ Navbar)
- `defineEmits` — typed emit declarations
# Bopha-s-Portfolio
