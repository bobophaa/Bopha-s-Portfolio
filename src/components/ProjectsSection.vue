<template>
  <section id="link6" class="projects-section">

    <!-- Section Header -->
    <div class="pj-header" data-aos="fade-up" data-aos-duration="700">
      <p class="pj-eyebrow">What I've built</p>
      <h2 class="pj-title-main">Projects Made</h2>
      <p class="pj-subtitle">A feed of real-world projects — click Live Demo to see them in action.</p>
    </div>

    <!-- Post Card Feed -->
    <div class="pj-feed">
      <article
        v-for="(project, index) in projects"
        :key="project.title"
        class="post-card"
        data-aos="fade-up"
        data-aos-easing="ease-out-cubic"
        :data-aos-duration="600"
        :data-aos-delay="index * 80"
      >
        <!-- ── Post Header (like FB post author row) ── -->
        <div class="post-header">
          <div class="post-avatar-wrap">
            <img
              src="/assets/img/telegram-cloud-photo-size-5-6300858147727412285-y.jpg"
              alt="Bopha"
              class="post-avatar"
            />
            <span class="post-avatar-badge">
              <!-- verified dot -->
              <svg width="10" height="10" viewBox="0 0 10 10" fill="none">
                <circle cx="5" cy="5" r="5" fill="#4f46e5"/>
                <path d="M3 5l1.5 1.5L7 3.5" stroke="#fff" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </span>
          </div>
          <div class="post-author-info">
            <!-- Name + Tag on the same line, like FB name · role -->
            <div class="post-name-row">
              <span class="post-author-name">Hing Chanbopha</span>
              <!-- <span class="post-name-dot">·</span> -->
              <!-- <span class="post-tag-badge" :class="'tag--' + project.type">{{ project.tag }}</span> -->
            </div>
            <!-- Sub-line: public indicator -->
            <div class="post-meta-row">
              <span class="post-privacy">
                <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
                Public
              </span>
            </div>
          </div>
          <!-- Team/Solo badge top-right -->
          <span class="post-collab-badge" :class="project.isTeam ? 'collab--team' : 'collab--solo'">
            <svg v-if="project.isTeam" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
            <svg v-else width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
            {{ project.isTeam ? 'Team' : 'Solo' }}
          </span>
        </div>

        <!-- ── Post Caption ── -->
        <div class="post-caption">
          <p>{{ project.description }}</p>
          <div class="post-hashtags">
            <span v-for="tech in project.techStack" :key="tech" class="post-hash">#{{ tech.replace(/\s+/g, '') }}</span>
          </div>
        </div>

        <!-- ── Project Image (shared link preview) ── -->
        <div class="post-media">
          <img :src="project.image" :alt="project.title" loading="lazy" />
          <div class="post-media-overlay">
            <a :href="project.link" target="_blank" rel="noopener noreferrer" class="media-view-btn">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
              Preview
            </a>
          </div>
          <!-- link preview bar below image -->
          <div class="post-link-bar">
            <span class="post-link-domain">{{ getDomain(project.link) }}</span>
            <span class="post-link-title">{{ project.title }}</span>
          </div>
        </div>

        <!-- ── Reaction counts (decorative, like FB) ── -->
        <!-- <div class="post-stats">
          <span class="post-reactions">
            <span class="reaction-emoji">👍</span>
            <span class="reaction-emoji">❤️</span>
            <span class="reaction-emoji">🚀</span>
            <span class="reaction-count">{{ project.likes }}</span>
          </span>
          <span class="post-views">{{ project.views }} views</span>
        </div> -->

        <!-- ── Divider ── -->
        <div class="post-divider"></div>

        <!-- ── Action Buttons (like Like / Comment / Share) ── -->
        <div class="post-actions">
          <a :href="project.link" target="_blank" rel="noopener noreferrer" class="post-action-btn post-action--primary">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
            Live Demo
          </a>
          <a v-if="project.github" :href="project.github" target="_blank" rel="noopener noreferrer" class="post-action-btn post-action--ghost">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
            Source
          </a>
          <button class="post-action-btn post-action--ghost post-action--share" @click="shareProject(project)">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
            Share
          </button>
        </div>
      </article>
    </div>

  </section>
</template>

