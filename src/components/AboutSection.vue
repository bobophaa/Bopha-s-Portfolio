<template>
  <section id="link2" class="Mybg">
    <div>
    <div
  class="about-header"
  data-aos="flip-left"
  data-aos-easing="ease-out-cubic"
  data-aos-duration="1300"
>

  <h2 class="titlebg">About Me</h2>
  <p class="subtitle">Let's connect and build something amazing.</p>
</div>

      <div class="about-content">
        <!-- Left: Image -->
        <div
          class="about-image"
          data-aos="fade-up-right"
          data-aos-easing="ease-out-cubic"
          data-aos-duration="2000"
        >
          <img
            src="/assets/img/telegram-cloud-photo-size-5-6161417752376624064-y.jpg"
            alt="Bopha"
          />
          <p class="username">@hingchanbopha4@gmail.com</p>
        </div>

        <!-- Right: Info -->
        <div
          class="about-info"
          data-aos="fade-up-left"
          data-aos-easing="ease-out-cubic"
          data-aos-duration="2000"
        >
          <h3>My Professional Background</h3>
          <span class="role me-3">Fullstack Developer</span>
          <span class="role">UI/UX Designer </span>
          <p>
            I am a dedicated Computer Science student and an aspiring Web
            Developer, passionate about crafting responsive, user-centric
            websites and exploring modern web technologies.
          </p>

          <ul class="details">
            <li v-for="detail in details" :key="detail.label">
              <i :class="detail.icon"></i>
              <strong>{{ detail.label }}:</strong> {{ detail.value }}
            </li>
          </ul>

          <div class="contact">
            <p><strong>Email:</strong> hingchanbopha4@gmail.com</p>
            <p><strong>Phone:</strong> +855 77 454 813</p>
          </div>

          <div class="buttons" style="margin-top: 2rem">
            <!-- <a
              href="/assets/img/HingChanbopha's CV.pdf"
              class="btn primary"
              download
            >
              <i class="fas fa-download"></i> Download CV
            </a> -->
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const details = [
  { icon: "fa-solid fa-cake-candles", label: "Born", value: "2007" },
  {
    icon: "fa-solid fa-location-dot",
    label: "From",
    value: "Phnom Penh, Cambodia",
  },
  {
    icon: "fa-solid fa-graduation-cap",
    label: "University",
    value: "Royal University of Phnom Penh",
  },
  {
    icon: "fa-solid fa-laptop-code",
    label: "Major",
    value: "Computer Science",
  },
];
</script>
