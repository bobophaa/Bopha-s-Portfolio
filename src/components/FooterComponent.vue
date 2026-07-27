<template>
  <footer class="footer">
    <div class="footer-container">

      <!-- Brand -->
      <div class="footer-col brand">
        <h2>Bopha Portfolio</h2>
        <p>
          Thank you for visiting my portfolio. Let's connect and create
          something amazing together.
        </p>
        <div class="social-iconss">
          <a v-for="social in socialLinks" :key="social.icon" :href="social.href" target="_blank">
            <i :class="`fab ${social.icon}`"></i>
          </a>
        </div>
      </div>

      <!-- Services -->
      <div class="footer-col">
        <h3>Services</h3>
        <ul>
          <li v-for="service in services" :key="service">
            <a href="#">{{ service }}</a>
          </li>
        </ul>
      </div>

      <!-- Quick Links -->
      <div class="footer-col">
        <h3>Quick Links</h3>
        <ul>
          <li v-for="link in quickLinks" :key="link.label">
            <a :href="link.href">{{ link.label }}</a>
          </li>
        </ul>
      </div>

      <!-- Contact Info -->
      <div class="footer-col contact">
        <h3>Contact Info</h3>
        <p><i class="fas fa-phone"></i> +855 77 454 813</p>
        <p><i class="fas fa-envelope"></i> hingchanbopha4@gmail.com</p>
        <p><i class="fas fa-map-marker-alt"></i> Phnom Penh, Cambodia</p>
      </div>
    </div>

    <div class="footer-bottom">
      <p>© 2025 Bopha Portfolio | Designed with ❤️ by Hing Chanbopha</p>
    </div>
  </footer>
</template>

<script setup>
const socialLinks = [
  { icon: 'fa-facebook-f',     href: 'https://www.facebook.com/share/1YUdB5YySw/?mibextid=wwXIfr' },
  { icon: 'fa-telegram-plane', href: 'https://t.me/bobophaa007' },
  { icon: 'fa-linkedin-in',    href: 'https://www.linkedin.com/in/hing-chanbopha-0a527a38b/?skipRedirect=true' },
  { icon: 'fa-instagram',      href: 'https://www.instagram.com/bobophaa007/?hl=en' },
]

const services = ['Web Design', 'Web Development', 'UI/UX Design', 'Portfolio Website']

const quickLinks = [
  { label: 'Home',       href: '#link1' },
  { label: 'About Me',   href: '#link2' },
  { label: 'Skills',     href: '#link3' },
  { label: 'Education',  href: '#link4' },
  { label: 'Contact',    href: '#link5' },
]
</script>

<style scoped>
.footer {
  border-top: 1px solid var(--border-color);
  padding: 64px 20px 0;
  background: var(--bg-color);
}

.footer-container {
  max-width: 1080px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1.6fr 1fr 1fr 1.2fr;
  gap: 40px;
  padding-bottom: 48px;
}

/* ── Column base ── */
.footer-col h2 {
  font-size: 1.15rem;
  font-weight: 800;
  color: var(--text);
  margin: 0 0 14px;
  letter-spacing: -0.3px;
}

.footer-col h3 {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--text);
  text-transform: uppercase;
  letter-spacing: 1px;
  margin: 0 0 18px;
}

.footer-col p {
  font-size: 0.88rem;
  color: var(--text-gray);
  line-height: 1.7;
  margin: 0;
}

.footer-col ul {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-col ul a {
  font-size: 0.88rem;
  color: var(--text-gray);
  text-decoration: none;
  transition: color 0.2s ease;
}

.footer-col ul a:hover {
  color: var(--primary);
}

/* ── Brand column ── */
.brand p {
  max-width: 320px;
  margin-bottom: 22px;
}

.social-iconss {
  display: flex;
  gap: 10px;
}

.social-iconss a {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-gray);
  font-size: 0.85rem;
  text-decoration: none;
  transition: border-color 0.2s ease, color 0.2s ease, transform 0.2s ease;
}

.social-iconss a:hover {
  border-color: var(--primary);
  color: var(--primary);
  transform: translateY(-2px);
}

/* ── Contact column ── */
.contact p {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
}

.contact p i {
  width: 16px;
  color: var(--primary);
  flex-shrink: 0;
}

/* ── Bottom bar ── */
.footer-bottom {
  border-top: 1px solid var(--border-color);
  padding: 20px 0;
  text-align: center;
}

.footer-bottom p {
  font-size: 0.8rem;
  color: var(--text-gray);
  margin: 0;
}

/* ── Responsive ── */
@media (max-width: 860px) {
  .footer-container {
    grid-template-columns: repeat(2, 1fr);
    gap: 36px 24px;
  }
}

@media (max-width: 540px) {
  .footer-container {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .brand p {
    max-width: none;
  }
}
</style>