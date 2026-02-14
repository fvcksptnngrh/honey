<script setup>
import { ref, onMounted } from 'vue'

const show = ref(false)

onMounted(() => {
  setTimeout(() => { show.value = true }, 500)
})
</script>

<template>
  <div class="bouquet" :class="{ show }">
    <div class="vase">
      <div class="vase-body"></div>
    </div>

    <div class="stems">
      <div class="stem stem-1">
        <div class="flower flower-1">
          <div class="petal p1"></div>
          <div class="petal p2"></div>
          <div class="petal p3"></div>
          <div class="petal p4"></div>
          <div class="petal p5"></div>
          <div class="center"></div>
        </div>
      </div>
      <div class="stem stem-2">
        <div class="flower flower-2">
          <div class="petal p1"></div>
          <div class="petal p2"></div>
          <div class="petal p3"></div>
          <div class="petal p4"></div>
          <div class="petal p5"></div>
          <div class="center"></div>
        </div>
      </div>
      <div class="stem stem-3">
        <div class="flower flower-3">
          <div class="petal p1"></div>
          <div class="petal p2"></div>
          <div class="petal p3"></div>
          <div class="petal p4"></div>
          <div class="petal p5"></div>
          <div class="center"></div>
        </div>
      </div>
    </div>

    <div class="falling-petals">
      <div class="fpetal fp1">🌸</div>
      <div class="fpetal fp2">🌸</div>
      <div class="fpetal fp3">💮</div>
    </div>
  </div>
</template>

<style scoped>
.bouquet {
  position: relative;
  width: clamp(120px, 40vw, 180px);
  height: clamp(150px, 50vw, 220px);
  margin: 0 auto;
  opacity: 0;
  transform: scale(0.8);
  transition: opacity 0.8s ease, transform 0.8s ease;
}

.bouquet.show {
  opacity: 1;
  transform: scale(1);
}

.vase {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
}

.vase-body {
  width: clamp(40px, 12vw, 60px);
  height: clamp(55px, 16vw, 80px);
  background: linear-gradient(135deg, #b8d4e3 0%, #8bb8d0 50%, #6ba3c2 100%);
  clip-path: polygon(10% 0%, 90% 0%, 80% 100%, 20% 100%);
  border-radius: 0 0 8px 8px;
  opacity: 0.85;
  position: relative;
}

.vase-body::after {
  content: '';
  position: absolute;
  top: 10%;
  left: 15%;
  right: 40%;
  bottom: 20%;
  background: rgba(255, 255, 255, 0.25);
  border-radius: 50%;
  transform: rotate(-15deg);
}

.stems {
  position: absolute;
  bottom: clamp(42px, 13vw, 65px);
  left: 50%;
  transform: translateX(-50%);
}

.stem {
  position: absolute;
  width: clamp(2px, 0.6vw, 3px);
  background: linear-gradient(to top, #5a9e6f, #82c99a);
  border-radius: 2px;
  transform-origin: bottom center;
}

.stem-1 {
  height: clamp(72px, 22vw, 110px);
  left: 0;
  bottom: 0;
  transform: rotate(-12deg);
}

.stem-2 {
  height: clamp(85px, 26vw, 130px);
  left: clamp(5px, 1.6vw, 8px);
  bottom: 0;
  transform: rotate(3deg);
}

.stem-3 {
  height: clamp(68px, 21vw, 105px);
  left: clamp(10px, 3.2vw, 16px);
  bottom: 0;
  transform: rotate(15deg);
}

.flower {
  position: absolute;
  top: -14px;
  left: 50%;
  transform: translateX(-50%);
  width: clamp(20px, 6vw, 30px);
  height: clamp(20px, 6vw, 30px);
}

.petal {
  position: absolute;
  width: clamp(9px, 2.8vw, 14px);
  height: clamp(13px, 4vw, 20px);
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform-origin: bottom center;
}

.flower-1 .petal { background: linear-gradient(to top, #ffa085, #ff6b6b); }
.flower-2 .petal { background: linear-gradient(to top, #ff9ecf, #e24f8e); }
.flower-3 .petal { background: linear-gradient(to top, #c9a0ff, #9b59d0); }

.p1 { transform: translate(-50%, -100%) rotate(0deg); }
.p2 { transform: translate(-50%, -100%) rotate(72deg); }
.p3 { transform: translate(-50%, -100%) rotate(144deg); }
.p4 { transform: translate(-50%, -100%) rotate(216deg); }
.p5 { transform: translate(-50%, -100%) rotate(288deg); }

.center {
  position: absolute;
  width: clamp(6px, 2vw, 10px);
  height: clamp(6px, 2vw, 10px);
  background: var(--honey);
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 1;
}

.flower-1 { animation: bloom 2s ease 0.8s both; }
.flower-2 { animation: bloom 2s ease 1.2s both; }
.flower-3 { animation: bloom 2s ease 1.6s both; }

@keyframes bloom {
  0% {
    transform: translateX(-50%) scale(0);
    opacity: 0;
  }
  60% {
    transform: translateX(-50%) scale(1.15);
    opacity: 1;
  }
  100% {
    transform: translateX(-50%) scale(1);
    opacity: 1;
  }
}

.falling-petals {
  position: absolute;
  top: 20px;
  left: 0;
  right: 0;
}

.fpetal {
  position: absolute;
  font-size: clamp(0.65rem, 2vw, 0.9rem);
  opacity: 0;
}

.fp1 {
  left: 20%;
  animation: fall 6s ease-in 2.5s infinite;
}

.fp2 {
  left: 65%;
  animation: fall 7s ease-in 3.5s infinite;
}

.fp3 {
  left: 45%;
  animation: fall 5.5s ease-in 4s infinite;
}

@keyframes fall {
  0% {
    opacity: 0;
    transform: translateY(0) rotate(0deg);
  }
  10% {
    opacity: 0.8;
  }
  100% {
    opacity: 0;
    transform: translateY(clamp(120px, 35vw, 180px)) rotate(200deg) translateX(20px);
  }
}
</style>
