<template>
  <header>
    <div class="top d-flex justify-content-center align-items-center">
      <p class="logo pe-4 m-0">Portfolio | Bopha</p>
   <button class="toggle-btn" @click="$emit('toggle-dark-mode')">
  <i :class="isDarkMode ? 'fa fa-sun' : 'fa fa-moon'"></i>
  <span>{{ isDarkMode ? ' Light Mode' : ' Dark Mode' }}</span>
</button>
    </div>

    <nav class="navbar navbar-expand-lg">
      <div class="container-fluid">
        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarNavAltMarkup"
          aria-controls="navbarNavAltMarkup"
          aria-expanded="false"
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarNavAltMarkup">
          <div class="navbar-nav d-flex justify-content-evenly w-100">
            <div class="glass-radio-group">
              <a
                v-for="(item, index) in navItems"
                :key="item.id"
                :href="`#${item.id}`"
                class="glass-option"
                :class="{ active: activeSection === item.id }"
                @click="handleNavClick(item.id, index)"
              >
                <i :class="`bi ${item.icon} me-1`"></i> {{ item.label }}
              </a>
              <div class="glass-glider" :style="gliderStyle"></div>
            </div>
          </div>
        </div>
      </div>
    </nav>
  </header>
</template>

<script setup>
import { ref, watch, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  isDarkMode: Boolean,
  activeSection: String,
})

const emit = defineEmits(['toggle-dark-mode', 'nav-click'])

const navItems = [
  { id: 'link1', icon: 'bi-house-door-fill', label: 'HOME' },
  { id: 'link2', icon: 'bi-person-circle', label: 'ABOUT ME' },
  { id: 'link3', icon: 'bi-lightning-charge-fill', label: 'SKILLS' },
  { id: 'link4', icon: 'bi-mortarboard-fill', label: 'EDUCATION' },
  { id: 'link6', icon: 'bi-folder-fill', label: 'PROJECT' },
  { id: 'link5', icon: 'bi-envelope-fill', label: 'CONTACT ME' },
]

const activeIndex = ref(0)
const isMobile = ref(false)

function checkMobile() {
  isMobile.value = window.innerWidth <= 992
}

onMounted(() => {
  checkMobile()
  window.addEventListener('resize', checkMobile)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkMobile)
})

// Sync glider with activeSection prop
watch(
  () => props.activeSection,
  (newSection) => {
    const idx = navItems.findIndex((item) => item.id === newSection)
    if (idx !== -1) activeIndex.value = idx
  }
)

const gliderStyle = computed(() => {
  if (isMobile.value) {
    return { transform: `translateY(${activeIndex.value * 100}%)` }
  }
  return { transform: `translateX(${activeIndex.value * 100}%)` }
})

function handleNavClick(sectionId, index) {
  activeIndex.value = index
  emit('nav-click', sectionId)
}
</script>

