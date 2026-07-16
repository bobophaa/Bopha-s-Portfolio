<template>
  <section id="link3" class="skills-section">
    <h2
      class="myti"
      data-aos="flip-right"
      data-aos-easing="ease-out-cubic"
      data-aos-duration="1300"
    >
      <span
        ><span>&lt;/</span>Skill <span class="s1">&amp; Abilities</span
        ><span>&gt;</span></span
      >
    </h2>

    <div class="skills-categories">
      <div
        v-for="(category, catIndex) in skillCategories"
        :key="category.title"
        class="skill-category"
        data-aos="fade-up"
        data-aos-easing="ease-out-cubic"
        :data-aos-duration="600 + catIndex * 200"
      >
        <!-- Category Header -->
        <div class="category-header">
          <div class="category-icon">
            <span v-html="category.icon"></span>
          </div>
          <div class="category-info">
            <h3 class="category-title">{{ category.title }}</h3>
            <p class="category-desc">{{ category.description }}</p>
          </div>

        </div>

        <!-- Skills List -->
        <div class="category-skills">
          <div
            v-for="(skill, index) in category.skills"
            :key="skill.name"
            class="skill-item"
            data-aos="zoom-in"
            :data-aos-delay="index * 80"
            data-aos-duration="400"
          >
            <div class="skill-icon-wrap">
              <img :src="skill.logo" :alt="skill.name" loading="lazy" />
            </div>
            <div class="skill-details">
              <div class="skill-name-row">
                <span class="skill-name">{{ skill.name }}</span>
                <span class="skill-percent">{{ skill.level }}</span>
              </div>
              <div class="skill-bar">
                <div class="skill-bar-fill" :style="{ '--fill-width': skill.level }"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const skillCategories = [
  {
    title: "Frontend",
    description: "Building beautiful user interfaces",
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"></polyline><polyline points="8 6 2 12 8 18"></polyline></svg>`,
    skills: [
      {
        name: "HTML5",
        logo: "https://cdn.worldvectorlogo.com/logos/html-1.svg",
        level: "90%",
      },
      {
        name: "CSS3",
        logo: "https://cdn.worldvectorlogo.com/logos/css-3.svg",
        level: "85%",
      },
      {
        name: "Bootstrap",
        logo: "https://getbootstrap.com/docs/5.3/assets/brand/bootstrap-logo-shadow.png",
        level: "80%",
      },
      {
        name: "TailwindCSS",
        logo: "https://cdn.worldvectorlogo.com/logos/tailwindcss.svg",
        level: "60%",
      },
      {
        name: "JavaScript",
        logo: "https://cdn.worldvectorlogo.com/logos/javascript-1.svg",
        level: "65%",
      },
      { name: "Vue.js", logo: "/assets/img/image.png", level: "65%" },
      {
        name: "React.js",
        logo: "https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg",
        level: "50%",
      },
    ],
  },
  {
    title: "Backend",
    description: "Server-side & database solutions",
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="8" rx="2" ry="2"></rect><rect x="2" y="14" width="20" height="8" rx="2" ry="2"></rect><line x1="6" y1="6" x2="6.01" y2="6"></line><line x1="6" y1="18" x2="6.01" y2="18"></line></svg>`,
    skills: [
      {
        name: "PHP",
        logo: "https://raw.githubusercontent.com/devicons/devicon/master/icons/php/php-original.svg",
        level: "45%",
      },
      {
        name: "Laravel",
        logo: "https://cdn.worldvectorlogo.com/logos/laravel-2.svg",
        level: "50%",
      },
      {
        name: "MySQL",
        logo: "https://cdn.worldvectorlogo.com/logos/mysql-logo-pure.svg",
        level: "55%",
      },
      {
        name: "Node.js",
        logo: "https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg",
        level: "60%",
      },
    ],
  },
  {
    title: "Tools & DevOps",
    description: "Development workflow & deployment",
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"></path></svg>`,
    skills: [
      {
        name: "GitHub",
        logo: "https://cdn.worldvectorlogo.com/logos/github-icon-1.svg",
        level: "70%",
      },
      { name: "Git", logo: "/assets/img/image copy 5.png", level: "70%" },
      {
        name: "Postman",
        logo: "https://cdn.worldvectorlogo.com/logos/postman.svg",
        level: "79%",
      },
      { name: "Vercel", logo: "/assets/img/image copy 4.png", level: "70%" },
      { name: "Figma", logo: "/assets/img/image copy 3.png", level: "65%" },
    ],
  },
  {
    title: "AI Assistants",
    description: "Leveraging AI for productivity",
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a4 4 0 0 1 4 4v1a3 3 0 0 1 3 3v1a2 2 0 0 1-2 2h-1v3a4 4 0 0 1-8 0v-3H7a2 2 0 0 1-2-2v-1a3 3 0 0 1 3-3V6a4 4 0 0 1 4-4z"></path><circle cx="9" cy="10" r="1"></circle><circle cx="15" cy="10" r="1"></circle><path d="M9.5 15a3.5 3.5 0 0 0 5 0"></path></svg>`,
    skills: [
      {
        name: "ChatGPT",
        logo: "https://upload.wikimedia.org/wikipedia/commons/0/04/ChatGPT_logo.svg",
        level: "90%",
      },
      {
        name: "Claude AI",
        logo: "https://registry.npmmirror.com/@lobehub/icons-static-png/latest/files/dark/claude-color.png",
        level: "85%",
      },
      {
        name: "GitHub Copilot",
        logo: "https://github.githubassets.com/images/modules/site/copilot/copilot.png",
        level: "75%",
      },
      {
        name: "Gemini",
        logo: "https://upload.wikimedia.org/wikipedia/commons/8/8a/Google_Gemini_logo.svg",
        level: "80%",
      },
      {
        name: "DeepSeek",
        logo: "https://registry.npmmirror.com/@lobehub/icons-static-png/latest/files/dark/deepseek-color.png",
        level: "70%",
      },
      {
        name: "Cursor AI",
        logo: "https://www.cursor.com/apple-touch-icon.png",
        level: "80%",
      },
      {
        name: "v0",
        logo: "https://v0.dev/apple-touch-icon.png",
        level: "65%",
      },
    ],
  },
];
</script>
