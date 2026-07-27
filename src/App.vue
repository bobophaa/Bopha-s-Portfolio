<template>
  <div :class="{ 'dark-mode': isDarkMode }">

    <NavbarComponent
      :isDarkMode="isDarkMode"
      :activeSection="activeSection"
      @toggle-dark-mode="toggleDarkMode"
      @nav-click="handleNavClick"
    />

    <HeroSection />
    <AboutSection />
    <SkillsSection />
    <ProjectsSection />
    <EducationSection />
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



function toggleDarkMode() {
  isDarkMode.value = !isDarkMode.value;
  document.body.classList.toggle("dark-mode", isDarkMode.value);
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
