<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const emit = defineEmits(['accepted'])

const yesFontSize = ref(18)
const noClicks = ref(0)
const noButtonSize = ref(14)
const noButtonPosition = ref({ x: 0, y: 0 })
const noButtonRotation = ref(0)
const shakeScreen = ref(false)
let rizzlerAudio = null

const noTexts = [
  'No',
  'Are you sure?',
  'Really sure?',
  'Think again!',
  'Last chance!',
  'Surely not?',
  'You might regret this!',
  'Give it another thought!',
  'Are you being serious rn?',
  'This is your final answer?',
  'You\'re breaking my heart 💔',
  'I\'m gonna mass text cry',
  'Ok fine I\'ll stop asking...',
  'jk PLEASE',
  'aku beliin RUMAH DEKET PANTAI ',
]

onMounted(() => {
  rizzlerAudio = new Audio('/rizzler.mp3')
  rizzlerAudio.volume = 0.7
})

onUnmounted(() => {
  if (rizzlerAudio) {
    rizzlerAudio.pause()
    rizzlerAudio = null
  }
})

function handleNo() {
  noClicks.value++
  yesFontSize.value += 10

  // Shrink the no button
  noButtonSize.value = Math.max(8, noButtonSize.value - 1)

  // Move the button to a random position (after 3 clicks)
  if (noClicks.value >= 3) {
    const maxX = 100
    const maxY = 50
    noButtonPosition.value = {
      x: (Math.random() - 0.5) * maxX,
      y: (Math.random() - 0.5) * maxY
    }
    noButtonRotation.value = (Math.random() - 0.5) * 30
  }

  // Trigger screen shake
  shakeScreen.value = true
  setTimeout(() => {
    shakeScreen.value = false
  }, 500)

  if (rizzlerAudio) {
    rizzlerAudio.currentTime = 0
    rizzlerAudio.play().catch(() => {})
  }
}

function handleYes() {
  if (rizzlerAudio) {
    rizzlerAudio.pause()
  }
  emit('accepted')
}

function getNoText() {
  return noTexts[Math.min(noClicks.value, noTexts.length - 1)]
}
</script>

<template>
  <div class="question-page">
    <div class="question-content" :class="{ shake: shakeScreen }">
      <div class="bear-emoji">🐝</div>
      <h1 class="question-title">
        hey Honey,<br>will you be my valentine?
      </h1>
      <p class="question-sub">
        (yes this is from your ex. no I will not elaborate.)
      </p>

      <div class="buttons-wrap">
        <button
          class="btn yes-btn"
          :style="{ fontSize: Math.min(yesFontSize, 80) + 'px' }"
          @click="handleYes"
        >
          Yes!! 🍯
        </button>
        <button
          class="btn no-btn"
          :style="{
            fontSize: Math.max(noButtonSize, 8) + 'px',
            transform: `translate(${noButtonPosition.x}px, ${noButtonPosition.y}px) rotate(${noButtonRotation}deg)`
          }"
          @click="handleNo"
        >
          {{ getNoText() }}
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.question-page {
  min-height: 100vh;
  min-height: 100dvh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.5rem 1rem;
  text-align: center;
  overflow: hidden;
}

.question-content {
  max-width: 90vw;
  width: 100%;
}

.question-content.shake {
  animation: shake 0.5s ease-in-out;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  10%, 30%, 50%, 70%, 90% { transform: translateX(-10px); }
  20%, 40%, 60%, 80% { transform: translateX(10px); }
}

@media (min-width: 480px) {
  .question-content {
    max-width: 500px;
  }
}

.bear-emoji {
  font-size: clamp(2.5rem, 8vw, 4rem);
  margin-bottom: 0.75rem;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}

.question-title {
  font-family: 'Courier New', Courier, monospace;
  font-size: clamp(1.3rem, 5.5vw, 2.8rem);
  font-weight: bold;
  color: var(--text);
  line-height: 1.3;
  margin-bottom: 0.5rem;
  word-wrap: break-word;
  overflow-wrap: break-word;
}

.question-sub {
  font-size: clamp(0.75rem, 2.5vw, 0.9rem);
  color: var(--text-dark);
  margin-bottom: 1.5rem;
  opacity: 0.7;
  padding: 0 0.5rem;
}

.buttons-wrap {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  justify-content: center;
  align-items: center;
  padding: 0 0.5rem;
}

@media (min-width: 400px) {
  .buttons-wrap {
    flex-direction: row;
    flex-wrap: wrap;
    gap: 1rem;
  }
}

.btn {
  font-family: 'Courier New', Courier, monospace;
  font-weight: bold;
  padding: 10px 20px;
  border-radius: 12px;
  border: 2px solid var(--btn-bg);
  cursor: pointer;
  transition: all 0.3s ease, font-size 0.3s ease;
  box-shadow: 0 2px 8px rgba(255, 148, 148, 0.2);
  max-width: 90vw;
  word-wrap: break-word;
  overflow-wrap: break-word;
  -webkit-tap-highlight-color: transparent;
}

.yes-btn {
  background: var(--btn-bg);
  color: var(--btn-text);
}

.yes-btn:hover {
  background: var(--btn-hover-bg);
  color: var(--btn-hover-text);
  border-color: var(--btn-hover-bg);
}

.yes-btn:active {
  transform: scale(0.97);
}

.no-btn {
  background: var(--white);
  color: var(--text-dark);
  border-color: var(--btn-bg);
  min-height: 44px;
  position: relative;
  transition: all 0.3s ease;
}

.no-btn:hover {
  background: var(--btn-bg);
  color: var(--btn-text);
}

.no-btn:active {
  transform: scale(0.97);
}
</style>
