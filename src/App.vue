<script setup lang="ts"></script>

<template>
  <div class="event-page min-h-screen flex flex-col">
    <header class="event-header text-center">
      <p class="event-eyebrow">마음을 모아, 크리스마스</p>
      <h1 class="event-title">Merry <em>Christmas</em></h1>
      <p class="event-description">따뜻한 한마디를 걸어, 우리만의 트리를 완성해요.</p>

      <nav class="event-nav" aria-label="메인 메뉴">
        <RouterLink to="/">트리 보기</RouterLink>
        <RouterLink to="/cards">카드 모아보기</RouterLink>
      </nav>
    </header>

    <main class="event-main flex-1 flex justify-center">
      <RouterView />
    </main>
  </div>
</template>
