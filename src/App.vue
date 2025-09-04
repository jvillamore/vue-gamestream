<script setup>
import GameCard from './components/Games/GameCard.vue'
import LayoutHero from './components/Layout/LayoutHero.vue'
import GameLayout from './components/Games/GameLayout.vue'
import { onMounted, reactive } from 'vue'

const API_URL = 'https://gamestreamapi.herokuapp.com/api/games'

const state = reactive({
  error: null,
  isLoading: false,
  data: [],
})

const fetchGames = async () => {
  try {
    state.isLoading = true
    const response = await fetch(API_URL)
    const json = await response.json()
    state.data = json
    console.log('Games fetched:', state.data)
  } catch (error) {
    console.error(error)
    state.error = error
  } finally {
    state.isLoading = false
  }
}

onMounted(() => {
  fetchGames()
})
</script>

<template>
  <LayoutHero />
  <GameLayout>
    <template #title>
      <h1 class="text-4xl font-bold text-center mb-8">Welcome to GameStream</h1>
    </template>
    <GameCard v-for="game in state.data" :key="game.title" :game="game"></GameCard>
  </GameLayout>
  <main></main>
</template>

<style scoped>
main {
  padding: 2rem;
}
</style>
