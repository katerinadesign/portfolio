<script setup lang="ts">
import StayloCase from '@/components/cases/staylo/StayloCase.vue'

// Отдельная страница кейса Staylo (как у Mindset).
// Корень — один элемент, без комментариев рядом: иначе ломается переход между страницами (Transition)
</script>

<template>
  <article class="flex w-full flex-col gap-2">
    <StayloCase />
  </article>
</template>
