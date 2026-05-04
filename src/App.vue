<template>
  <div :class="{ 'dark-mode': isDarkMode }">
    <div id="vanta-bg"></div>

    <NavbarComponent
      :isDarkMode="isDarkMode"
      :activeSection="activeSection"
      @toggle-dark-mode="toggleDarkMode"
      @nav-click="handleNavClick"
    />

    <HeroSection />
    <AboutSection />
    <SkillsSection />
    <EducationSection />
    <ProjectsSection />
    <WhyHireSection />
    <FunFactsSection />
    <ContactSection />
    <FooterComponent />
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import NavbarComponent from "./components/NavbarComponent.vue";
import HeroSection from "./components/HeroSection.vue";
import AboutSection from "./components/AboutSection.vue";
import SkillsSection from "./components/SkillsSection.vue";
import EducationSection from "./components/EducationSection.vue";
import ProjectsSection from "./components/ProjectsSection.vue";
import WhyHireSection from "./components/WhyHireSection.vue";
import FunFactsSection from "./components/FunFactsSection.vue";
import ContactSection from "./components/ContactSection.vue";
import FooterComponent from "./components/FooterComponent.vue";

const isDarkMode = ref(false);
const activeSection = ref("link1");

let vantaEffect = null;

const VANTA_DARK = {
  color: 0x818cf8, 
  backgroundColor: 0x000000,
};

const VANTA_LIGHT = {
  color: 0x4f46e5, 
  backgroundColor: 0xf0f4ff, 
};


function initVanta(theme) {
  if (vantaEffect) {
    vantaEffect.destroy();
    vantaEffect = null;
  }

  if (window.VANTA) {
    vantaEffect = window.VANTA.NET({
      el: "#vanta-bg",
      mouseControls: true,
      touchControls: true,
      gyroControls: false,
      minHeight: 200.0,
      minWidth: 200.0,
      scale: 1.0,
      scaleMobile: 1.0,
      maxDistance: 22.0,
      spacing: 18.0,
      points: 12.0,
      color: theme.color,
      backgroundColor: theme.backgroundColor,
    });
  }
}

function toggleDarkMode() {
  isDarkMode.value = !isDarkMode.value;
  document.body.classList.toggle("dark-mode", isDarkMode.value);

  initVanta(isDarkMode.value ? VANTA_DARK : VANTA_LIGHT);
}

function handleNavClick(sectionId) {
  activeSection.value = sectionId;
}

onMounted(() => {
  const isMobile = window.innerWidth <= 768;

  if (window.AOS) {
    if (isMobile) {
      document.querySelectorAll("[data-aos]").forEach((el) => {
        el.removeAttribute("data-aos");
        el.style.opacity = "1";
        el.style.visibility = "visible";
        el.style.transform = "none";
      });
    } else {
      window.AOS.init({
        duration: 800,
        easing: "ease-in-out",
        once: true,
        offset: 100,
      });
    }
  }

  initVanta(VANTA_LIGHT);

  const sections = ["link1", "link2", "link3", "link4", "link6", "link5"];
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeSection.value = entry.target.id;
        }
      });
    },
    { threshold: 0.3 },
  );

  sections.forEach((id) => {
    const el = document.getElementById(id);
    if (el) observer.observe(el);
  });
});
</script>
