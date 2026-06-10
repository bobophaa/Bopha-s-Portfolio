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

    <div class="skills-grid">
      <div
        v-for="(skill, index) in skills"
        :key="skill.name"
        class="skill-card"
        data-aos="fade-up"
        data-aos-easing="ease-out-cubic"
        :data-aos-duration="600 + index * 100"
      >
        <img :src="skill.logo" :alt="skill.name" :width="skill.width || 70" />
        <h3>{{ skill.name }}</h3>
        <div class="progress-bar">
          <span :style="{ '--width': skill.level }"></span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const skills = [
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
    width: 120,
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

  // New Skills
  {
    name: "React.js",
    logo: "https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg",
    level: "50%",
  },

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
    name: "GitHub",
    logo: "https://cdn.worldvectorlogo.com/logos/github-icon-1.svg",
    level: "70%",
  },
  {
    name: "Postman",
    logo: "https://cdn.worldvectorlogo.com/logos/postman.svg",
    level: "79%",
  },
  { name: "Vercel", logo: "/assets/img/image copy 4.png", level: "70%" },
  { name: "Git", logo: "/assets/img/image copy 5.png", level: "70%" },
  { name: "Figma", logo: "/assets/img/image copy 3.png", level: "65%" },

  // AI Tools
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
];
</script>
