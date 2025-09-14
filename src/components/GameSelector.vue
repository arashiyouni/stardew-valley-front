<template>
  <div class="relative min-h-screen w-full overflow-hidden">
    <!-- Background image for selector view -->
    <div
      class="absolute inset-0 -z-10"
      :style="{
        backgroundImage: `url(${selectorBg})`,
        backgroundSize: 'cover',
        backgroundPosition: 'center',
      }"
    />

    <div class="w-full max-w-6xl mx-auto px-4 py-10">
      <h1 class="text-4xl font-semibold mb-8 text-white text-center drop-shadow">Selecciona un juego</h1>
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <button
          v-for="g in games"
          :key="g.id"
          @click="$emit('select', g.id)"
      class="card group relative overflow-hidden rounded-2xl transition-all duration-200 text-left shadow-lg hover:shadow-2xl transform hover:-translate-y-0.5"
          :style="{ boxShadow: `0 0 0 1px ${alpha(g.theme.border,0.35)} inset, 0 8px 24px ${alpha(g.theme.border,0.22)}` }"
        >
          <!-- Card background -->
          <img :src="g.background" :alt="g.label" class="absolute inset-0 w-full h-full object-cover opacity-80" />
          <div class="absolute inset-0"
               :style="{ background: `linear-gradient(180deg, rgba(0,0,0,0.25) 0%, rgba(0,0,0,0.55) 60%, ${alpha(g.theme.border,0.35)} 100%)` }" />

          <!-- Content -->
      <div class="relative z-10 p-4 h-44 flex flex-col justify-end">
            <div class="flex items-center gap-3">
        <img :src="g.profile" :alt="g.label + ' profile'" class="avatar w-14 h-14 object-cover rounded-lg border"
                   :style="{ borderColor: alpha(g.theme.border,0.6), backgroundColor: 'rgba(0,0,0,0.35)' }" />
              <div>
                <p class="text-white font-extrabold leading-tight text-lg tracking-wide">
                  {{ g.label }}
                </p>
                <p class="text-white/85 text-sm">Chatea con {{ g.displayName }}</p>
              </div>
            </div>

            <!-- Accent bar -->
            <div class="mt-4 h-1.5 rounded-full" :style="{ backgroundColor: alpha(g.theme.border, 0.8) }" />
          </div>

          <!-- Glow ring on hover -->
          <div class="pointer-events-none absolute inset-0 rounded-2xl opacity-0 group-hover:opacity-100 transition"
               :style="{ boxShadow: `inset 0 0 0 2px ${alpha(g.theme.border,0.75)}` }" />
        </button>
      </div>
    </div>
  </div>
 </template>

<script setup>
import { GAMES } from '@/config/games.js'
const games = GAMES
// Prefer provided background; fallback gracefully if asset missing
const selectorBg = '/images/game-selector-background.jpg'

// helper to create semi-transparent color from hex
function alpha(hex, a = 0.5) {
  try {
    const c = hex.replace('#','')
    const num = parseInt(c, 16)
    const r = (num >> 16) & 0xff
    const g = (num >> 8) & 0xff
    const b = num & 0xff
    return `rgba(${r}, ${g}, ${b}, ${a})`
  } catch {
    return `rgba(255,255,255,${a})`
  }
}
</script>

<style scoped>
/* Staggered entrance */
.card {
  opacity: 0;
  transform: translateY(6px);
  animation: card-in 320ms ease forwards;
}
.card:nth-child(1) { animation-delay: 40ms }
.card:nth-child(2) { animation-delay: 90ms }
.card:nth-child(3) { animation-delay: 140ms }
.card:nth-child(4) { animation-delay: 190ms }
.card:nth-child(5) { animation-delay: 240ms }
.card:nth-child(6) { animation-delay: 290ms }

@keyframes card-in {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Micro-interactions */
.avatar { transition: transform 180ms ease }
.card:hover .avatar { transform: scale(1.05) }
</style>
