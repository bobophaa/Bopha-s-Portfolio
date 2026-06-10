<template>
  <section id="link4" class="education">
    <div>
      <h2
        class="section-titlee"
        data-aos="flip-left"
        data-aos-easing="ease-out-cubic"
        data-aos-duration="1300"
      >
        <span>&lt;/My</span> Education &gt;
      </h2>

      <div class="education-list">
        <div
          v-for="(item, index) in educationItems"
          :key="index"
          class="education-item"
          data-aos="fade-up"
          data-aos-duration="800"
          :data-aos-delay="(index + 1) * 100"
        >
          <div class="edu-header">
            <h3>{{ item.title }}</h3>
            <span class="edu-date">{{ item.date }}</span>
          </div>
          <p>{{ item.institution }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const educationItems = [
  {
    title: 'Bachelor of Information Technology | Major in Computer Science',
    date: '2024 - Present',
    institution: 'Royal University of Phnom Penh (RUPP)',
  },
  {
    title: 'HTML, CSS, JavaScript and Integrated API',
    date: 'Feb 2025 - Present',
    institution: 'Abstract of New Technology (ANT)',
  },
  {
    title: 'General English Program',
    date: 'Jul 2024 - Present',
    institution: 'Asia Euro University (AEU)',
  },
  {
    title: 'Full Stack Web Development with Laravel',
    date: 'Mar 03 - May 28 , 2026',
    institution: 'National Incubation Center of Cambodia (NICC)',
  },

  {
    title: 'UX/UI design',
    date: 'Aug 2025 - Nov 2025',
    institution: 'Online Course',
  },
  {
    title: 'UX/UI design | Short Course',
    date: 'May 04 - May 17, 2025',
    institution: 'Future bit',
  },
  {
    title: 'C, C++ Programming',
    date: 'Jan 06 - Jul 22, 2024',
    institution: 'Energy Technology Engineering Center (ETEC)',
  },
  {
    title: 'Graduated from Grade 12 National Education Program',
    date: '2020 - 2023',
    institution: 'Hun Sen Okong High School',
  },
  {
    title: 'Graduated from Grade 9 Lower Secondary Education',
    date: '2017 – 2019',
    institution: 'Hun Sen Okong High School',
  },
]
</script>
