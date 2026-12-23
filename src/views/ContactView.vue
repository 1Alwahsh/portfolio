<script setup>
import { computed, ref } from 'vue'

const name = ref('')
const email = ref('')
const message = ref('')
const submitted = ref(false)

const mailtoLink = computed(() => {
  const subject = encodeURIComponent(`Portfolio hello from ${name.value}`)
  const body = encodeURIComponent(`${message.value}\n\nFrom: ${name.value}\nEmail: ${email.value}`)
  return `mailto:1alwahsh@gmail.com?subject=${subject}&body=${body}`
})

function prepareEmail() {
  submitted.value = true
}
</script>

<template>
  <section class="view contact-view">
    <div class="view-heading">
      <div>
        <p class="eyebrow"><span class="prompt-mark">&gt;</span> Let’s make something</p>
        <h1 class="page-title">Say <span>hello</span></h1>
      </div>
      <p class="heading-note">Have a project or just want to connect?</p>
    </div>

    <div class="contact-layout">
      <div class="contact-form-panel">
        <p class="section-kicker">01 <span>/</span> YOUR MESSAGE</p>
        <p class="contact-intro">I’d love to hear from you. Fill in the form and preview your message as you type.</p>

        <form class="contact-form" @submit.prevent="prepareEmail" @input="submitted = false">
          <label for="contact-name">Name <span>*</span></label>
          <input id="contact-name" v-model="name" name="name" type="text" placeholder="How should I call you?" required autocomplete="name" />

          <label for="contact-email">Email <span>*</span></label>
          <input id="contact-email" v-model="email" name="email" type="email" placeholder="you@example.com" required autocomplete="email" />

          <label for="contact-message">Message <span>*</span></label>
          <textarea id="contact-message" v-model="message" name="message" rows="5" placeholder="Tell me a little about it..." required></textarea>

          <button class="button button-primary send-button" type="submit">Prepare email <span>↗</span></button>
          <p v-if="submitted" class="form-confirmation" role="status">
            Your message is ready. <a :href="mailtoLink">Open it in your email app ↗</a>
          </p>
          <p class="form-note">This opens your email app — the form doesn’t send or store your details.</p>
        </form>
      </div>

      <div class="live-preview">
        <div class="preview-heading">
          <div>
            <p class="section-kicker">02 <span>/</span> LIVE PREVIEW</p>
            <h2>message.js</h2>
          </div>
          <span class="live-indicator"><i></i> LIVE</span>
        </div>
        <div class="preview-code-window">
          <div class="code-window-bar"><span>const message = { }</span><span>JavaScript</span></div>
          <pre><code><span class="code-keyword">const</span> <span class="code-variable">message</span> = {
  <span class="code-property">name</span>: <span class="code-string">"{{ name || 'Your name' }}"</span>,
  <span class="code-property">email</span>: <span class="code-string">"{{ email || 'you@example.com' }}"</span>,
  <span class="code-property">message</span>: <span class="code-string">"{{ message || 'Your message goes here...' }}"</span>
};</code></pre>
          <div class="preview-footer"><span>✓ No backend needed</span><span>UTF-8</span></div>
        </div>
        <div class="contact-alternative">
          <span class="alternative-icon">↗</span>
          <div><p>Prefer GitHub?</p><a href="https://github.com/1Alwahsh" target="_blank" rel="noreferrer">github.com/1Alwahsh</a></div>
        </div>
      </div>
    </div>
  </section>
</template>
