<template>
  <div class="flex items-center">
    <span
      class="flex h-9 w-9 shrink-0 items-center justify-center rounded-xl bg-theme-brand text-xl font-bold text-white"
      >记</span
    >
    <span
      class="ml-2 text-lg font-bold tracking-wide"
      :class="{ 'hidden sm:block': props.responsive }"
      >小吾的笔记</span
    >
  </div>
</template>

<script setup>
const props = defineProps({
  responsive: {
    type: Boolean,
    default: false,
  },
});
</script>
