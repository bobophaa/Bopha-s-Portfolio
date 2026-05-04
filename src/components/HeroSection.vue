<template>
  <section id="link1" class="intro">
    <div class="container">
      <div class="row">
        <!-- Left: Text & Typewriter -->
        <div
          class="col-6 title"
          data-aos="zoom-in"
          data-aos-easing="linear"
          data-aos-duration="1000"
        >
          <h1>Hi, I'm Bopha.</h1>
          <h2>NICE TO MEET YOU — WELCOME TO MY PORTFOLIO!</h2>

          <!-- Typewriter target -->
          <div id="typewriter-target"></div>

          <div class="sub-info">
            <p>
              I enjoy turning ideas into reality through beautiful
              <strong>Websites</strong> and powerful
              <strong>Web Applications</strong>.<br />
              Coding isn't just work for me — it's my creative outlet, where I
              keep learning, improving, and bringing projects to life.
            </p>

            <!-- Contact Me tooltip button -->
            <div class="tooltip-container mt-3">
              <div class="button-content">
                <span class="text">CONTACT ME</span>
                <svg
                  class="share-icon"
                  xmlns="http://www.w3.org/2000/svg"
                  viewBox="0 0 24 24"
                  width="24"
                  height="24"
                >
                  <path
                    d="M18 16.08c-.76 0-1.44.3-1.96.77L8.91 12.7c.05-.23.09-.46.09-.7s-.04-.47-.09-.7l7.05-4.11c.54.5 1.25.81 2.04.81 1.66 0 3-1.34 3-3s-1.34-3-3-3-3 1.34-3 3c0 .24.04.47.09.7L8.04 9.81C7.5 9.31 6.79 9 6 9c-1.66 0-3 1.34-3 3s1.34 3 3 3c.79 0 1.5-.31 2.04-.81l7.12 4.16c-.05.21-.08.43-.08.65 0 1.61 1.31 2.92 2.92 2.92s2.92-1.31 2.92-2.92c0-1.61-1.31-2.92-2.92-2.92zM18 4c.55 0 1 .45 1 1s-.45 1-1 1-1-.45-1-1 .45-1 1-1zM6 13c-.55 0-1-.45-1-1s.45-1 1-1 1 .45 1 1-.45 1-1 1zm12 7.02c-.55 0-1-.45-1-1s.45-1 1-1 1 .45 1 1-.45 1-1 1z"
                  ></path>
                </svg>
              </div>

              <div class="tooltip-content">
                <div class="social-icons">
                  <a href="#" class="social-icon twitter">
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24">
                      <path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z"/>
                    </svg>
                  </a>
                  <a href="https://www.facebook.com/share/1YUdB5YySw/?mibextid=wwXIfr" class="social-icon facebook" target="_blank">
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24">
                      <path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/>
                    </svg>
                  </a>
                  <a href="#" class="social-icon linkedin">
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24">
                      <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                    </svg>
                  </a>
                  <a href="https://instagram.com/yourusername" class="social-icon instagram" target="_blank">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">
                      <path d="M7 2C4.243 2 2 4.243 2 7v10c0 2.757 2.243 5 5 5h10c2.757 0 5-2.243 5-5V7c0-2.757-2.243-5-5-5H7zm10 2c1.654 0 3 1.346 3 3v10c0 1.654-1.346 3-3 3H7c-1.654 0-3-1.346-3-3V7c0-1.654 1.346-3 3-3h10zm-5 3a5 5 0 100 10 5 5 0 000-10zm0 2a3 3 0 110 6 3 3 0 010-6zm4.5-2a1.5 1.5 0 100 3 1.5 1.5 0 000-3z"/>
                    </svg>
                  </a>
                  <a href="https://t.me/yourusername" class="social-icon telegram" target="_blank">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">
                      <path d="M9.999 16.2L9.965 19c.351 0 .503-.151.688-.332l1.653-1.584 3.421 2.497c.627.348 1.073.166 1.229-.58l2.22-10.391c.204-.927-.335-1.288-.937-1.056L4.49 10.662c-.902.35-.887.838-.153 1.061l3.562 1.112 8.26-5.2c.39-.265.747-.119.454.17l-6.074 5.977z"/>
                    </svg>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right: Hero Image -->
        <div
          class="col-6"
          data-aos="zoom-out"
          data-aos-easing="linear"
          data-aos-duration="1000"
        >
          <div class="hero-img">
            <div class="img-wrapper">
              <img
                src="/assets/img/telegram-cloud-photo-size-5-6300858147727412285-y.jpg"
                alt="Bopha"
              />
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted } from 'vue'

onMounted(() => {
  // Initialize Typewriter
  if (window.Typewriter) {
    const app = document.getElementById('typewriter-target')
    if (app) {
      const typewriter = new window.Typewriter(app, { loop: true })
      typewriter
        .typeString('I am a Web Developer')
        .pauseFor(2500)
        .deleteAll()
        .typeString('Web Designer')
        .pauseFor(2500)
        .deleteAll()
        .typeString('<strong>FrontEnd Developer</strong>')
        .pauseFor(2500)
        .start()
    }
  }
})
</script>
