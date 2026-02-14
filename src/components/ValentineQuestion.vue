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
  'no',
  'are you sure?',
  'woiiii',
  'giluyyy',
  'last chance!',
  'surely not?',
  'you might regret this!',
  'give it another thought!',
  'are you being serious rn?',
  'this is your final answer?',
  'you\'re breaking my heart 💔',
  'i\'m gonna mass text cry',
  'ok fine i\'ll stop asking...',
  'jk please',
  'aku beliin rumah deket pantai ',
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

function moveButton() {
  // More aggressive movement range
  const maxX = window.innerWidth > 500 ? 200 : 120
  const maxY = window.innerHeight > 600 ? 100 : 60
  
  noButtonPosition.value = {
    x: (Math.random() - 0.5) * maxX,
    y: (Math.random() - 0.5) * maxY
  }
  noButtonRotation.value = (Math.random() - 0.5) * 45
}

function handleNoHover() {
  // Button runs away when you try to hover over it!
  if (noClicks.value >= 1) {
    moveButton()
  }
}

function handleNo() {
  noClicks.value++
  yesFontSize.value += 10

  // Shrink the no button faster
  noButtonSize.value = Math.max(6, noButtonSize.value - 1.5)

  // Move the button immediately after first click
  moveButton()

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
          YES!!
        </button>
        <button
          class="btn no-btn"
          :style="{
            fontSize: Math.max(noButtonSize, 8) + 'px',
            transform: `translate(${noButtonPosition.x}px, ${noButtonPosition.y}px) rotate(${noButtonRotation}deg)`
          }"
          @click="handleNo"
          @mouseenter="handleNoHover"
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
