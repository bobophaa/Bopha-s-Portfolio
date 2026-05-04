<template>
  <section class="fun-facts" id="fun-facts">
    <h2
      data-aos="flip-left"
      data-aos-duration="1200"
      data-aos-easing="ease-out-cubic"
    >
      &lt; Fun Facts &amp; <span>Hobbies /&gt;</span>
    </h2>

    <div class="facts-container">
      <div
        v-for="(fact, index) in facts"
        :key="fact.title"
        class="fact-card"
        data-aos="fade-up"
        :data-aos-delay="index * 100"
      >
        <i :class="`fas ${fact.icon}`"></i>
        <h3>{{ fact.title }}</h3>
        <p>{{ fact.description }}</p>
      </div>
    </div>
  </section>
</template>

<script setup>
const facts = [
  {
    icon: 'fa-mug-hot',
    title: 'Drink Coffee ☕',
    description: 'Enjoying a perfect cup of coffee to start my day and relax.',
  },
  {
    icon: 'fa-music',
    title: 'Listening to Music 🎵',
    description: 'Music keeps me focused and inspires my creativity throughout the day.',
  },
  {
    icon: 'fa-code',
    title: 'Coding 💻',
    description: 'I love solving problems and creating new projects late at night.',
  },
  {
    icon: 'fa-film',
    title: 'Watching Movies 🎬',
    description: 'Watching movies is my way to relax, learn, and enjoy stories.',
  },
]
</script>
