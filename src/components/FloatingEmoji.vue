<script setup>
defineProps({
  x: Number,
  y: Number,
  emoji: String,
})
</script>

<template>
  <div
    class="floating-emoji"
    :style="{ left: `${x}px`, top: `${y}px` }"
  >
    {{ emoji }}
  </div>
</template>

<style scoped>
.floating-emoji {
  position: fixed;
  font-size: clamp(1.4rem, 5vw, 2rem);
  pointer-events: none;
  z-index: 1000;
  animation: blink-float 2s ease-out forwards;
}

@keyframes blink-float {
  0% {
    opacity: 0;
    transform: scale(0.3) translateY(0);
  }
  15% {
    opacity: 1;
    transform: scale(1.3) translateY(-5px);
  }
  30% {
    opacity: 1;
    transform: scale(1) translateY(-10px);
  }
  50% {
    opacity: 0.5;
    transform: scale(1.1) translateY(-20px);
  }
  70% {
    opacity: 1;
    transform: scale(1) translateY(-30px);
  }
  100% {
    opacity: 0;
    transform: scale(0.6) translateY(-50px);
  }
}
</style>
