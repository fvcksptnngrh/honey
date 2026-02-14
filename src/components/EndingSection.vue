<script setup>
import { ref, onMounted } from 'vue'
import FlowerBouquet from './FlowerBouquet.vue'

const visible = ref(false)

onMounted(() => {
  setTimeout(() => { visible.value = true }, 300)
})
</script>

<template>
  <div class="ending-wrap" :class="{ visible }">
    <FlowerBouquet />

    <div class="ending-message-wrap">
      <p class="ending-message">
        im sorry for being a bad boyfriend on the past
      </p>
    </div>

    <div class="ending-divider">♡</div>

    <p class="ending-sub">
      — for Honey, from someone who still thinks<br>you're pretty great.
    </p>
  </div>
</template>

<style scoped>
.ending-wrap {
  max-width: min(520px, 90vw);
  width: 100%;
  text-align: center;
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 1s ease, transform 1s ease;
  padding: 0 0.5rem;
}

.ending-wrap.visible {
  opacity: 1;
  transform: translateY(0);
}

.ending-message-wrap {
  margin-top: 1.5rem;
}

.ending-message {
  font-family: 'Courier New', Courier, monospace;
  font-size: clamp(1.1rem, 4vw, 1.8rem);
  font-weight: bold;
  font-style: italic;
  color: var(--text);
  line-height: 1.5;
  word-wrap: break-word;
  overflow-wrap: break-word;
}

.ending-divider {
  margin: 1.25rem auto;
  font-size: 1.2rem;
  color: var(--accent);
}

.ending-sub {
  font-size: clamp(0.75rem, 2.5vw, 0.85rem);
  color: var(--text-dark);
  opacity: 0.6;
  line-height: 1.6;
}
</style>
