<template>
  <section id="link3" class="skills-section">

    <!-- Section Header -->
    <div class="skills-header" data-aos="fade-up" data-aos-duration="700">
      <p class="skills-eyebrow">What I work with</p>
      <h2 class="skills-title">Technical Skills</h2>
      <p class="skills-subtitle">Technologies and tools I use to build modern, scalable products.</p>
    </div>

    <!-- Category Cards -->
    <div class="skills-columns">
      <div
        v-for="(category, ci) in skillCategories"
        :key="category.title"
        class="category-card"
        data-aos="fade-up"
        data-aos-duration="600"
        :data-aos-delay="ci * 80"
      >
        <div class="category-head">
          <span class="category-icon" :style="{ background: category.iconBg, color: category.accentColor }" v-html="category.icon"></span>
          <div>
            <h3 class="category-title">{{ category.title }}</h3>
            <p class="category-desc">{{ category.description }}</p>
          </div>
        </div>

        <div class="skills-list">
          <div v-for="skill in category.skills" :key="skill.name" class="skill-chip">
            <img :src="skill.logo" :alt="skill.name" loading="lazy" class="skill-logo" />
            <span class="skill-name">{{ skill.name }}</span>
          </div>
        </div>
      </div>
    </div>

  </section>
</template>

<script setup>
const skillCategories = [
  {
    title: 'Frontend',
    description: 'Building beautiful, responsive user interfaces',
    accentColor: '#4f46e5',
    iconBg: 'rgba(79, 70, 229, 0.1)',
    icon: `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>`,
    skills: [
      { name: 'HTML5',       logo: 'https://cdn.worldvectorlogo.com/logos/html-1.svg' },
      { name: 'CSS3',        logo: 'https://cdn.worldvectorlogo.com/logos/css-3.svg' },
      { name: 'Bootstrap',   logo: 'https://getbootstrap.com/docs/5.3/assets/brand/bootstrap-logo-shadow.png' },
      { name: 'TailwindCSS', logo: 'https://cdn.worldvectorlogo.com/logos/tailwindcss.svg' },
      { name: 'JavaScript',  logo: 'https://cdn.worldvectorlogo.com/logos/javascript-1.svg' },
      { name: 'Vue.js',      logo: '/assets/img/image.png' },
      { name: 'React.js',    logo: 'https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg' },
    ],
  },
  {
    title: 'Backend',
    description: 'Server-side logic & database solutions',
    accentColor: '#06b6d4',
    iconBg: 'rgba(6, 182, 212, 0.1)',
    icon: `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="8" rx="2"/><rect x="2" y="14" width="20" height="8" rx="2"/><line x1="6" y1="6" x2="6.01" y2="6"/><line x1="6" y1="18" x2="6.01" y2="18"/></svg>`,
    skills: [
      { name: 'PHP',     logo: 'https://raw.githubusercontent.com/devicons/devicon/master/icons/php/php-original.svg' },
      { name: 'Laravel', logo: 'https://cdn.worldvectorlogo.com/logos/laravel-2.svg' },
      { name: 'MySQL',   logo: 'https://cdn.worldvectorlogo.com/logos/mysql-logo-pure.svg' },
      { name: 'Node.js', logo: 'https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg' },
    ],
  },
  {
    title: 'Tools & DevOps',
    description: 'Development workflow & deployment pipelines',
    accentColor: '#f59e0b',
    iconBg: 'rgba(245, 158, 11, 0.1)',
    icon: `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>`,
    skills: [
      { name: 'GitHub',  logo: 'https://cdn.worldvectorlogo.com/logos/github-icon-1.svg' },
      { name: 'Git',     logo: '/assets/img/image copy 5.png' },
      { name: 'Postman', logo: 'https://cdn.worldvectorlogo.com/logos/postman.svg' },
      { name: 'Vercel',  logo: '/assets/img/image copy 4.png' },
      { name: 'Figma',   logo: '/assets/img/image copy 3.png' },
    ],
  },
  {
    title: 'AI Assistants',
    description: 'Leveraging AI tools for productivity & creativity',
    accentColor: '#8b5cf6',
    iconBg: 'rgba(139, 92, 246, 0.1)',
    icon: `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a4 4 0 0 1 4 4v1a3 3 0 0 1 3 3v1a2 2 0 0 1-2 2h-1v3a4 4 0 0 1-8 0v-3H7a2 2 0 0 1-2-2v-1a3 3 0 0 1 3-3V6a4 4 0 0 1 4-4z"/><circle cx="9" cy="10" r="1"/><circle cx="15" cy="10" r="1"/><path d="M9.5 15a3.5 3.5 0 0 0 5 0"/></svg>`,
    skills: [
      { name: 'ChatGPT',        logo: 'https://upload.wikimedia.org/wikipedia/commons/0/04/ChatGPT_logo.svg' },
      { name: 'Claude AI',      logo: 'https://registry.npmmirror.com/@lobehub/icons-static-png/latest/files/dark/claude-color.png' },
      { name: 'GitHub Copilot', logo: 'https://github.githubassets.com/images/modules/site/copilot/copilot.png' },
      { name: 'Gemini',         logo: 'https://upload.wikimedia.org/wikipedia/commons/8/8a/Google_Gemini_logo.svg' },
      { name: 'DeepSeek',       logo: 'https://registry.npmmirror.com/@lobehub/icons-static-png/latest/files/dark/deepseek-color.png' },
      { name: 'Cursor AI',      logo: 'https://www.cursor.com/apple-touch-icon.png' },
    ],
  },
]
</script>

