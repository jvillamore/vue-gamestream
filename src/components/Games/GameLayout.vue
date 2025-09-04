<script setup>
import { useSlots } from 'vue'

const useSlot= useSlots();

console.log(useSlot.title);
</script>

<template>
  <section>
    <slot name="title"></slot>
    <h2 v-if="useSlot.title===undefined">Recent games</h2>
    <div class="game-layout">
      <slot />
    </div>
  </section>
</template>

<style scoped>
.game-layout {
  display: grid;
  gap: 2rem;
  margin: 1rem auto;
  max-width: 90%;
}
</style>