<script setup>
const projects = [
  {
    title: 'ClinicSync - Clinic Management System',
    tag: 'Full Stack',
    type: 'fullstack',
    description: 'Clinic management system for patient registration, appointment scheduling, doctor management, and healthcare workflow optimization.',
    image: '/assets/img/image copy 2.png',
    link: 'https://clinic-frontend-lake.vercel.app/',
    isTeam: false,
    techStack: ['TailwindCSS', 'ReactJS', 'Laravel', 'MySQL'],
    
  },
  {
    title: 'StayFinder - Room Rental Platform',
    tag: 'Team Project',
    type: 'team',
    description: 'Room rental booking platform that allows users to search, explore, and reserve available accommodations with ease.',
    image: '/assets/img/stayfinder.png',
    link: 'https://stay-finder-project-kappa.vercel.app',
    isTeam: true,
    techStack: ['VueJS', 'Bootstrap'],
    likes: '98',
    views: '876',
  },
  {
    title: 'Pka Romdoul - Restaurant Website',
    tag: 'Frontend',
    type: 'frontend',
    description: 'Modern restaurant website with menu display, online table booking, and chef showcase — pixel-perfect UI.',
    image: '/assets/img/Screenshot 2025-10-16 at 10.16.26 at night.png',
    link: 'https://restaurant-food-omega.vercel.app/',
    isTeam: false,
    techStack: ['HTML', 'CSS'],
    likes: '74',
    views: '540',
  },
  {
    title: 'SabayTinh - Shopping Platform',
    tag: 'Team Project',
    type: 'team',
    description: 'E-commerce platform for buying and selling products with categories, cart, and responsive UI built with a team.',
    image: '/assets/img/sabay.png',
    link: 'https://sabay-tinh-g4qt.vercel.app/',
    isTeam: true,
    techStack: ['Bootstrap', 'JavaScript'],
    likes: '61',
    views: '420',
  },
  {
    title: 'Starie - Fashion Website',
    tag: 'Frontend',
    type: 'frontend',
    description: 'Responsive fashion website with product gallery and modern UI design — clean, minimal, and stylish.',
    image: '/assets/img/Screenshot 2025-10-16 at 10.56.21 at night.png',
    link: 'https://store-clothes-xi.vercel.app/',
    isTeam: false,
    techStack: ['HTML', 'CSS', 'JavaScript'],
    likes: '88',
    views: '690',
  },
  {
    title: 'GlowSkin - Skincare Website',
    tag: 'Bootstrap',
    type: 'frontend',
    description: 'Minimalist skincare website showcasing natural beauty products with a clean, trustworthy UI design.',
    image: '/assets/img/Screenshot 2025-10-17 at 8.37.28 in the evening.png',
    link: 'https://skincare-n9tb.vercel.app/',
    isTeam: false,
    techStack: ['HTML', 'Bootstrap'],
    likes: '53',
    views: '380',
  },
  {
    title: 'Clothes Store UI/UX Design',
    tag: 'Design',
    type: 'design',
    description: 'Figma-based team project focused on modern clothing store UI/UX design with user research and prototyping.',
    image: '/assets/img/Screenshot 2025-10-20 at 9.16.54 at night.png',
    link: 'https://www.figma.com/proto/953SrYDjDoA20WZCeLUqek/Mini-project-team?node-id=416-7437&p=f&t=WL5UffO8TOhdOUqc-0',
    isTeam: true,
    techStack: ['Figma', 'UI/UX'],
    likes: '117',
    views: '950',
  },
  {
    title: 'LoveSync - Relationship Management App',
    tag: 'CRUD App',
    type: 'fullstack',
    description: 'A relationship management system where users can store partner details, love messages, anniversary dates, and track relationship history.',
    image: '/assets/img/love.png',
    link: 'https://relationship-system-eight.vercel.app/',
    isTeam: false,
    techStack: ['Bootstrap', 'JavaScript'],
    likes: '209',
    views: '2.1k',
  },
]

function getDomain(url) {
  try {
    return new URL(url).hostname.replace('www.', '')
  } catch {
    return url
  }
}

function shareProject(project) {
  if (navigator.share) {
    navigator.share({ title: project.title, url: project.link })
  } else {
    navigator.clipboard.writeText(project.link)
    alert('Link copied to clipboard!')
  }
}
</script>

<style scoped>
/* ── Section ── */
.projects-section {
  padding: 90px 20px;
  width: 100%;
}

/* ── Header ── */
.pj-header {
  text-align: center;
  margin-bottom: 48px;
}

.pj-eyebrow {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 2.5px;
  text-transform: uppercase;
  color: var(--primary);
  background: rgba(79, 70, 229, 0.08);
  border: 1px solid rgba(79, 70, 229, 0.2);
  padding: 5px 16px;
  border-radius: 100px;
  margin-bottom: 16px;
}

.pj-title-main {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 800;
  color: var(--text);
  letter-spacing: -0.5px;
  margin: 0 0 12px;
}

.pj-subtitle {
  color: var(--text-gray);
  font-size: 1rem;
  max-width: 480px;
  margin: 0 auto;
  line-height: 1.7;
}

/* ── Feed layout ── */
.pj-feed {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
  max-width: 1100px;
  margin: 0 auto;
}

/* ── Post Card ── */
.post-card {
  background: var(--surface);
  border: 1px solid var(--border-color);
  border-radius: 16px;
  overflow: hidden;
  transition: box-shadow 0.3s ease, transform 0.3s ease;
  display: flex;
  flex-direction: column;
}

.post-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 36px rgba(0,0,0,0.1);
}

/* ── Post Header ── */
.post-header {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 14px 16px 10px;
  position: relative;
}

.post-avatar-wrap {
  position: relative;
  flex-shrink: 0;
}

