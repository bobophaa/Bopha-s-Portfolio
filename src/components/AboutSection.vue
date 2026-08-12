<template>
  <section id="link2" class="about-section">
    <div class="container">

      <!-- Section Label -->
      <div class="section-label" data-aos="fade-up" data-aos-duration="800">
        <span class="label-tag">About Me</span>
      </div>

      <!-- Main Content -->
      <div class="about-grid">

        <!-- Left: Photo -->
        <div class="photo-col" data-aos="fade-right" data-aos-duration="1000" data-aos-delay="100">
          <div class="photo-frame">
            <img
              src="/assets/img/telegram-cloud-photo-size-5-6300858147727412285-y.jpg"
              alt="Hing Chanbopha"
              class="photo"
            />
          </div>
          <div class="photo-badge">
            <span class="badge-dot"></span>
            Available for work
          </div>
        </div>

        <!-- Right: Content -->
        <div class="content-col" data-aos="fade-left" data-aos-duration="1000" data-aos-delay="200">

          <h2 class="about-heading">Hing <span class="highlight">Chanbopha</span></h2>
          <p class="about-bio">
            A Computer Science student and Full-Stack Developer passionate about building
            clean, responsive web applications and modern digital experiences.
          </p>

          <!-- Info List -->
          <ul class="info-list">
            <li class="info-row">
              <i class="fa-solid fa-graduation-cap info-icon"></i>
              <span class="info-label">Education</span>
              <span class="info-value">Computer Science</span>
            </li>
            <li class="info-row">
              <i class="fa-solid fa-location-dot info-icon"></i>
              <span class="info-label">Location</span>
              <span class="info-value">Phnom Penh, Cambodia</span>
            </li>
            <li class="info-row">
              <i class="fa-solid fa-code info-icon"></i>
              <span class="info-label">Specialty</span>
              <span class="info-value">Vue.js & Web Dev</span>
            </li>
            <li class="info-row">
              <i class="fa-solid fa-envelope info-icon"></i>
              <span class="info-label">Email</span>
              <a href="mailto:hingchanbopha4@gmail.com" class="info-value info-link">hingchanbopha4@gmail.com</a>
            </li>
          </ul>

          <!-- Stats -->
          <div class="stats-row">
            <div class="stat">
              <span class="stat-num">10+</span>
              <span class="stat-txt">Projects</span>
            </div>
            <div class="stat-divider"></div>
            <div class="stat">
              <span class="stat-num">CS</span>
              <span class="stat-txt">Degree</span>
            </div>
            <div class="stat-divider"></div>
            <div class="stat">
              <span class="stat-num">100%</span>
              <span class="stat-txt">Dedicated</span>
            </div>
          </div>

        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* ─── Section ─────────────────────────────────────── */
.about-section {
  padding: 100px 0 80px;
}

/* ─── Label ───────────────────────────────────────── */
.section-label {
  margin-bottom: 48px;
  text-align: center;
}

.label-tag {
  display: inline-block;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--primary);
  background: rgba(79, 70, 229, 0.08);
  border: 1px solid rgba(79, 70, 229, 0.18);
  padding: 6px 18px;
  border-radius: 100px;
}

body.dark-mode .label-tag {
  background: rgba(129, 140, 248, 0.1);
  border-color: rgba(129, 140, 248, 0.25);
  color: var(--primary);
}

/* ─── Grid ────────────────────────────────────────── */
.about-grid {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: 64px;
  align-items: center;
}

/* ─── Photo Column ────────────────────────────────── */
.photo-col {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
}

.photo-frame {
  width: 240px;
  height: 240px;
  border-radius: 24px;
  overflow: hidden;
  position: relative;
  box-shadow: 0 20px 60px rgba(79, 70, 229, 0.12);
}

.photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.photo-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--text-gray);
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 6px 14px;
  border-radius: 100px;
}

body.dark-mode .photo-badge {
  background: var(--card-bg);
}

.badge-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 0 3px rgba(34, 197, 94, 0.2);
  animation: pulse 2s ease infinite;
}

@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 3px rgba(34, 197, 94, 0.2); }
  50%       { box-shadow: 0 0 0 6px rgba(34, 197, 94, 0.08); }
}

/* ─── Content Column ──────────────────────────────── */
.content-col {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.about-heading {
  font-size: clamp(2rem, 4vw, 2.8rem);
  font-weight: 800;
  color: var(--text);
  line-height: 1.15;
  margin: 0;
}

.highlight {
  background: var(--accent-light);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.about-bio {
  font-size: 1.05rem;
  line-height: 1.75;
  color: var(--text-gray);
  margin: 0;
  max-width: 480px;
}

/* ─── Info List ───────────────────────────────────── */
.info-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0;
  border: 1px solid var(--border);
  border-radius: 16px;
  overflow: hidden;
}

.info-row {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 18px;
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  transition: background 0.2s ease;
}

.info-row:last-child {
  border-bottom: none;
}

.info-row:hover {
  background: rgba(79, 70, 229, 0.03);
}

body.dark-mode .info-row {
  background: var(--card-bg);
}

body.dark-mode .info-row:hover {
  background: rgba(129, 140, 248, 0.05);
}

.info-icon {
  font-size: 0.95rem;
  color: var(--primary);
  width: 18px;
  text-align: center;
  flex-shrink: 0;
}

.info-label {
  font-size: 0.82rem;
  color: var(--text-gray);
  min-width: 80px;
  flex-shrink: 0;
}

.info-value {
  font-size: 0.92rem;
  font-weight: 600;
  color: var(--text);
}

.info-link {
  color: var(--primary);
  text-decoration: none;
  transition: opacity 0.2s;
}

.info-link:hover {
  opacity: 0.75;
}

/* ─── Stats Row ───────────────────────────────────── */
.stats-row {
  display: flex;
  align-items: center;
  gap: 24px;
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.stat-num {
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--text);
  line-height: 1;
}

.stat-txt {
  font-size: 0.78rem;
  color: var(--text-gray);
  font-weight: 500;
  letter-spacing: 0.5px;
  text-transform: uppercase;
}

.stat-divider {
  width: 1px;
  height: 36px;
  background: var(--border);
  flex-shrink: 0;
}

/* ─── Responsive ──────────────────────────────────── */
@media (max-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .photo-col {
    flex-direction: row;
    gap: 20px;
    align-items: flex-start;
  }

  .photo-frame {
    width: 110px;
    height: 110px;
    border-radius: 16px;
    flex-shrink: 0;
  }

  .photo-badge {
    display: none;
  }
}

@media (max-width: 576px) {
  .about-section {
    padding: 70px 0 60px;
  }

  .photo-col {
    flex-direction: column;
    align-items: center;
  }

  .photo-frame {
    width: 160px;
    height: 160px;
  }

  .photo-badge {
    display: inline-flex;
  }

  .stats-row {
    gap: 16px;
  }

  .stat-num {
    font-size: 1.3rem;
  }

  .about-bio {
    font-size: 0.97rem;
  }
}
</style>
