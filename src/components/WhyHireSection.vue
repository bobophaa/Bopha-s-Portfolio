<template>
  <section class="why-hire" id="why-hire">
    <h2
      class="sectionn-title"
      data-aos="flip-left"
      data-aos-easing="ease-out-cubic"
      data-aos-duration="1300"
    >
      <span>&lt;/</span>Why <span class="s1">Hire Me</span><span>&gt;</span>
    </h2>
    <p
      class="section-subtitle"
      data-aos="fade-up"
      data-aos-duration="800"
      data-aos-delay="100"
    >
      Reasons that make me the right fit for your next project
    </p>

    <div class="why-container">
      <article
        v-for="(card, index) in cards"
        :key="card.title"
        class="why-card"
        data-aos="fade-up"
        data-aos-easing="ease-out-cubic"
        :data-aos-duration="700"
        :data-aos-delay="index * 100"
      >
        <div class="why-card-top">
          <span class="why-number">{{ card.number }}</span>
          <div class="why-icon" v-html="card.icon"></div>
        </div>
        <h3 class="why-title">{{ card.title }}</h3>
        <p class="why-desc">{{ card.description }}</p>
      </article>
    </div>
  </section>
</template>

<script setup>
const cards = [
  {
    number: '01',
    title: 'Creative Problem Solver',
    description:
      'I bring ideas to life with clean, user-focused design and efficient coding that make websites both beautiful and functional.',
    icon: `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18h6"></path><path d="M10 22h4"></path><path d="M12 2a7 7 0 0 0-4 12.7V17h8v-2.3A7 7 0 0 0 12 2z"></path></svg>`,
  },
  {
    number: '02',
    title: 'Fast & Reliable',
    description:
      'Known for meeting deadlines, I ensure your project is delivered on time with optimized performance and smooth UI/UX flow.',
    icon: `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon></svg>`,
  },
  {
    number: '03',
    title: 'Modern Tech Stack',
    description:
      'I build using modern technologies like Vue, JavaScript, and CSS frameworks to deliver scalable and future-ready products.',
    icon: `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"></polyline><polyline points="8 6 2 12 8 18"></polyline></svg>`,
  },
  {
    number: '04',
    title: 'Team-Oriented',
    description:
      'I collaborate effectively with designers, developers, and clients to ensure clear communication and top-quality results.',
    icon: `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>`,
  },
]
</script>
