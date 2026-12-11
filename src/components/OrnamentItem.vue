<template>
  <button
    type="button"
    class="ornament"
    :style="styleObject"
    :aria-label="`${card.fromName}님이 ${card.toName}님에게 보낸 카드 보기`"
    @click="$emit('click')"
  >
    {{ emoji }}
  </button>
</template>

<script setup lang="ts">
import { computed, type CSSProperties } from 'vue'
import type { Card, OrnamentType } from '@/stores/cards'

const props = defineProps<{
  x: number
  y: number
  card: Card
}>()

const emit = defineEmits<{
  (e: 'click'): void
}>()

// BE enum(대문자) 기준으로 매핑
const emojiByType: Record<OrnamentType, string> = {
  GIFT: '🎁',
  RIBBON: '🎀',
  BELL: '🔔',
  SNOW: '❄️',
  HEART: '♥️',
  DOLL: '🧸',
}

// ornamentType이 null/undefined일 수도 있으니 기본값 GIFT로
const emoji = computed(() => {
  const type: OrnamentType = props.card.ornamentType ?? 'GIFT'
  return emojiByType[type] ?? '🎁'
})

// style을 CSSProperties로 명시해서 TS 에러 제거
const styleObject = computed<CSSProperties>(() => ({
  position: 'absolute',
  left: `${props.x}%`,
  top: `${props.y}%`,
  transform: 'translate(-50%, -50%)',
}))
</script>

<style scoped>
.ornament {
  width: 30px;
  height: 30px;
  border-radius: 48% 52% 51% 49%;
  border: 1px solid #c4a46c;
  cursor: pointer;
  background: #fff6e5;
  box-shadow: 0 2px 3px rgba(78, 66, 44, 0.16);

  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;

  /* 기본: 둥둥 떠다니기 */
  animation: float 4s ease-in-out infinite;
  transition: transform 0.2s ease;
}

.ornament:focus-visible {
  outline: 2px solid #9b4350;
  outline-offset: 3px;
  z-index: 1;
}

/* hover: 살짝 커지고 흔들 */
.ornament:hover {
  animation: wiggle 0.7s ease-in-out infinite;
  transform: translate(-50%, -50%) scale(1.12);
}

@keyframes float {
  0% {
    transform: translate(-50%, -50%) translateY(0);
  }
  50% {
    transform: translate(-50%, -50%) translateY(-4px);
  }
  100% {
    transform: translate(-50%, -50%) translateY(0);
  }
}

@keyframes wiggle {
  0%,
  100% {
    transform: translate(-50%, -50%) rotate(-6deg) scale(1.12);
  }
  50% {
    transform: translate(-50%, -50%) rotate(6deg) scale(1.12);
  }
}

@media (prefers-reduced-motion: reduce) {
  .ornament,
  .ornament:hover {
    animation: none;
    transition: none;
  }
}
</style>
