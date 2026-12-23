<script setup>
import { ref } from 'vue'

const activeFile = ref('bio')
const tree = [
  { name: 'about-me', kind: 'folder', depth: 0, expanded: true },
  { name: 'bio.md', kind: 'markdown', depth: 1, file: 'bio' },
  { name: 'interests.md', kind: 'markdown', depth: 1, file: 'interests' },
  { name: 'education.md', kind: 'markdown', depth: 1, file: 'education' },
  { name: 'skills', kind: 'folder', depth: 0, expanded: true },
  { name: 'frontend.json', kind: 'json', depth: 1, file: 'frontend' },
  { name: 'tools.json', kind: 'json', depth: 1, file: 'tools' },
]

const fileContent = {
  bio: {
    title: 'bio.md',
    lines: [
      { number: '01', text: '# About me', type: 'heading' },
      { number: '02', text: '' },
      { number: '03', text: 'Hello! I’m Abdalaziz, a Front-End Developer', type: 'text' },
      { number: '04', text: 'who enjoys making the web feel simple, clear,', type: 'text' },
      { number: '05', text: 'and a little more human.', type: 'text' },
      { number: '06', text: '' },
      { number: '07', text: 'I turn ideas into responsive interfaces with', type: 'text' },
      { number: '08', text: 'careful attention to detail and a focus on', type: 'text' },
      { number: '09', text: 'the people using them.', type: 'text' },
      { number: '10', text: '' },
      { number: '11', text: 'My day-to-day tools include Vue.js, JavaScript,', type: 'text' },
      { number: '12', text: 'HTML, CSS, and Tailwind CSS. I also use Figma', type: 'text' },
      { number: '13', text: 'to explore ideas before bringing them to life.', type: 'text' },
      { number: '14', text: '' },
      { number: '15', text: 'Always learning. Always building.', type: 'highlight' },
    ],
  },
  interests: {
    title: 'interests.md',
    lines: [
      { number: '01', text: '# What I enjoy', type: 'heading' },
      { number: '02', text: '' },
      { number: '03', text: '- Crafting useful, polished web interfaces', type: 'text' },
      { number: '04', text: '- Exploring thoughtful product design', type: 'text' },
      { number: '05', text: '- Learning new tools and techniques', type: 'text' },
      { number: '06', text: '- Turning tricky problems into simple flows', type: 'text' },
      { number: '07', text: '' },
      { number: '08', text: 'Curiosity is part of the process.', type: 'highlight' },
    ],
  },
  education: {
    title: 'education.md',
    lines: [
      { number: '01', text: '# Learning by doing', type: 'heading' },
      { number: '02', text: '' },
      { number: '03', text: 'I keep growing my front-end skills through', type: 'text' },
      { number: '04', text: 'hands-on projects, experimentation, and', type: 'text' },
      { number: '05', text: 'consistent practice.', type: 'text' },
      { number: '06', text: '' },
      { number: '07', text: 'Currently focused on Vue.js, accessible UI,', type: 'text' },
      { number: '08', text: 'and building responsive experiences.', type: 'text' },
    ],
  },
  frontend: {
    title: 'frontend.json',
    lines: [
      { number: '01', text: '{', type: 'punctuation' },
      { number: '02', text: '  "markup": "HTML",', type: 'json' },
      { number: '03', text: '  "styles": ["CSS", "Tailwind CSS"],', type: 'json' },
      { number: '04', text: '  "language": "JavaScript",', type: 'json' },
      { number: '05', text: '  "framework": "Vue.js"', type: 'json' },
      { number: '06', text: '}', type: 'punctuation' },
    ],
  },
  tools: {
    title: 'tools.json',
    lines: [
      { number: '01', text: '{', type: 'punctuation' },
      { number: '02', text: '  "design": "Figma",', type: 'json' },
      { number: '03', text: '  "editor": "VS Code",', type: 'json' },
      { number: '04', text: '  "versionControl": "Git / GitHub"', type: 'json' },
      { number: '05', text: '}', type: 'punctuation' },
    ],
  },
}
</script>

<template>
  <section class="view about-view">
    <div class="view-heading">
      <div>
        <p class="eyebrow"><span class="prompt-mark">&gt;</span> A bit more about me</p>
        <h1 class="page-title">About <span>me</span></h1>
      </div>
      <p class="heading-note">A human behind the keyboard.</p>
    </div>

    <div class="about-layout">
      <aside class="file-explorer">
        <p class="explorer-title">EXPLORER <span>···</span></p>
        <p class="workspace-name"><span>⌄</span> PORTFOLIO</p>
        <button
          v-for="item in tree"
          :key="item.name"
          class="tree-row"
          :class="{
            'tree-folder': item.kind === 'folder',
            selected: item.file === activeFile,
          }"
          :style="{ paddingLeft: `${12 + item.depth * 15}px` }"
          :disabled="item.kind === 'folder'"
          @click="item.file && (activeFile = item.file)"
        >
          <span class="tree-arrow">{{ item.kind === 'folder' ? (item.expanded ? '⌄' : '›') : '' }}</span>
          <span class="file-icon" :class="`file-${item.kind}`">{{ item.kind === 'folder' ? '▰' : item.kind === 'json' ? '{}' : 'M' }}</span>
          {{ item.name }}
        </button>
      </aside>

      <div class="editor-panel">
        <div class="editor-tabs">
          <button
            v-for="file in tree.filter((item) => item.file)"
            :key="file.file"
            class="editor-tab"
            :class="{ 'tab-active': activeFile === file.file }"
            @click="activeFile = file.file"
          >
            <span class="file-icon" :class="`file-${file.kind}`">{{ file.kind === 'json' ? '{}' : 'M' }}</span>
            {{ file.name }}
            <span v-if="activeFile === file.file" class="tab-close">×</span>
          </button>
        </div>
        <div class="code-editor" aria-live="polite">
          <div class="code-breadcrumb"><span>portfolio</span><span>›</span><span>about-me</span><span>›</span><strong>{{ fileContent[activeFile].title }}</strong></div>
          <div
            v-for="line in fileContent[activeFile].lines"
            :key="line.number"
            class="code-line"
            :class="`line-${line.type || 'text'}`"
          >
            <span class="line-number">{{ line.number }}</span>
            <span>{{ line.text || ' ' }}</span>
          </div>
        </div>
        <div class="editor-status"><span>Ln 15, Col 1</span><span>UTF-8</span><span>Markdown</span></div>
      </div>
    </div>
  </section>
</template>