.post-avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid var(--primary);
  display: block;
}

.post-avatar-badge {
  position: absolute;
  bottom: -1px;
  right: -1px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--surface);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2px;
}

.post-author-info {
  flex: 1;
  min-width: 0;
}

/* ── Name row (name + tag on same line) ── */
.post-name-row {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

.post-author-name {
  font-size: 0.95rem;
  font-weight: 800;
  color: var(--text);
  line-height: 1.2;
  white-space: nowrap;
}

.post-name-dot {
  color: var(--text-gray);
  font-size: 0.82rem;
  line-height: 1;
}

.post-meta-row {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-top: 3px;
}

.post-tag-badge {
  font-size: 0.68rem;
  font-weight: 700;
  padding: 2px 8px;
  border-radius: 100px;
  text-transform: uppercase;
  letter-spacing: 0.4px;
}

.tag--fullstack { background: rgba(79,70,229,0.1); color: #4f46e5; }
.tag--team      { background: rgba(6,182,212,0.1);  color: #06b6d4; }
.tag--frontend  { background: rgba(245,158,11,0.1); color: #d97706; }
.tag--design    { background: rgba(139,92,246,0.1); color: #8b5cf6; }

.post-dot {
  color: var(--text-gray);
  font-size: 0.75rem;
}

.post-privacy {
  display: flex;
  align-items: center;
  gap: 3px;
  font-size: 0.7rem;
  color: var(--text-gray);
}

.post-collab-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 0.7rem;
  font-weight: 700;
  padding: 3px 9px;
  border-radius: 100px;
  margin-left: auto;
  flex-shrink: 0;
}

.collab--team { background: rgba(6,182,212,0.1); color: #06b6d4; }
.collab--solo { background: rgba(79,70,229,0.1); color: #4f46e5; }

/* ── Post Caption ── */
.post-caption {
  padding: 2px 16px 10px;
  text-align: left;
}

.post-caption p {
  font-size: 0.88rem;
  color: var(--text-gray);
  line-height: 1.6;
  margin: 0 0 8px;
  text-align: left;
}

.post-hashtags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.post-hash {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--primary);
  cursor: default;
}

/* ── Post Media ── */
.post-media {
  position: relative;
  overflow: hidden;
}

.post-media img {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}

.post-card:hover .post-media img {
  transform: scale(1.04);
}

.post-media-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.38);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.post-card:hover .post-media-overlay {
  opacity: 1;
}

.media-view-btn {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  background: rgba(255,255,255,0.15);
  border: 1.5px solid rgba(255,255,255,0.6);
  color: #fff;
  padding: 9px 20px;
  border-radius: 100px;
  font-size: 0.82rem;
  font-weight: 700;
  text-decoration: none;
  backdrop-filter: blur(8px);
  transition: background 0.2s ease;
}

.media-view-btn:hover {
  background: rgba(255,255,255,0.28);
}

/* ── Link bar (like FB link preview footer) ── */
.post-link-bar {
  background: var(--bg-color);
  border-top: 1px solid var(--border-color);
  padding: 8px 14px;
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.post-link-domain {
  font-size: 0.65rem;
  font-weight: 600;
  color: var(--text-gray);
  text-transform: uppercase;
  letter-spacing: 0.8px;
}

.post-link-title {
  font-size: 0.82rem;
  font-weight: 700;
  color: var(--text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* ── Reaction Stats ── */
.post-stats {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 16px 4px;
}

.post-reactions {
  display: flex;
  align-items: center;
  gap: 3px;
}

.reaction-emoji {
  font-size: 0.9rem;
}

.reaction-count {
  font-size: 0.78rem;
  color: var(--text-gray);
  margin-left: 4px;
}

.post-views {
  font-size: 0.78rem;
  color: var(--text-gray);
}

/* ── Divider ── */
.post-divider {
  height: 1px;
  background: var(--border-color);
  margin: 4px 16px;
}

/* ── Action Buttons ── */
.post-actions {
  display: flex;
  gap: 4px;
  padding: 6px 10px 12px;
}

.post-action-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  flex: 1;
  padding: 9px 8px;
  border-radius: 8px;
  font-size: 0.82rem;
  font-weight: 700;
  text-decoration: none;
  cursor: pointer;
  border: none;
  transition: background 0.2s ease, color 0.2s ease, transform 0.15s ease;
  font-family: inherit;
}

.post-action-btn:hover {
  transform: translateY(-1px);
}

.post-action--primary {
  background: var(--primary);
  color: #fff;
}

.post-action--primary:hover {
  background: #3730a3;
  color: #fff;
}

.post-action--ghost {
  background: var(--bg-color);
  color: var(--text);
  border: 1px solid var(--border-color);
}

.post-action--ghost:hover {
  background: rgba(79,70,229,0.07);
  border-color: var(--primary);
  color: var(--primary);
}

/* ── Responsive ── */
@media (max-width: 768px) {
  .pj-feed {
    grid-template-columns: 1fr;
  }
}
</style>