<template>
  <section id="link2" class="about-section">
    <div class="container">
      <!-- Header -->
      <div
        class="about-header"
        data-aos="flip-left"
        data-aos-easing="ease-out-cubic"
        data-aos-duration="1300"
      >
        <h2 class="skills-title">About Me</h2>
        <p class="subtitle">Let's connect and build something amazing.</p>
      </div>

      <!-- Content Grid -->
      <div class="about-content">
        <!-- Left Column: Profile Card -->
        <div class="about-card" data-aos="fade-right" data-aos-duration="1500">
          <div class="avatar-image-wrapper">
            <img
              src="/assets/img/telegram-cloud-photo-size-5-6300858147727412285-y.jpg"
              alt="Hing Chanbopha Profile"
              class="profile-avatar"
            />
          </div>

          <!-- Fixed contrast for dark mode -->
          <h3 class="name">Hing Chanbopha</h3>

          <div class="roles">
            <span class="role">Full-Stack Developer</span>
            <span class="role">UI/UX Designer</span>
          </div>

          <div class="contact-mini">
            <a href="mailto:hingchanbopha4@gmail.com" class="contact-item">
              <i class="fa-solid fa-envelope"></i>
              <span>hingchanbopha4@gmail.com</span>
            </a>
            <a href="tel:+85577454813" class="contact-item">
              <i class="fa-solid fa-phone"></i>
              <span>+855 77 454 813</span>
            </a>
          </div>
        </div>

        <!-- Right Column: Info & Expanded Grid -->
        <div class="about-info" data-aos="fade-left" data-aos-duration="1500">
          <h3 class="section-subtitle">My Professional Background</h3>

          <p class="description">
            I am a Computer Science student and Full-Stack Developer in
            training, passionate about building responsive web applications,
            clean interfaces, and modern digital experiences.
          </p>

          <!-- Quick Stats Counter Row -->
          <div class="about-stats">
            <div class="stat-box">
              <span class="stat-number">CS</span>
              <span class="stat-label">Student</span>
            </div>
            <div class="stat-box">
              <span class="stat-number">10+</span>
              <span class="stat-label">Projects Built</span>
            </div>
            <div class="stat-box">
              <span class="stat-number">100%</span>
              <span class="stat-label">Dedication</span>
            </div>
          </div>

          <!-- Info Cards Grid to fill space -->
          <div class="details-grid">
            <div class="detail-card">
              <div class="icon-wrapper">
                <i class="fa-solid fa-graduation-cap"></i>
              </div>
              <div class="detail-text">
                <strong class="detail-label">Education</strong>
                <span class="detail-value">Computer Science</span>
              </div>
            </div>

            <div class="detail-card">
              <div class="icon-wrapper">
                <i class="fa-solid fa-location-dot"></i>
              </div>
              <div class="detail-text">
                <strong class="detail-label">Location</strong>
                <span class="detail-value">Phnom Penh, Cambodia</span>
              </div>
            </div>

            <div class="detail-card">
              <div class="icon-wrapper">
                <i class="fa-solid fa-code"></i>
              </div>
              <div class="detail-text">
                <strong class="detail-label">Specialty</strong>
                <span class="detail-value">Vue.js & Web Dev</span>
              </div>
            </div>

            <div class="detail-card">
              <div class="icon-wrapper">
                <i class="fa-solid fa-briefcase"></i>
              </div>
              <div class="detail-text">
                <strong class="detail-label">Status</strong>
                <span class="detail-value">Available for Projects</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<style scoped>
.skills-title {
  font-size: clamp(1.8rem, 4vw, 2.6rem);
  font-weight: 800;
  color: var(--text);
  letter-spacing: -0.5px;
  margin: 0 0 10px;
}

.about-section {
  padding: 80px 0;
}

.about-header {
  text-align: center;
  margin-bottom: 50px;
}

/* 2-Column Responsive Grid Layout */
.about-content {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 32px;
  align-items: stretch;
}
/* ... Previous general styles (.about-section, .about-content grid, etc.) ... */

/* Updated Identity Card Styling for Image */
.about-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 32px 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(0, 0, 0, 0.06);
}

/* 
 * Container for the image. Uses padding and background
 * to create a gradient border effect around your photo.
 */
.avatar-image-wrapper {
  width: 100px; /* Adjust size as needed */
  height: 100px;
  border-radius: 50%;

  /* Gradient Border Effect */
  background: linear-gradient(135deg, #4f46e5, #06b6d4);
  padding: 4px; /* Thin border width */

  margin-bottom: 20px;
  display: flex;
  align-items: center;
  justify-content: center;

  /* Adds depth */
  box-shadow: 0 4px 10px rgba(79, 70, 229, 0.2);
}

/* Ensure the image is perfectly round and covers the area */
.profile-avatar {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover; /* Crucial for preventing distortion */
  border: 2px solid #ffffff; /* Inner white border */
}

/* ... Remaining previous styles (.name, .roles, .about-info, details-grid, @media queries) ... */
/* Modern Initials Badge to replace standard image */
.avatar-badge {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: linear-gradient(135deg, #4f46e5, #06b6d4);
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 20px;
}

.about-card .name {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 4px;
}

.about-card .tagline {
  color: #6b7280;
  font-size: 0.95rem;
  margin-bottom: 16px;
}

.roles {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
  margin-bottom: 24px;
}

.role {
  background-color: rgba(79, 70, 229, 0.1);
  color: #4f46e5;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
}

.contact-mini {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: auto;
  padding-top: 20px;
  border-top: 1px solid #f3f4f6;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #4b5563;
  font-size: 0.9rem;
  text-decoration: none;
  transition: color 0.2s ease;
}

.contact-item:hover {
  color: #4f46e5;
}

/* Right Side - Info Section */
.about-info {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.section-subtitle {
  font-size: 1.75rem;
  font-weight: 700;
  margin-bottom: 16px;
}

.description {
  color: #4b5563;
  font-size: 1.05rem;
  line-height: 1.6;
  margin-bottom: 32px;
}

/* Grid for Details items */
.details-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
  list-style: none;
  padding: 0;
  margin: 0;
}

.detail-card {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  background: #f9fafb;
  border-radius: 12px;
}

.icon-wrapper {
  width: 44px;
  height: 44px;
  border-radius: 10px;
  background: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #4f46e5;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
}

.detail-text {
  display: flex;
  flex-direction: column;
}

.detail-label {
  font-size: 0.8rem;
  color: #6b7280;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.detail-value {
  font-weight: 600;
  color: #111827;
  font-size: 0.95rem;
}

/* Responsive Layout Adjustments */
@media (max-width: 992px) {
  .about-content {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 576px) {
  .details-grid {
    grid-template-columns: 1fr;
  }
}
</style>
