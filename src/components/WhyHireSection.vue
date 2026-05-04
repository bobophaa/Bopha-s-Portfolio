<template>
  <section class="why-hire" id="why-hire">
    <h2
      class="sectionn-title"
      data-aos="fade-down"
      data-aos-duration="1000"
    >
      WHY <span>HIRE</span> ME?
    </h2>
    <p
      class="section-subtitle"
      data-aos="fade-up"
      data-aos-duration="1000"
      data-aos-delay="200"
    >
      Reasons that make me the right fit for your next project
    </p>

    <div class="why-container">
      <div
        v-for="(card, index) in cards"
        :key="card.title"
        class="why-card"
        data-aos="fade-up"
        :data-aos-delay="index * 100"
      >
        <div class="icon-box">
          <i :class="`fas ${card.icon}`"></i>
        </div>
        <h3>{{ card.title }}</h3>
        <p>{{ card.description }}</p>
      </div>
    </div>
  </section>
</template>

<script setup>
const cards = [
  {
    icon: 'fa-lightbulb',
    title: 'Creative Problem Solver',
    description: 'I bring ideas to life with clean, user-focused design and efficient coding that make websites both beautiful and functional.',
  },
  {
    icon: 'fa-rocket',
    title: 'Fast & Reliable',
    description: 'Known for meeting deadlines, I ensure your project is delivered on time with optimized performance and smooth UI/UX flow.',
  },
  {
    icon: 'fa-code',
    title: 'Modern Tech Stack',
    description: 'I build using modern technologies like Vue, JavaScript, and CSS frameworks to deliver scalable and future-ready products.',
  },
  {
    icon: 'fa-handshake',
    title: 'Team-Oriented',
    description: 'I collaborate effectively with designers, developers, and clients to ensure clear communication and top-quality results.',
  },
]
</script>