<style scoped>
/* ── Section ── */
.skills-section {
  padding: 90px 20px;
  width: 100%;
  max-width: 1080px;
  margin: 0 auto;
}

/* ── Header ── */
.skills-header {
  text-align: center;
  margin-bottom: 48px;
}

.skills-eyebrow {
  display: inline-block;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 2.5px;
  text-transform: uppercase;
  color: var(--primary);
  background: rgba(79, 70, 229, 0.08);
  border: 1px solid rgba(79, 70, 229, 0.2);
  padding: 4px 14px;
  border-radius: 100px;
  margin-bottom: 16px;
}

.skills-title {
  font-size: clamp(1.8rem, 4vw, 2.6rem);
  font-weight: 800;
  color: var(--text);
  letter-spacing: -0.5px;
  margin: 0 0 10px;
}

.skills-subtitle {
  color: var(--text-gray);
  font-size: 0.95rem;
  max-width: 460px;
  margin: 0 auto;
  line-height: 1.7;
}

/* ── Category grid ── */
.skills-columns {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.category-card {
  background: var(--surface);
  border: 1px solid var(--border-color);
  border-radius: 16px;
  padding: 24px;
}

.category-head {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 18px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--border-color);
}

.category-icon {
  width: 38px;
  height: 38px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.category-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--text);
  margin: 0 0 2px;
}

.category-desc {
  font-size: 0.78rem;
  color: var(--text-gray);
  margin: 0;
}

/* ── Skills list ── */
.skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.skill-chip {
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 8px 14px 8px 10px;
  border-radius: 10px;
  border: 1px solid var(--border-color);
  background: var(--bg-color);
  transition: border-color 0.2s ease, transform 0.2s ease;
}

.skill-chip:hover {
  border-color: var(--primary);
  transform: translateY(-1px);
}

.skill-logo {
  width: 20px;
  height: 20px;
  object-fit: contain;
  flex-shrink: 0;
}

.skill-name {
  font-size: 0.83rem;
  font-weight: 600;
  color: var(--text);
  white-space: nowrap;
}

/* ── Responsive ── */
@media (max-width: 760px) {
  .skills-columns {
    grid-template-columns: 1fr;
  }
}
</style>