<template>
  <section id="link4" class="education">
    <div class="edu-container">
      <h2
        class="section-titlee"
        data-aos="flip-left"
        data-aos-easing="ease-out-cubic"
        data-aos-duration="1300"
      >
        <span>&lt;/My</span> Education &gt;
      </h2>

      <div class="edu-timeline">
        <div
          v-for="(item, index) in educationItems"
          :key="index"
          class="edu-card"
          :class="{ 'edu-card--active': item.active }"
          data-aos="fade-up"
          data-aos-duration="700"
          :data-aos-delay="index * 100"
        >
          <!-- Timeline dot -->
          <div class="edu-dot-col">
            <div class="edu-dot" :class="{ 'edu-dot--active': item.active }">
              <span v-html="item.icon"></span>
            </div>
            <div v-if="index < educationItems.length - 1" class="edu-line"></div>
          </div>

          <!-- Card content -->
          <div class="edu-content">
            <div class="edu-badge-row">
              <span class="edu-type-badge" :class="'edu-type--' + item.type">{{ item.typeLabel }}</span>
              <span class="edu-date-tag">{{ item.date }}</span>
            </div>
            <h3 class="edu-title">{{ item.title }}</h3>
            <div class="edu-institution">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
              <span>{{ item.institution }}</span>
            </div>
          </div>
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
    type: 'degree',
    typeLabel: 'Degree',
    active: true,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10v6M2 10l10-5 10 5-10 5z"></path><path d="M6 12v5c0 1.1 2.7 3 6 3s6-1.9 6-3v-5"></path></svg>`,
  },
  {
    title: 'Full Stack Web Development with Laravel',
    date: 'Mar 03 - May 28, 2026',
    institution: 'National Incubation Center of Cambodia (NICC)',
    type: 'bootcamp',
    typeLabel: 'Bootcamp',
    active: true,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"></polyline><polyline points="8 6 2 12 8 18"></polyline></svg>`,
  },
  {
    title: 'HTML, CSS, JavaScript and Integrated API',
    date: 'Feb 2025 - Present',
    institution: 'Abstract of New Technology (ANT)',
    type: 'course',
    typeLabel: 'Course',
    active: true,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="14" rx="2" ry="2"></rect><line x1="8" y1="21" x2="16" y2="21"></line><line x1="12" y1="17" x2="12" y2="21"></line></svg>`,
  },
  {
    title: 'General English Program',
    date: 'Jul 2024 - Present',
    institution: 'Asia Euro University (AEU)',
    type: 'course',
    typeLabel: 'Course',
    active: true,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><line x1="2" y1="12" x2="22" y2="12"></line><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"></path></svg>`,
  },
  {
    title: 'UX/UI Design',
    date: 'Aug 2025 - Nov 2025',
    institution: 'Online Course',
    type: 'course',
    typeLabel: 'Course',
    active: false,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M12 19l7-7 3 3-7 7-3-3z"></path><path d="M18 13l-1.5-7.5L2 2l3.5 14.5L13 18l5-5z"></path><path d="M2 2l7.586 7.586"></path><circle cx="11" cy="11" r="2"></circle></svg>`,
  },
  {
    title: 'UX/UI Design | Short Course',
    date: 'May 04 - May 17, 2025',
    institution: 'Future Bit',
    type: 'short',
    typeLabel: 'Short Course',
    active: false,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon></svg>`,
  },
  {
    title: 'C, C++ Programming',
    date: 'Jan 06 - Jul 22, 2024',
    institution: 'Energy Technology Engineering Center (ETEC)',
    type: 'course',
    typeLabel: 'Course',
    active: false,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"></path><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"></path></svg>`,
  },
  {
    title: 'Graduated from Grade 12 National Education Program',
    date: '2020 - 2023',
    institution: 'Hun Sen Okong High School',
    type: 'school',
    typeLabel: 'High School',
    active: false,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path><polyline points="9 22 9 12 15 12 15 22"></polyline></svg>`,
  },
  {
    title: 'Graduated from Grade 9 Lower Secondary Education',
    date: '2017 – 2019',
    institution: 'Hun Sen Okong High School',
    type: 'school',
    typeLabel: 'High School',
    active: false,
    icon: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path><polyline points="9 22 9 12 15 12 15 22"></polyline></svg>`,
  },
]
</script>
