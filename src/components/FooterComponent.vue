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
