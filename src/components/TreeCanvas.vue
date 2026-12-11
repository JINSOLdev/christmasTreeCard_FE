<template>
  <div class="tree-canvas">
    <div class="sky">
      <div class="snow snow-1" aria-hidden="true"></div>
      <div class="snow snow-2" aria-hidden="true"></div>
      <div class="snow snow-3" aria-hidden="true"></div>
      <div class="snow snow-4" aria-hidden="true"></div>
      <div class="snow snow-5" aria-hidden="true"></div>
      <div class="snow snow-6" aria-hidden="true"></div>
      <span class="illustration-star star-left" aria-hidden="true">✳</span>
      <span class="illustration-star star-right" aria-hidden="true">✧</span>

      <!-- 트리 이미지 -->
      <div class="tree-wrapper">
        <img
          src="../assets/tree-illustrated.png"
          class="tree-image"
          alt="금빛 별과 가랜드로 꾸민, 손으로 그린 초록 크리스마스 트리"
          width="1280"
          height="1280"
          fetchpriority="high"
          draggable="false"
        />

        <!-- 오너먼트들 (트리 위에 달림) -->
        <OrnamentItem
          v-for="ornament in ornaments"
          :key="ornament.id"
          :x="ornament.x"
          :y="ornament.y"
          :card="ornament.card"
          @click="onClickOrnament(ornament.card)"
        />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import OrnamentItem from './OrnamentItem.vue'
import type { Card } from '@/stores/cards'

type Ornament = {
  id: string
  x: number
  y: number
  card: Card
}

const props = defineProps<{
  ornaments: Ornament[]
}>()

const emit = defineEmits<{
  (e: 'select-card', card: Card): void
}>()

function onClickOrnament(card: Card) {
  emit('select-card', card)
}
</script>

<style scoped>
.tree-canvas {
  display: flex;
  justify-content: center;
  width: 100%;
}

.sky {
  position: relative;
  width: min(100%, 344px);
  aspect-ratio: 4 / 5;
  border: 1px solid #d8d0bd;
  border-radius: 48% 48% 8px 8px / 34% 34% 8px 8px;
  background-color: #eeeade;
  background-image: radial-gradient(#a494761c 0.7px, transparent 0.7px);
  background-size: 4px 4px;
  box-shadow:
    0 7px 0 -3px #f7f2e8,
    0 8px 0 -3px #d8d0bd;
  overflow: hidden;
}

/* 트리 */
.tree-wrapper {
  position: absolute;
  inset: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1;
}

.tree-image {
  width: 100%;
  height: auto;
  pointer-events: none;
  user-select: none;
}

.illustration-star {
  position: absolute;
  color: #b48b4c;
  line-height: 1;
}

.star-left {
  top: 31%;
  left: 14%;
  font-size: 22px;
  transform: rotate(-12deg);
}

.star-right {
  top: 22%;
  right: 18%;
  font-size: 28px;
  transform: rotate(12deg);
}

/* 공통 눈 스타일 */
.snow {
  position: absolute;
  width: 3px;
  height: 3px;
  background: #fffcf1;
  border-radius: 50%;
  opacity: 0.7;
  animation-name: snow-fall;
  animation-timing-function: linear;
  animation-iteration-count: infinite;
}

/* 레이어 1 */
.snow-1 {
  top: -80px;
  left: 0;
  animation-duration: 8s;
  animation-delay: 0s;
  box-shadow:
    10px -60px white,
    40px -25px white,
    70px -5px white,
    100px -45px white,
    130px -15px white,
    160px -35px white,
    190px -10px white,
    220px -50px white,
    250px -20px white;
}

/* 레이어 2 */
.snow-2 {
  top: -90px;
  left: 15px;
  animation-duration: 9s;
  animation-delay: 1s;
  box-shadow:
    5px -40px white,
    35px -10px white,
    65px -55px white,
    95px -20px white,
    125px -70px white,
    155px -30px white,
    185px -5px white,
    215px -45px white,
    245px -15px white;
}

/* 레이어 3 */
.snow-3 {
  top: -100px;
  left: 30px;
  animation-duration: 10s;
  animation-delay: 2s;
  box-shadow:
    0px -75px white,
    30px -35px white,
    60px -5px white,
    90px -50px white,
    120px -25px white,
    150px -65px white,
    180px -15px white,
    210px -40px white,
    240px -10px white;
}

/* 레이어 4 */
.snow-4 {
  top: -85px;
  left: 5px;
  animation-duration: 8.5s;
  animation-delay: 0.5s;
  box-shadow:
    20px -55px white,
    50px -15px white,
    80px -40px white,
    110px -5px white,
    140px -60px white,
    170px -25px white,
    200px -70px white,
    230px -20px white;
}

/* 레이어 5 */
.snow-5 {
  top: -95px;
  left: 25px;
  animation-duration: 9.5s;
  animation-delay: 1.5s;
  box-shadow:
    15px -65px white,
    45px -30px white,
    75px -10px white,
    105px -55px white,
    135px -20px white,
    165px -75px white,
    195px -35px white,
    225px -5px white;
}

/* 레이어 6 */
.snow-6 {
  top: -105px;
  left: 35px;
  animation-duration: 11s;
  animation-delay: 3s;
  box-shadow:
    10px -50px white,
    40px -80px white,
    70px -25px white,
    100px -60px white,
    130px -15px white,
    160px -45px white,
    190px -5px white,
    220px -70px white;
}

@keyframes snow-fall {
  0% {
    transform: translateY(-60px);
  }
  100% {
    transform: translateY(420px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .snow {
    animation: none;
  }
}
</style>
