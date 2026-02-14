<script setup>
import { ref, computed } from 'vue'
import ValentineQuestion from './components/ValentineQuestion.vue'
import MemeSection from './components/MemeSection.vue'
import InteractiveSection from './components/InteractiveSection.vue'
import EndingSection from './components/EndingSection.vue'
import FloatingEmoji from './components/FloatingEmoji.vue'

const accepted = ref(false)
const currentStep = ref(0)

const MAX_CLICKS = 10
const clickCount = ref(0)
const completed = ref(false)
const floatingEmojis = ref([])

let emojiId = 0
let bgAudio = null
let sadAudio = null
const musicPlaying = ref(false)

const progress = computed(() => Math.min(clickCount.value / MAX_CLICKS, 1))

function handleAccept() {
  accepted.value = true
  currentStep.value = 1

  bgAudio = new Audio('/honey-rizz_ZXQLBKM.mp3')
  bgAudio.loop = true
  bgAudio.volume = 0.5
  bgAudio.play().catch(() => {})
  musicPlaying.value = true
}

function toggleMusic() {
  if (currentStep.value === 3) {
    // Toggle sad music on ending section
    if (!sadAudio) return
    if (musicPlaying.value) {
      sadAudio.pause()
    } else {
      sadAudio.play().catch(() => {})
    }
  } else {
    // Toggle background music
    if (!bgAudio) return
    if (musicPlaying.value) {
      bgAudio.pause()
    } else {
      bgAudio.play().catch(() => {})
    }
  }
  musicPlaying.value = !musicPlaying.value
}

function goToStep(step) {
  currentStep.value = step
  window.scrollTo(0, 0)
  
  // Stop background music and start sad music when going to ending section
  if (step === 3) {
    if (bgAudio) {
      bgAudio.pause()
    }
    
    // Start sad music
    if (!sadAudio) {
      sadAudio = new Audio('/_up_-sad-scene.mp3')
      sadAudio.loop = true
      sadAudio.volume = 0.6
    }
    sadAudio.play().catch(() => {})
    musicPlaying.value = true
  }
}

function getRandomPosition(prevEmojis) {
  const padding = 40
  const vw = window.innerWidth
  const vh = window.innerHeight

  let x, y, attempts = 0

  do {
    x = padding + Math.random() * (vw - padding * 2)
    y = padding + Math.random() * (vh - padding * 2)
    attempts++
  } while (
    attempts < 20 &&
    prevEmojis.length > 0 &&
    prevEmojis.some(e => Math.abs(e.x - x) < 60 && Math.abs(e.y - y) < 60)
  )

  return { x, y }
}

const emojis = ['🐝', '✨', '🍯', '⭐', '💛', '🌻']

function handleGestureClick() {
  if (completed.value) return

  clickCount.value++

  const { x, y } = getRandomPosition(floatingEmojis.value)
  const emoji = emojis[Math.floor(Math.random() * emojis.length)]
  const currentId = emojiId++

  floatingEmojis.value.push({ id: currentId, x, y, emoji })

  setTimeout(() => {
    floatingEmojis.value = floatingEmojis.value.filter(e => e.id !== currentId)
  }, 2000)

  if (clickCount.value >= MAX_CLICKS) {
    completed.value = true
  }
}

function handleRestart() {
  clickCount.value = 0
  completed.value = false
  floatingEmojis.value = []
}

const reactionTexts = [
  '',
  'ooh, one tap for Honey!',
  'she\'s getting warmed up...',
  'okay okay, keep going!',
  'the bees are noticing you 🐝',
  'halfway! Honey would be impressed',
  'you\'re basically a professional clicker now',
  'three more... the suspense!',
  'almost there, don\'t give up on Honey!',
  'ONE MORE. DO IT.',
  '',
]

const reactionText = computed(() => {
  if (completed.value) return ''
  return reactionTexts[Math.min(clickCount.value, reactionTexts.length - 1)]
})
</script>

<template>
  <div class="app-wrapper">
    <FloatingEmoji
      v-for="emoji in floatingEmojis"
      :key="emoji.id"
      :x="emoji.x"
      :y="emoji.y"
      :emoji="emoji.emoji"
    />

    <Transition name="fade" mode="out-in">
      <ValentineQuestion
        v-if="!accepted"
        @accepted="handleAccept"
      />

      <div v-else-if="currentStep === 1" key="meme" class="step-page">
        <MemeSection />
        <div class="step-nav">
          <button class="nav-btn" @click="goToStep(2)">
            continue hehehe... →
          </button>
        </div>
      </div>

      <div v-else-if="currentStep === 2" key="interactive" class="step-page">
        <InteractiveSection
          :click-count="clickCount"
          :max-clicks="MAX_CLICKS"
          :progress="progress"
          :completed="completed"
          :reaction-text="reactionText"
          @gesture-click="handleGestureClick"
          @restart="handleRestart"
        />
        <Transition name="fade">
          <div v-if="completed" class="step-nav">
            <button class="nav-btn" @click="goToStep(3)">
              see final message... 💌
            </button>
          </div>
        </Transition>
      </div>

      <div v-else-if="currentStep === 3" key="ending" class="step-page">
        <EndingSection />
      </div>
    </Transition>

    <button
      v-if="accepted"
      class="music-toggle"
      @click="toggleMusic"
      :title="musicPlaying ? 'Mute music' : 'Play music'"
    >
      {{ musicPlaying ? '🔊' : '🔇' }}
    </button>

    <footer v-if="accepted" class="site-footer">
      <p class="footer-text">♡</p>
    </footer>
  </div>
</template>

<style scoped>
.app-wrapper {
  min-height: 100vh;
  min-height: 100dvh;
  position: relative;
}

.step-page {
  min-height: 100vh;
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 3.5rem 1rem 2rem;
  width: 100%;
}

.step-nav {
  margin-top: 1.5rem;
  text-align: center;
  width: 100%;
  padding: 0 1rem;
}

.nav-btn {
  font-family: 'Courier New', Courier, monospace;
  font-size: clamp(0.85rem, 3vw, 1.1rem);
  font-weight: bold;
  padding: 12px 24px;
  background: var(--btn-bg);
  color: var(--btn-text);
  border: 2px solid var(--btn-bg);
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 8px rgba(255, 148, 148, 0.15);
  max-width: 100%;
  -webkit-tap-highlight-color: transparent;
}

.nav-btn:hover {
  background: var(--btn-hover-bg);
  color: var(--btn-hover-text);
  border-color: var(--btn-hover-bg);
  transform: scale(1.05);
}

.nav-btn:active {
  transform: scale(0.97);
}

.site-footer {
  text-align: center;
  padding: 1.5rem 1rem;
}

.footer-text {
  font-size: 0.7rem;
  color: var(--text-dark);
  opacity: 0.5;
}

.music-toggle {
  position: fixed;
  top: 0.75rem;
  right: 0.75rem;
  z-index: 999;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 2px solid var(--btn-bg);
  background: var(--white);
  font-size: 1.1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-shadow: 0 2px 10px rgba(255, 148, 148, 0.15);
  -webkit-tap-highlight-color: transparent;
}

.music-toggle:hover {
  background: var(--btn-bg);
  transform: scale(1.1);
}

.music-toggle:active {
  transform: scale(0.95);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}

.fade-enter-from {
  opacity: 0;
  transform: translateY(16px);
}

.fade-leave-to {
  opacity: 0;
  transform: translateY(-16px);
}
</style>
