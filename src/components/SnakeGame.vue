<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'

const boardSize = 12
const initialSnake = [
  { x: 5, y: 6 },
  { x: 4, y: 6 },
  { x: 3, y: 6 },
]

const snake = ref(initialSnake.map((part) => ({ ...part })))
const food = ref({ x: 8, y: 6 })
const direction = ref({ x: 1, y: 0 })
const nextDirection = ref({ x: 1, y: 0 })
const playing = ref(false)
const gameOver = ref(false)
const score = ref(0)
const won = ref(false)
let timer

const cells = computed(() =>
  Array.from({ length: boardSize * boardSize }, (_, index) => {
    const x = index % boardSize
    const y = Math.floor(index / boardSize)

    return {
      key: `${x}-${y}`,
      isSnake: snake.value.some((part) => part.x === x && part.y === y),
      isHead: snake.value[0].x === x && snake.value[0].y === y,
      isFood: food.value.x === x && food.value.y === y,
    }
  }),
)

function setDirection(next) {
  const current = nextDirection.value
  const isReverse = next.x === -current.x && next.y === -current.y

  if (!isReverse) {
    nextDirection.value = next
  }
}

function handleKeydown(event) {
  const directions = {
    ArrowUp: { x: 0, y: -1 },
    ArrowDown: { x: 0, y: 1 },
    ArrowLeft: { x: -1, y: 0 },
    ArrowRight: { x: 1, y: 0 },
    w: { x: 0, y: -1 },
    s: { x: 0, y: 1 },
    a: { x: -1, y: 0 },
    d: { x: 1, y: 0 },
  }
  const next = directions[event.key] ?? directions[event.key.toLowerCase()]

  if (next) {
    event.preventDefault()
    setDirection(next)
  }
}

function placeFood(occupiedCells) {
  const emptyCells = []

  for (let y = 0; y < boardSize; y += 1) {
    for (let x = 0; x < boardSize; x += 1) {
      const occupied = occupiedCells.some((part) => part.x === x && part.y === y)
      if (!occupied) emptyCells.push({ x, y })
    }
  }

  if (emptyCells.length === 0) {
    playing.value = false
    gameOver.value = true
    won.value = true
    clearInterval(timer)
    return
  }

  food.value = emptyCells[Math.floor(Math.random() * emptyCells.length)]
}

function moveSnake() {
  direction.value = nextDirection.value

  const head = {
    x: snake.value[0].x + direction.value.x,
    y: snake.value[0].y + direction.value.y,
  }
  const ateFood = head.x === food.value.x && head.y === food.value.y
  const hitWall =
    head.x < 0 || head.x >= boardSize || head.y < 0 || head.y >= boardSize
  const bodyToCheck = ateFood ? snake.value : snake.value.slice(0, -1)
  const hitSelf = bodyToCheck.some((part) => part.x === head.x && part.y === head.y)

  if (hitWall || hitSelf) {
    playing.value = false
    gameOver.value = true
    clearInterval(timer)
    return
  }

  if (ateFood) {
    snake.value = [head, ...snake.value]
    score.value += 1
    placeFood(snake.value)
  } else {
    snake.value = [head, ...snake.value.slice(0, -1)]
  }
}

function startGame() {
  clearInterval(timer)
  snake.value = initialSnake.map((part) => ({ ...part }))
  food.value = { x: 8, y: 6 }
  direction.value = { x: 1, y: 0 }
  nextDirection.value = { x: 1, y: 0 }
  score.value = 0
  gameOver.value = false
  won.value = false
  playing.value = true
  timer = setInterval(moveSnake, 160)
}

onMounted(() => window.addEventListener('keydown', handleKeydown))

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  clearInterval(timer)
})
</script>

<template>
  <div class="snake-game">
    <div class="game-score">
      <span>score <strong>{{ String(score).padStart(2, '0') }}</strong></span>
      <span class="game-lives">● ● ●</span>
    </div>

    <div class="snake-board" role="img" aria-label="Snake game board">
      <span
        v-for="cell in cells"
        :key="cell.key"
        class="snake-cell"
        :class="{
          'snake-body': cell.isSnake && !cell.isHead,
          'snake-head': cell.isHead,
          'snake-food': cell.isFood,
        }"
      ></span>

      <div v-if="!playing" class="game-overlay">
        <p>{{ won ? 'You win!' : gameOver ? 'Game over!' : 'Ready when you are' }}</p>
        <button class="game-start" type="button" @click="startGame">
          {{ gameOver ? 'Try again' : 'Start game' }} →
        </button>
      </div>
    </div>

    <div class="game-controls">
      <span>Use arrow keys or WASD</span>
      <div class="arrow-pad" aria-label="Snake direction controls">
        <button type="button" aria-label="Move up" @click="setDirection({ x: 0, y: -1 })">↑</button>
        <div>
          <button type="button" aria-label="Move left" @click="setDirection({ x: -1, y: 0 })">←</button>
          <button type="button" aria-label="Move down" @click="setDirection({ x: 0, y: 1 })">↓</button>
          <button type="button" aria-label="Move right" @click="setDirection({ x: 1, y: 0 })">→</button>
        </div>
      </div>
    </div>
  </div>
</template>
