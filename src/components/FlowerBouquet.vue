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
          <!-- Outer petal layer -->
          <div class="petal-layer outer">
            <div class="petal" v-for="i in 16" :key="'o1-'+i" :style="{ transform: `rotate(${i * 22.5}deg)` }"></div>
          </div>
          <!-- Inner petal layer -->
          <div class="petal-layer inner">
            <div class="petal" v-for="i in 12" :key="'i1-'+i" :style="{ transform: `rotate(${i * 30}deg)` }"></div>
          </div>
          <div class="center">
            <div class="center-texture"></div>
          </div>
        </div>
      </div>
      <div class="stem stem-2">
        <div class="flower flower-2">
          <!-- Outer petal layer -->
          <div class="petal-layer outer">
            <div class="petal" v-for="i in 16" :key="'o2-'+i" :style="{ transform: `rotate(${i * 22.5}deg)` }"></div>
          </div>
          <!-- Inner petal layer -->
          <div class="petal-layer inner">
            <div class="petal" v-for="i in 12" :key="'i2-'+i" :style="{ transform: `rotate(${i * 30}deg)` }"></div>
          </div>
          <div class="center">
            <div class="center-texture"></div>
          </div>
        </div>
      </div>
      <div class="stem stem-3">
        <div class="flower flower-3">
          <!-- Outer petal layer -->
          <div class="petal-layer outer">
            <div class="petal" v-for="i in 16" :key="'o3-'+i" :style="{ transform: `rotate(${i * 22.5}deg)` }"></div>
          </div>
          <!-- Inner petal layer -->
          <div class="petal-layer inner">
            <div class="petal" v-for="i in 12" :key="'i3-'+i" :style="{ transform: `rotate(${i * 30}deg)` }"></div>
          </div>
          <div class="center">
            <div class="center-texture"></div>
          </div>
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
  z-index: 2;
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
  transform: translateX(-70%);
  z-index: 1;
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
  top: clamp(-28px, -8.5vw, -42px);
  left: 50%;
  transform: translateX(-50%);
  width: clamp(45px, 14vw, 70px);
  height: clamp(45px, 14vw, 70px);
  z-index: 3;
}

.petal-layer {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
}

.petal-layer.outer .petal {
  position: absolute;
  width: clamp(5px, 1.5vw, 8px);
  height: clamp(18px, 5.5vw, 28px);
  border-radius: 40% 40% 50% 50%;
  top: 50%;
  left: 50%;
  transform-origin: center bottom;
  margin-left: clamp(-2.5px, -0.75vw, -4px);
  margin-top: clamp(-20px, -6vw, -30px);
}

.petal-layer.inner .petal {
  position: absolute;
  width: clamp(4px, 1.2vw, 6px);
  height: clamp(14px, 4.2vw, 22px);
  border-radius: 40% 40% 50% 50%;
  top: 50%;
  left: 50%;
  transform-origin: center bottom;
  margin-left: clamp(-2px, -0.6vw, -3px);
  margin-top: clamp(-16px, -4.8vw, -24px);
}

/* Pink Gerbera */
.flower-1 .petal-layer.outer .petal {
  background: linear-gradient(to bottom, #ffc0cb 0%, #ffb3c1 50%, #ff8fa3 100%);
}
.flower-1 .petal-layer.inner .petal {
  background: linear-gradient(to bottom, #ffd4e0 0%, #ffb3c1 70%, #ff8fa3 100%);
}

/* Yellow Gerbera */
.flower-2 .petal-layer.outer .petal {
  background: linear-gradient(to bottom, #fff9d6 0%, #ffe680 50%, #ffd93f 100%);
}
.flower-2 .petal-layer.inner .petal {
  background: linear-gradient(to bottom, #fffaeb 0%, #fff2a8 70%, #ffe680 100%);
}

/* Orange Gerbera */
.flower-3 .petal-layer.outer .petal {
  background: linear-gradient(to bottom, #ff9a56 0%, #ff7f2a 50%, #ff5f00 100%);
}
.flower-3 .petal-layer.inner .petal {
  background: linear-gradient(to bottom, #ffb380 0%, #ff9a56 70%, #ff7f2a 100%);
}

.center {
  position: absolute;
  width: clamp(14px, 4.2vw, 22px);
  height: clamp(14px, 4.2vw, 22px);
  background: radial-gradient(circle at 30% 30%, #8b4513, #5a2d0c);
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 2;
  box-shadow: inset 0 clamp(1px, 0.3vw, 2px) clamp(3px, 0.9vw, 5px) rgba(0,0,0,0.5);
}

.center-texture {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background-image: 
    radial-gradient(circle at 20% 20%, rgba(139, 69, 19, 0.3) 1px, transparent 1px),
    radial-gradient(circle at 40% 30%, rgba(139, 69, 19, 0.3) 1px, transparent 1px),
    radial-gradient(circle at 60% 25%, rgba(139, 69, 19, 0.3) 1px, transparent 1px),
    radial-gradient(circle at 30% 50%, rgba(139, 69, 19, 0.3) 1px, transparent 1px),
    radial-gradient(circle at 70% 45%, rgba(139, 69, 19, 0.3) 1px, transparent 1px),
    radial-gradient(circle at 50% 70%, rgba(139, 69, 19, 0.3) 1px, transparent 1px);
  background-size: 50% 50%;
}

.flower-1 { animation: bloom 2s ease 0.8s both; }
.flower-2 { animation: bloom 2s ease 1.2s both; }
.flower-3 { animation: bloom 2s ease 1.6s both; }

@keyframes bloom {
  0% {
    transform: translateX(-50%) scale(0) rotate(-45deg);
    opacity: 0;
  }
  60% {
    transform: translateX(-50%) scale(1.1) rotate(5deg);
    opacity: 1;
  }
  100% {
    transform: translateX(-50%) scale(1) rotate(0deg);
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
