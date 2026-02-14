<script setup>
defineProps({
  clickCount: Number,
  maxClicks: Number,
  progress: Number,
  completed: Boolean,
  reactionText: String,
})

defineEmits(['gestureClick', 'restart'])
</script>

<template>
  <div class="interactive-wrap">
    <h2 class="interactive-title">the ibe button</h2>
    <p class="interactive-desc">
      every tap sends a little something into the universe.
      <br>
      (our fern needs {{ maxClicks }} taps. don't let it die!)
    </p>

    <div class="progress-wrap">
      <div class="progress-bar">
        <div
          class="progress-fill"
          :style="{ width: `${progress * 100}%` }"
        ></div>
      </div>
      <span class="progress-label">{{ clickCount }} / {{ maxClicks }}</span>
    </div>

    <button
      v-if="!completed"
      class="gesture-btn"
      @click="$emit('gestureClick')"
    >
      🐝 tap for ibe
    </button>

    <button
      v-else
      class="gesture-btn restart-btn"
      @click="$emit('restart')"
    >
      🔄 do it again?
    </button>

    <p class="reaction-text" :class="{ visible: reactionText }">
      {{ reactionText }}
    </p>
  </div>
</template>

<style scoped>
.interactive-wrap {
  max-width: min(420px, 90vw);
  width: 100%;
  text-align: center;
}

.interactive-title {
  font-family: 'Courier New', Courier, monospace;
  font-size: clamp(1.3rem, 5vw, 2rem);
  font-weight: bold;
  color: var(--text);
  margin-bottom: 0.5rem;
}

.interactive-desc {
  font-size: clamp(0.8rem, 2.5vw, 0.9rem);
  color: var(--text-dark);
  margin-bottom: 1.5rem;
  line-height: 1.6;
  opacity: 0.7;
  padding: 0 0.5rem;
}

.progress-wrap {
  margin-bottom: 1.5rem;
  padding: 0 0.25rem;
}

.progress-bar {
  width: 100%;
  height: 10px;
  background: var(--btn-bg);
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 0.4rem;
  border: 1px solid rgba(255, 148, 148, 0.2);
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--honey), var(--accent));
  border-radius: 999px;
  transition: width 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.progress-label {
  font-size: 0.75rem;
  color: var(--text-dark);
  font-weight: bold;
  opacity: 0.6;
}

.gesture-btn {
  font-family: 'Courier New', Courier, monospace;
  font-size: clamp(1rem, 3.5vw, 1.2rem);
  font-weight: bold;
  padding: 14px 28px;
  background: var(--honey);
  color: #5a4a00;
  border: 2px solid var(--honey);
  border-radius: 999px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 16px rgba(255, 207, 72, 0.35);
  -webkit-tap-highlight-color: transparent;
  min-height: 48px;
}

.gesture-btn:hover {
  transform: scale(1.08);
  box-shadow: 0 6px 24px rgba(255, 207, 72, 0.5);
  background: #ffd95e;
}

.gesture-btn:active {
  transform: scale(0.95);
}

.restart-btn {
  background: var(--btn-bg);
  color: var(--btn-text);
  border-color: var(--btn-bg);
  box-shadow: 0 4px 16px rgba(255, 148, 148, 0.2);
}

.restart-btn:hover {
  background: var(--btn-hover-bg);
  color: var(--btn-hover-text);
  box-shadow: 0 6px 24px rgba(255, 148, 148, 0.3);
}

.reaction-text {
  margin-top: 1.25rem;
  font-size: clamp(0.8rem, 2.8vw, 0.95rem);
  color: var(--accent);
  font-weight: bold;
  min-height: 1.5em;
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 0.3s ease, transform 0.3s ease;
  padding: 0 0.5rem;
}

.reaction-text.visible {
  opacity: 1;
  transform: translateY(0);
}
</style>
