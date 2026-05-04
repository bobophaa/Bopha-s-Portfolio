<template>
  <section id="link6" class="projects-section container">
    <h2
      class="pj-se"
      data-aos="flip-left"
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
        :data-aos="index % 2 === 0 ? 'zoom-in' : 'zoom-out'"
        data-aos-easing="ease-out-cubic"
        :data-aos-duration="1000 + index * 100"
      >
        <img :src="project.image" :alt="project.title" />
        <div class="card-content">
          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>
          <a :href="project.link" class="btn-view" target="_blank">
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
    title: 'Pka Romdoul - Restaurant Website',
    description: 'Modern restaurant web application with an interactive menu, online table booking, and chef showcase.',
    image: '/assets/img/Screenshot 2025-10-16 at 10.16.26 at night.png',
    link: 'https://restaurant-food-omega.vercel.app/',
  },
  {
    title: 'Starie - Fashion Website',
    description: 'Modern, responsive clothing website with product gallery and clean UI.',
    image: '/assets/img/Screenshot 2025-10-16 at 10.56.21 at night.png',
    link: 'https://store-clothes-xi.vercel.app/',
  },
  {
    title: 'GlowSkin - Skincare Website',
    description: 'A modern skincare website showcasing natural beauty products with a soothing and minimalist design.',
    image: '/assets/img/Screenshot 2025-10-17 at 8.37.28 in the evening.png',
    link: 'https://skincare-n9tb.vercel.app/',
  },
  {
    title: 'Clothes store in Figma - Team Project',
    description: 'A modern clothing store website with a focus on teamwork and collaboration.',
    image: '/assets/img/Screenshot 2025-10-20 at 9.16.54 at night.png',
    link: 'https://www.figma.com/proto/953SrYDjDoA20WZCeLUqek/Mini-project-team?node-id=416-7437&p=f&t=WL5UffO8TOhdOUqc-0&scaling=scale-down&content-scaling=fixed&page-id=53%3A305&starting-point-node-id=416%3A7437',
  },{
    title: 'Shopping & Selling Platform - Team Project',
    description: 'A modern e-commerce platform where users can buy and sell products, featuring categories, product listings, and a clean responsive UI.',
    image: '/assets/img/sabay.png',
    link: 'https://sabay-tinh-g4qt.vercel.app/',
  }
]
</script>
