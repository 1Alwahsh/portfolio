<script setup>
import { ref } from 'vue'
import { RouterLink, RouterView, useRoute } from 'vue-router'

const route = useRoute()
const menuOpen = ref(false)

const files = [
  { name: '_hello', path: '/', icon: '⌂' },
  { name: '_about-me', path: '/about-me', icon: '◉' },
  { name: '_projects', path: '/projects', icon: '▧' },
  { name: '_contact-me', path: '/contact-me', icon: '✉' },
]

function closeMenu() {
  menuOpen.value = false
}
</script>

<template>
  <div class="app-shell flex min-h-screen flex-col">
    <header class="topbar">
      <RouterLink class="brand" to="/" aria-label="Abdalaziz Alwahsh home" @click="closeMenu">
        <span class="brand-mark">&lt;/&gt;</span>
        <span>Abdalaziz Alwahsh</span>
      </RouterLink>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        aria-label="Toggle navigation menu"
        @click="menuOpen = !menuOpen"
      >
        <span></span><span></span><span></span>
      </button>

      <nav class="top-navigation" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
        <RouterLink
          v-for="file in files"
          :key="file.path"
          :to="file.path"
          :class="{ active: route.path === file.path }"
          @click="closeMenu"
        >
          {{ file.name }}
        </RouterLink>
        <a class="nav-github" href="https://github.com/1Alwahsh" target="_blank" rel="noreferrer">
          GitHub <span aria-hidden="true">↗</span>
        </a>
      </nav>
    </header>

    <div class="workspace flex min-w-0 flex-1">
      <aside class="activity-bar" aria-label="Workspace sections">
        <RouterLink
          v-for="file in files"
          :key="file.path"
          :to="file.path"
          :class="{ active: route.path === file.path }"
          :aria-label="file.name"
          :title="file.name"
        >
          <span aria-hidden="true">{{ file.icon }}</span>
        </RouterLink>
        <a
          href="https://github.com/1Alwahsh"
          target="_blank"
          rel="noreferrer"
          aria-label="GitHub profile"
          title="GitHub"
          class="activity-github"
        >⌘</a>
      </aside>

      <main class="main-panel">
        <div class="file-tab">
          <span class="tab-dot" :class="`dot-${route.name}`"></span>
          <span>{{ files.find((file) => file.path === route.path)?.name ?? '_hello' }}</span>
          <span class="tab-close" aria-hidden="true">×</span>
        </div>
        <RouterView />
      </main>
    </div>

    <footer class="statusbar">
      <div class="status-left">
        <span><span class="status-icon">⌘</span> main</span>
        <span>✓ Ready to collaborate</span>
      </div>
      <div class="status-right">
        <span>Abdalaziz Alwahsh</span>
        <span class="footer-divider">·</span>
        <span>Design inspired by <a href="https://www.figma.com/community/file/1100794861710979147/portfolio-for-developers-concept-v-2-1" target="_blank" rel="noreferrer">Yanka Darelova</a> (CC BY 4.0)</span>
      </div>
    </footer>
  </div>
</template>
