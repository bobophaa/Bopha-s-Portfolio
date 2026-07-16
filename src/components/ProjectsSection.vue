<template>
  <section id="link6" class="projects-section">
    <h2 class="pj-se"
      data-aos="flip-right"
      data-aos-easing="ease-out-cubic"
      data-aos-duration="1300"
    >
      <span><span>&lt;/</span>Projects <span class="s1">Made</span><span>&gt;</span></span>
    </h2>

    <div class="project-container">
      <div
        v-for="(project, index) in projects"
        :key="project.title"
        class="project-card"
        data-aos="fade-up"
        data-aos-easing="ease-out-cubic"
        :data-aos-duration="700"
        :data-aos-delay="index * 100"
      >
        <!-- Image with overlay badges -->
        <div class="pj-img-wrap">
          <img :src="project.image" :alt="project.title" />
          <div class="pj-overlay-badges">
            <span v-if="project.isTeam" class="pj-team-badge">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
              Team
            </span>
            <span v-else class="pj-solo-badge">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>
              Solo
            </span>
          </div>
        </div>

        <!-- Card body -->
        <div class="pj-body">
          <span class="pj-tag">{{ project.tag }}</span>
          <h3 class="pj-title">{{ project.title }}</h3>
          <p class="pj-desc">{{ project.description }}</p>

          <!-- Tech stack -->
          <div class="pj-tech-stack">
            <span
              v-for="tech in project.techStack"
              :key="tech"
              class="pj-tech-pill"
            >{{ tech }}</span>
          </div>

          <!-- Actions row -->
          <div class="pj-actions">
            <a :href="project.link" target="_blank" class="btn-view">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path><polyline points="15 3 21 3 21 9"></polyline><line x1="10" y1="14" x2="21" y2="3"></line></svg>
              Live Demo
            </a>
            <a v-if="project.github" :href="project.github" target="_blank" class="btn-source">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
              Source
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const projects = [
  {
    title: 'ClinicSync - Clinic Management System',
    tag: 'Full Stack Application',
    description:
      'Clinic management system for patient registration, appointment scheduling, doctor management, and healthcare workflow optimization.',
    image: '/assets/img/image copy 2.png',
    link: 'https://clinic-frontend-lake.vercel.app/',
    isTeam: false,
    techStack: ['TailwindCSS' ,'React JS', 'Laravel', 'MySQL'],
  },
  {
    title: 'StayFinder - Room Rental Platform',
    tag: 'Team Project',
    description:
      'Room rental booking platform that allows users to search, explore, and reserve available accommodations.',
    image: '/assets/img/stayfinder.png',
    link: 'https://stay-finder-project-kappa.vercel.app',
    isTeam: true,
    techStack: ['Vue JS', 'bootstraps'],
  },
  {
    title: 'Pka Romdoul - Restaurant Website',
    tag: 'Frontend Project',
    description:
      'Modern restaurant website with menu display, online table booking, and chef showcase.',
    image: '/assets/img/Screenshot 2025-10-16 at 10.16.26 at night.png',
    link: 'https://restaurant-food-omega.vercel.app/',
    isTeam: false,
    techStack: ['HTML', 'CSS'],
  },
  {
    title: 'SabayTinh - Shopping Platform',
    tag: 'Team Project',
    description:
      'E-commerce platform for buying and selling products with categories and responsive UI.',
    image: '/assets/img/sabay.png',
    link: 'https://sabay-tinh-g4qt.vercel.app/',
    isTeam: true,
    techStack: [ 'bootstrap ', 'JavaScript'],
  },
  {
    title: 'Starie - Fashion Website',
    tag: 'Frontend Project',
    description:
      'Responsive fashion website with product gallery and modern UI design.',
    image: '/assets/img/Screenshot 2025-10-16 at 10.56.21 at night.png',
    link: 'https://store-clothes-xi.vercel.app/',
    isTeam: false,
    techStack: ['HTML', 'CSS', 'JavaScript'],
  },
  {
    title: 'GlowSkin - Skincare Website',
    tag: 'Bootstrap Project',
    description:
      'Minimalist skincare website showcasing natural beauty products with clean UI design.',
    image: '/assets/img/Screenshot 2025-10-17 at 8.37.28 in the evening.png',
    link: 'https://skincare-n9tb.vercel.app/',
    isTeam: false,
    techStack: ['HTML', 'Bootstrap'],
  },
  {
    title: 'Clothes Store UI/UX Design',
    tag: 'Team Design Project',
    description:
      'Figma-based team project focused on modern clothing store UI/UX design.',
    image: '/assets/img/Screenshot 2025-10-20 at 9.16.54 at night.png',
    link: 'https://www.figma.com/proto/953SrYDjDoA20WZCeLUqek/Mini-project-team?node-id=416-7437&p=f&t=WL5UffO8TOhdOUqc-0',
    isTeam: true,
    techStack: ['Figma', 'UI/UX'],
  },
  {
    title: 'LoveSync - Relationship Management App',
    tag: 'CRUD Application',
    description:
      'A relationship management system where users can store partner details, love messages, anniversary dates, and track relationship history.',
    image: '/assets/img/love.png',
    link: 'https://relationship-system-eight.vercel.app/',
    isTeam: false,
    techStack: [ 'bootstrap', 'JavaScript'],
  },
]
</script>