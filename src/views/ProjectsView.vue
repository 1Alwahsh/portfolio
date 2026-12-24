<script setup>
import { computed, ref } from 'vue'

const activeFilter = ref('All')
const filters = ['All', 'Vue.js', 'JavaScript', 'HTML / CSS']
const projects = [
  {
    number: '01',
    name: 'Agency Landing Page',
    description: 'A bold, dark landing page for a creative agency, with lime accents, smooth sections, and a layout that looks great on every screen.',
    technologies: ['HTML / CSS', 'JavaScript'],
    link: 'https://1alwahsh.github.io/agency-landing/',
    image: '/project-agency.jpg',
    preview: 'agency-landing',
    color: 'violet',
  },
  {
    number: '02',
    name: 'ClayAI website',
    description: 'A modern, dark-themed multi-page website for an AI product, with a pricing toggle and responsive sections.',
    technologies: ['HTML / CSS', 'JavaScript'],
    link: 'https://1alwahsh.github.io/clayai-website/',
    image: '/project-clayai.jpg',
    preview: 'clayai',
    color: 'blue',
  },
  {
    number: '03',
    name: 'Admin Dashboard',
    description: 'A Vue-powered dashboard interface for at-a-glance stats, data views, and everyday admin workflows.',
    technologies: ['Vue.js', 'JavaScript', 'HTML / CSS'],
    link: 'https://admin-dashboard-lake-xi-83.vercel.app/',
    image: '/project-dashboard.jpg',
    preview: 'dashboard',
    color: 'green',
  },
]

const visibleProjects = computed(() => {
  if (activeFilter.value === 'All') return projects
  return projects.filter((project) => project.technologies.includes(activeFilter.value))
})
</script>

<template>
  <section class="view projects-view">
    <div class="view-heading">
      <div>
        <p class="eyebrow"><span class="prompt-mark">&gt;</span> Selected work</p>
        <h1 class="page-title">My <span>projects</span></h1>
      </div>
      <p class="heading-note">A few things I’ve been building.</p>
    </div>

    <div class="filter-row" aria-label="Filter projects by technology">
      <span class="filter-label">Filter:</span>
      <button
        v-for="filter in filters"
        :key="filter"
        class="filter-chip"
        :class="{ 'filter-active': activeFilter === filter }"
        :aria-pressed="activeFilter === filter"
        @click="activeFilter = filter"
      >
        {{ filter }}
      </button>
      <span class="project-count">{{ String(visibleProjects.length).padStart(2, '0') }} projects</span>
    </div>

    <div class="project-grid">
      <article v-for="project in visibleProjects" :key="project.number" class="project-card">
        <div class="project-preview" :class="`preview-${project.color}`">
          <div class="preview-browser">
            <div class="preview-top"><span></span><span></span><span></span><i></i></div>
            <img
              v-if="project.image"
              :src="project.image"
              :alt="`Screenshot of the ${project.name}`"
              class="preview-shot"
              loading="lazy"
            />
            <div v-else-if="project.preview === 'agency-landing'" class="mini-agency">
              <div class="mini-agency-nav"><b>studio.</b><span>work about contact</span></div>
              <div class="mini-agency-hero"><span>WE MAKE<br />GOOD THINGS.</span><i>↗</i></div>
              <div class="mini-agency-bottom"><span>Independent creative agency</span><span>Scroll to explore ↓</span></div>
            </div>
            <div v-else-if="project.preview === 'clayai'" class="mini-clay">
              <div class="mini-clay-nav"><b>clay<span>ai</span></b><span>Product About ●</span></div>
              <div class="mini-clay-copy"><small>INTELLIGENCE, REIMAGINED</small><b>Your ideas,<br />amplified.</b><span>◆ Start creating</span></div>
              <div class="mini-clay-orb"></div>
            </div>
            <div v-else class="mini-dashboard">
              <aside></aside>
              <div class="mini-dashboard-content"><small>Overview</small><b>Good morning, Aziz 👋</b><div class="mini-stat-row"><i></i><i></i><i></i></div><div class="mini-chart"></div></div>
            </div>
          </div>
          <span class="project-number">{{ project.number }}</span>
        </div>
        <div class="project-card-body">
          <div class="project-title-row">
            <h2>{{ project.name }}</h2>
            <span class="project-arrow" aria-hidden="true">↗</span>
          </div>
          <p>{{ project.description }}</p>
          <div class="project-card-footer">
            <div class="technology-tags">
              <span v-for="technology in project.technologies" :key="technology">{{ technology }}</span>
            </div>
            <a v-if="project.link" :href="project.link" target="_blank" rel="noreferrer" :aria-label="`Open ${project.name} website`">View project ↗</a>
            <span v-else class="coming-soon" title="Project link will be added when available">Link coming soon</span>
          </div>
        </div>
      </article>
    </div>

    <div v-if="visibleProjects.length === 0" class="empty-projects">
      No projects match this filter yet. Try another technology.
    </div>
  </section>
</template>

<style scoped>
.preview-shot {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 10;
  object-fit: cover;
  object-position: top center;
}
</style>
