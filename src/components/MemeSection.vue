<script setup>
import { ref, onMounted } from 'vue'

const visible = ref(false)

onMounted(() => {
  setTimeout(() => { visible.value = true }, 200)
})
</script>

<template>
  <div class="meme-wrap" :class="{ visible }">
    <h2 class="meme-title">upsie</h2>
    <div class="meme-frame">
      <img
        src="/honey-meme.jpg"
        alt="Honey meme"
        class="meme-img"
      />
    </div>
  </div>
</template>

<style scoped>
.meme-wrap {
  max-width: min(500px, 90vw);
  width: 100%;
  text-align: center;
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

.meme-wrap.visible {
  opacity: 1;
  transform: translateY(0);
}

.meme-title {
  font-family: 'Courier New', Courier, monospace;
  font-size: clamp(1.3rem, 5vw, 2.2rem);
  font-weight: bold;
  color: var(--text);
  margin-bottom: 1rem;
}

.meme-frame {
  background: var(--white);
  border: 2px solid var(--btn-bg);
  border-radius: 12px;
  padding: 6px;
  box-shadow: 0 4px 20px rgba(255, 148, 148, 0.15);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.meme-frame:hover {
  transform: rotate(-1deg) scale(1.02);
  box-shadow: 0 8px 30px rgba(255, 148, 148, 0.25);
}

.meme-img {
  width: 100%;
  height: auto;
  border-radius: 10px;
  display: block;
  max-height: 60vh;
  object-fit: contain;
}
</style>
