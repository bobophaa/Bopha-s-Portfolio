<template>
  <section class="fun-facts" id="fun-facts">
    <h2
      data-aos="flip-left"
      data-aos-duration="1200"
      data-aos-easing="ease-out-cubic"
    >
      <span>&lt;/</span>Fun Facts <span class="s1">&amp; Hobbies</span><span>&gt;</span>
    </h2>
    <p
      class="facts-subtitle"
      data-aos="fade-up"
      data-aos-duration="800"
      data-aos-delay="100"
    >
      A few things that keep me inspired outside of work
    </p>

    <div class="facts-container">
      <article
        v-for="(fact, index) in facts"
        :key="fact.title"
        class="fact-card"
        data-aos="fade-up"
        data-aos-easing="ease-out-cubic"
        :data-aos-duration="700"
        :data-aos-delay="index * 100"
      >
        <div class="fact-icon" v-html="fact.icon"></div>
        <div class="fact-body">
          <h3 class="fact-title">{{ fact.title }}</h3>
          <p class="fact-desc">{{ fact.description }}</p>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
const facts = [
  {
    title: 'Drink Coffee',
    description: 'Enjoying a perfect cup of coffee to start my day and relax.',
    icon: `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8h1a4 4 0 0 1 0 8h-1"></path><path d="M2 8h16v9a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4V8z"></path><line x1="6" y1="1" x2="6" y2="4"></line><line x1="10" y1="1" x2="10" y2="4"></line><line x1="14" y1="1" x2="14" y2="4"></line></svg>`,
  },
  {
    title: 'Listening to Music',
    description: 'Music keeps me focused and inspires my creativity throughout the day.',
    icon: `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18V5l12-2v13"></path><circle cx="6" cy="18" r="3"></circle><circle cx="18" cy="16" r="3"></circle></svg>`,
  },
  {
    title: 'Coding',
    description: 'I love solving problems and creating new projects late at night.',
    icon: `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"></polyline><polyline points="8 6 2 12 8 18"></polyline></svg>`,
  },
  {
    title: 'Watching Movies',
    description: 'Watching movies is my way to relax, learn, and enjoy stories.',
    icon: `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="2.18" ry="2.18"></rect><line x1="7" y1="2" x2="7" y2="22"></line><line x1="17" y1="2" x2="17" y2="22"></line><line x1="2" y1="12" x2="22" y2="12"></line><line x1="2" y1="7" x2="7" y2="7"></line><line x1="2" y1="17" x2="7" y2="17"></line><line x1="17" y1="17" x2="22" y2="17"></line><line x1="17" y1="7" x2="22" y2="7"></line></svg>`,
  },
]
</script>
