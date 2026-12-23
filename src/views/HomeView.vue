<script setup>
import SnakeGame from '../components/SnakeGame.vue'
</script>

<template>
  <section class="view home-view">
    <div class="hero-copy">
      <p class="eyebrow"><span class="prompt-mark">&gt;</span> Hi, my name is</p>
      <h1>Abdalaziz<br /><span>Alwahsh</span></h1>
      <p class="hero-role"><span class="role-symbol">/</span> Front-End Developer</p>
      <p class="hero-description">
        I build thoughtful, responsive experiences for the web — turning ideas into interfaces
        that feel good to use.
      </p>
      <div class="hero-actions">
        <RouterLink class="button button-primary" to="/projects">Explore my work <span>↗</span></RouterLink>
        <RouterLink class="button button-quiet" to="/contact-me">Get in touch</RouterLink>
      </div>
      <p class="hero-note"><span class="comment">//</span> Currently open to new opportunities</p>
    </div>

    <div class="game-column">
      <div class="game-window">
        <div class="window-bar">
          <div class="window-dots"><i></i><i></i><i></i></div>
          <span>play.snake.exe</span>
          <span class="window-menu">···</span>
        </div>
        <SnakeGame />
      </div>
      <p class="game-caption"><span>▲</span> Use the arrow keys to move <span>▲</span></p>
    </div>
  </section>
</template>
