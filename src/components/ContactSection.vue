<template>
  <section id="link5">
    <div class="container">
      <!-- Section Header -->
      <div class="mysection-title">
        <h2 data-aos="fade-down" data-aos-duration="1000" data-aos-delay="100">
          &lt;/Get<span style="color:#6366f1;">In</span> Touch&gt;
        </h2>
        <p data-aos="fade-up" data-aos-duration="1000" data-aos-delay="300">
          Let's connect and build something amazing.
        </p>
      </div>

      <!-- Contact Form -->
      <section class="contact-section" id="contact">
        <h2
          class="msection-title"
          data-aos="fade-down"
          data-aos-duration="1000"
        >
          We'd love to hear from you!
        </h2>
        <p
          class="section-subtitle"
          data-aos="fade-down"
          data-aos-duration="1000"
          data-aos-delay="200"
        >
          Have a question or want to work together? Feel free to send a message!
        </p>

        <form
          class="contact-form"
          data-aos="fade-up"
          data-aos-duration="1000"
          data-aos-delay="400"
          @submit.prevent="handleSubmit"
        >
          <div class="form-group" data-aos="fade-right" data-aos-duration="800" data-aos-delay="500">
            <input
              v-model="form.name"
              type="text"
              name="name"
              placeholder="Your Name"
              required
            />
          </div>

          <div class="form-group" data-aos="fade-right" data-aos-duration="800" data-aos-delay="600">
            <input
              v-model="form.email"
              type="email"
              name="email"
              placeholder="Your Email"
              required
            />
          </div>

          <div class="form-group" data-aos="fade-right" data-aos-duration="800" data-aos-delay="700">
            <textarea
              v-model="form.message"
              name="message"
              rows="5"
              placeholder="Your Message"
              required
            ></textarea>
          </div>

          <button
            type="submit"
            class="btnn"
            :disabled="isSubmitting"
            data-aos="zoom-in"
            data-aos-duration="800"
            data-aos-delay="800"
          >
            {{ isSubmitting ? 'Sending...' : 'Send Message' }}
          </button>

          <p
            v-if="statusMessage"
            :style="{ color: statusColor, marginTop: '20px', textAlign: 'center', fontWeight: 'bold' }"
          >
            {{ statusMessage }}
          </p>
        </form>
      </section>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const form = reactive({ name: '', email: '', message: '' })
const isSubmitting = ref(false)
const statusMessage = ref('')
const statusColor = ref('#fff')

async function handleSubmit() {
  isSubmitting.value = true
  statusMessage.value = 'Sending...'
  statusColor.value = '#fff'

  const data = new FormData()
  data.append('name', form.name)
  data.append('email', form.email)
  data.append('message', form.message)

  try {
    const response = await fetch('https://formspree.io/f/xvzbkdry', {
      method: 'POST',
      body: data,
      headers: { Accept: 'application/json' },
    })

    if (response.ok) {
      statusMessage.value = 'Thanks! Your message has been sent successfully.'
      statusColor.value = '#28a745'
      form.name = ''
      form.email = ''
      form.message = ''
    } else {
      const json = await response.json()
      statusMessage.value = json.errors
        ? json.errors.map((e) => e.message).join(', ')
        : 'Oops! There was a problem submitting your form.'
      statusColor.value = '#dc3545'
    }
  } catch {
    statusMessage.value = 'Oops! There was a problem connecting to the server.'
    statusColor.value = '#dc3545'
  } finally {
    isSubmitting.value = false
  }
}
</script>
