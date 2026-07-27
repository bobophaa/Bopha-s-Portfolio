<template>
  <header class="site-header">
    <div class="header-inner">
      <!-- Mobile Hamburger -->
      <button
        class="navbar-toggler"
        type="button"
        @click="menuOpen = !menuOpen"
      >
        <i class="bi bi-list"></i>
      </button>

      <!-- Logo -->
      <p class="logo">Portfolio | Bopha</p>

      <!-- Desktop Menu -->
      <nav class="desktop-menu">
        <div class="nav-links">
          <a
            v-for="item in navItems"
            :key="item.id"
            :href="`#${item.id}`"
            class="nav-link"
            :class="{ active: activeSection === item.id }"
            @click="handleNavClick(item.id)"
          >
            <i :class="`bi ${item.icon}`"></i>
            {{ item.label }}
          </a>
        </div>
      </nav>

      <!-- Theme Button -->
      <button class="theme-toggle" @click="$emit('toggle-dark-mode')">
        <i :class="isDarkMode ? 'bi bi-sun-fill' : 'bi bi-moon-stars-fill'"></i>
      </button>
    </div>

    <!-- Mobile Menu -->
    <div class="mobile-menu" v-show="menuOpen">
      <a
        v-for="item in navItems"
        :key="item.id"
        :href="`#${item.id}`"
        class="nav-link"
        :class="{ active: activeSection === item.id }"
        @click="
          handleNavClick(item.id);
          menuOpen = false;
        "
      >
        <i :class="`bi ${item.icon}`"></i>
        {{ item.label }}
      </a>
    </div>
  </header>
</template>

<script setup>
import { ref } from "vue";

const menuOpen = ref(false);

defineProps({
  isDarkMode: Boolean,
  activeSection: String,
});

const emit = defineEmits(["toggle-dark-mode", "nav-click"]);

const navItems = [
  { id: "link1", icon: "bi-house-door-fill", label: "Home" },

  { id: "link2", icon: "bi-person-circle", label: "About Me" },

  { id: "link3", icon: "bi-layers-fill", label: "Skills" },

  { id: "link6", icon: "bi-folder-fill", label: "Project" },

  { id: "link4", icon: "bi-mortarboard-fill", label: "Education" },

  { id: "link5", icon: "bi-envelope-fill", label: "Contact Me" },
];

function handleNavClick(sectionId) {
  emit("nav-click", sectionId);
}
</script>

<style scoped>
/* HEADER */

.site-header {
  position: fixed;
  top: 0;
  left: 0;

  width: 100%;

  z-index: 1000;

  background: var(--nav-bg);

  border-bottom: 1px solid var(--border);
}

.header-inner {
  height: 72px;

  max-width: 1240px;

  margin: auto;

  padding: 0 20px;

  display: flex;

  align-items: center;

  justify-content: space-between;

  gap: 30px;
}

.logo {
  margin: 0;

  font-size: 1.2rem;

  font-weight: 800;

  white-space: nowrap;
}

/* DESKTOP MENU */

.desktop-menu {
  flex: 1;
}

.nav-links {
  display: flex;

  justify-content: center;

  align-items: center;

  gap: 6px;
}

.nav-link {
  display: inline-flex;

  align-items: center;

  gap: 8px;

  padding: 11px 20px;

  border-radius: 100px;

  font-size: 0.95rem;

  font-weight: 600;

  color: color-mix(in srgb, var(--text) 65%, transparent);

  text-decoration: none;

  transition: 0.25s;

  white-space: nowrap;
}

.nav-link:hover {
  background: rgba(79, 70, 229, 0.08);

  color: var(--primary);
}

.nav-link.active {
  background: var(--accent-gradient);

  color: white;
}

/* THEME */

.theme-toggle {
  width: 46px;

  height: 46px;

  display: flex;

  align-items: center;

  justify-content: center;

  background: var(--card-bg);

  border: 1px solid var(--border);

  border-radius: 12px;

  color: var(--primary);

  font-size: 1.1rem;

  cursor: pointer;
}

/* MOBILE BUTTON */

.navbar-toggler {
  display: none;

  border: none;

  background: none;

  font-size: 30px;

  color: var(--text);
}

/* MOBILE MENU */

.mobile-menu {
  display: none;
}

/* MOBILE */

@media (max-width: 991px) {
  .header-inner {
    height: 70px;
  }

  .navbar-toggler {
    display: block;
  }

  .desktop-menu {
    display: none;
  }

  .logo {
    font-size: 1.05rem;
  }

  .mobile-menu {
    display: flex;

    flex-direction: column;

    gap: 8px;

    padding: 15px 20px;

    background: var(--nav-bg);

    border-top: 1px solid var(--border);
  }

  .mobile-menu .nav-link {
    padding: 14px 18px;

    border-radius: 12px;
  }

  .theme-toggle {
    width: 42px;

    height: 42px;
  }
}
</style>
