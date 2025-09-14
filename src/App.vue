<script setup>
import { ref } from 'vue'
import GameSelector from '@/components/GameSelector.vue'
import GameChat from '@/components/GameChat.vue'

const selectedGame = ref(null)
const handleSelect = (id) => { selectedGame.value = id }
</script>

<template>
  <main class="min-h-screen flex flex-col items-center justify-center">
    <Transition name="fade-scale" mode="out-in">
      <GameSelector v-if="!selectedGame" key="selector" @select="handleSelect" />
      <GameChat v-else key="chat" :game-id="selectedGame" @back="selectedGame = null" />
    </Transition>
  </main>
</template>

<style scoped>
.fade-scale-enter-active,
.fade-scale-leave-active {
  transition: opacity 200ms ease, transform 200ms ease;
}
.fade-scale-enter-from,
.fade-scale-leave-to {
  opacity: 0;
  transform: scale(0.98);
}
</style>
