<template>
  <section id="link6" class="projects-section">
    <h2 class="pj-se">
      <span><span>&lt;/</span>Projects <span class="s1">Made</span><span>&gt;</span></span>
    </h2>

    <div class="project-container">
      <div
        v-for="(project, index) in projects"
        :key="project.title"
        class="project-card"
        :data-aos="index % 2 === 0 ? 'zoom-in' : 'zoom-out'"
        data-aos-easing="ease-out-cubic"
        :data-aos-duration="1000 + index * 100"
      >
        <img :src="project.image" :alt="project.title" />

        <div class="card-content">
          <span class="tag">{{ project.tag }}</span>

          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>

          <a :href="project.link" target="_blank" class="btn-view">
            <i class="fa fa-eye"></i> View Project
          </a>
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
  },
  {
    title: 'StayFinder - Room Rental Platform',
    tag: 'Team Project',
    description:
      'Room rental booking platform that allows users to search, explore, and reserve available accommodations.',
    image: '/assets/img/stayfinder.png',
    link: 'https://stay-finder-project-kappa.vercel.app',
  },
  {
    title: 'Pka Romdoul - Restaurant Website',
    tag: 'Frontend Project',
    description:
      'Modern restaurant website with menu display, online table booking, and chef showcase.',
    image: '/assets/img/Screenshot 2025-10-16 at 10.16.26 at night.png',
    link: 'https://restaurant-food-omega.vercel.app/',
  },
  {
    title: 'SabayTinh - Shopping Platform',
    tag: 'Team Project',
    description:
      'E-commerce platform for buying and selling products with categories and responsive UI.',
    image: '/assets/img/sabay.png',
    link: 'https://sabay-tinh-g4qt.vercel.app/',
  },
  {
    title: 'Starie - Fashion Website',
    tag: 'Frontend Project',
    description:
      'Responsive fashion website with product gallery and modern UI design.',
    image: '/assets/img/Screenshot 2025-10-16 at 10.56.21 at night.png',
    link: 'https://store-clothes-xi.vercel.app/',
  },
  {
    title: 'GlowSkin - Skincare Website',
    tag: 'Bootstrap Project',
    description:
      'Minimalist skincare website showcasing natural beauty products with clean UI design.',
    image: '/assets/img/Screenshot 2025-10-17 at 8.37.28 in the evening.png',
    link: 'https://skincare-n9tb.vercel.app/',
  },
  {
    title: 'Clothes Store UI/UX Design',
    tag: 'Team Design Project',
    description:
      'Figma-based team project focused on modern clothing store UI/UX design.',
    image: '/assets/img/Screenshot 2025-10-20 at 9.16.54 at night.png',
    link: 'https://www.figma.com/proto/953SrYDjDoA20WZCeLUqek/Mini-project-team?node-id=416-7437&p=f&t=WL5UffO8TOhdOUqc-0',
  },
  {
    title: 'LoveSync - Relationship Management App',
    tag: 'CRUD Application',
    description:
      'A relationship management system where users can store partner details, love messages, anniversary dates, and track relationship history.',
    image: '/assets/img/love.png',
    link: 'https://relationship-system-eight.vercel.app/',
  },
]
</script>