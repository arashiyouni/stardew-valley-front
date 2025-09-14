<template>
  <div
    class="relative w-full h-screen flex items-center justify-center font-sans px-2"
    :style="{ backgroundColor: theme.pageBg }"
  >
    <!-- Background image -->
    <img :src="gameCfg.background" :alt="`${gameCfg.label} background`"
         class="absolute inset-0 w-full h-full object-cover z-0" />

    <!-- Panel -->
    <div
      class="relative z-10 flex flex-col border-4 rounded-xl shadow-2xl w-full max-w-5xl h-[85vh] md:h-[70vh] overflow-hidden"
      :style="{ backgroundColor: theme.panelBg, borderColor: theme.border }"
    >
      <!-- Header with back + title -->
  <div class="flex items-center justify-between px-4 py-3 border-b shrink-0" :style="{ borderColor: theme.border }">
        <button @click="$emit('back')"
                class="inline-flex items-center gap-2 px-3 py-1.5 rounded-md text-sm shadow"
                :style="{ backgroundColor: lighten(theme.panelBg, 0.08), color: theme.text, border: `1px solid ${theme.border}` }">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-5 h-5"><path fill-rule="evenodd" d="M20 12a1 1 0 0 1-1 1H8.414l4.293 4.293a1 1 0 1 1-1.414 1.414l-6-6a1 1 0 0 1 0-1.414l6-6a1 1 0 0 1 1.414 1.414L8.414 11H19a1 1 0 0 1 1 1z" clip-rule="evenodd"/></svg>
          Back
        </button>
        <div class="flex items-center gap-3">
          <img :src="gameCfg.profile" :alt="gameCfg.displayName" class="w-8 h-8 rounded-md object-cover border" :style="{ borderColor: theme.border }" />
          <h2 class="text-base font-semibold" :style="{ color: theme.text }">{{ gameCfg.label }} Chat</h2>
        </div>
      </div>

      <div class="flex flex-col sm:flex-row flex-1 min-h-0">
        <!-- Text/messages area -->
        <div ref="scrollEl" class="flex-1 min-h-0 p-5 flex flex-col gap-3 overflow-y-auto"
             :style="{ color: theme.text }">
          <div v-if="messages.length === 0 && !isTyping" class="flex-1 flex items-center justify-center">
            <div class="text-center opacity-80">
              <p class="text-sm">Pregunta Cualquier Cosa Acerca de:</p>
              <p class="text-lg font-semibold">{{ gameCfg.label }}</p>
              <p class="text-xs mt-1">tips, creaciones, historia, secretos...</p>
            </div>
          </div>

          <template v-else>
            <template v-for="(m, idx) in messages" :key="idx">
              <div :class="['bubble', m.role]" :style="bubbleStyle(m)">
                <p class="whitespace-pre-wrap break-words">{{ m.content }}</p>
              </div>
            </template>

            <!-- Typing indicator -->
            <div v-if="isTyping" class="bubble bot" :style="bubbleStyle({ role: 'bot' })">
              <span class="dots"><i></i><i></i><i></i></span>
            </div>
          </template>
        </div>

        <!-- Character side -->
  <div class="hidden sm:flex sm:flex-col sm:items-center px-4 py-5 w-full sm:w-[180px] md:w-[200px] border-l-4"
             :style="{ borderColor: theme.sideBorder, backgroundImage: usesFrame ? `url(${stardewWood})` : 'none', backgroundSize: 'cover' }">
          <div class="relative w-[128px] h-[128px] mb-3">
            <img :src="gameCfg.profile" :alt="gameCfg.displayName"
                 class="absolute inset-0 w-full h-full object-cover rounded-md z-20 border border-white/20" />
            <img v-if="usesFrame" :src="stardewFrame" alt="Frame"
                 class="absolute inset-0 w-full h-full z-10 pointer-events-none" />
          </div>
          <div class="rounded px-4 py-1 text-sm font-bold shadow-sm"
               :style="{ backgroundColor: lighten(theme.panelBg, 0.15), color: theme.text, border: `2px solid ${theme.sideBorder}` }">
            {{ gameCfg.displayName }}
          </div>
        </div>
      </div>

      <!-- Input row -->
  <div class="flex items-center gap-2 px-4 py-3 border-t shrink-0"
           :style="{ backgroundColor: theme.panelBg, borderColor: theme.border }">
        <input v-model="userInput" @keydown.enter="sendMessage"
               class="flex-1 px-3 py-2 rounded-md placeholder-opacity-70 focus:outline-none"
               :placeholder="`Pregunta acerca de ${gameCfg.label}...`"
               :style="{ backgroundColor: theme.inputBg, color: theme.text, border: `1px solid ${theme.border}` }" />

  <button @click="sendMessage" :disabled="isTyping"
    class="px-4 py-2 rounded-md shadow-sm hover:brightness-95 transition inline-flex items-center gap-2 disabled:opacity-60 disabled:cursor-not-allowed"
                :style="{ backgroundColor: theme.button, color: '#000', border: `2px solid ${theme.sideBorder}` }">
    <svg v-if="isTyping" class="animate-spin h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor"><circle class="opacity-25" cx="12" cy="12" r="10" stroke-width="4"></circle><path class="opacity-75" d="M4 12a8 8 0 018-8" stroke-width="4"></path></svg>
    <span>Enviar</span>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, watch, nextTick } from 'vue'
import { getGameById } from '@/config/games.js'

// Stardew frame/wood used only when usesPortraitFrame = true
const stardewFrame = '/images/ui/portrait-frame.jpg'
const stardewWood = '/images/ui/wood.png'

const emit = defineEmits(['back'])
const props = defineProps({ gameId: { type: String, required: true } })

const gameCfg = computed(() => getGameById(props.gameId) || getGameById('stardew_valley'))
const theme = computed(() => gameCfg.value.theme)
const usesFrame = computed(() => !!gameCfg.value.usesPortraitFrame)

const userInput = ref('')
const messages = ref([]) // { role: 'user' | 'bot', content: string }[]
const isTyping = ref(false)
const scrollEl = ref(null)

const API_BASE = import.meta.env.VITE_API_BASE || 'http://localhost:3000'

const sendMessage = async () => {
  if (!userInput.value.trim()) return
  const prompt = userInput.value
  userInput.value = ''
  messages.value.push({ role: 'user', content: prompt })
  isTyping.value = true
  await nextTick(); scrollToBottom()
  try {
  const res = await fetch(`${API_BASE}/open-ai/generate-conversation`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ prompt, game: gameCfg.value.id }),
    })
    const data = await res.json()
    messages.value.push({ role: 'bot', content: data.content || 'No valid response.' })
  } catch (e) {
    console.error(e)
    messages.value.push({ role: 'bot', content: 'Error contacting server.' })
  }
  isTyping.value = false
  await nextTick(); scrollToBottom()
}

watch(() => props.gameId, () => {
  // Clear previous conversation when switching games (simple behavior)
  messages.value = []
})

// Small util to lighten hex colors for badge background
function lighten(hex, ratio = 0.1) {
  try {
    const c = hex.replace('#','')
    const num = parseInt(c, 16)
    let r = (num >> 16) & 0xff
    let g = (num >> 8) & 0xff
    let b = num & 0xff
    r = Math.min(255, Math.round(r + (255 - r) * ratio))
    g = Math.min(255, Math.round(g + (255 - g) * ratio))
    b = Math.min(255, Math.round(b + (255 - b) * ratio))
    return `#${((1 << 24) + (r << 16) + (g << 8) + b).toString(16).slice(1)}`
  } catch {
    return hex
  }
}

function bubbleStyle(m) {
  const isUser = m.role === 'user'
  return {
    backgroundColor: isUser ? lighten(theme.value.button, 0.2) : lighten(theme.value.panelBg, 0.15),
    color: isUser ? '#000' : theme.value.text,
    border: `1px solid ${theme.value.border}`,
    alignSelf: isUser ? 'flex-end' : 'flex-start',
  }
}

function scrollToBottom() {
  const el = scrollEl.value
  if (!el) return
  el.scrollTop = el.scrollHeight
}
</script>

<style scoped>
/* Use a readable font by default; Stardew uses VT323 inside its own component previously */
.bubble {
  max-width: 85%;
  padding: 10px 12px;
  border-radius: 12px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.15);
}
.bubble + .bubble { margin-top: 6px }
.bubble.user { border-top-right-radius: 4px }
.bubble.bot { border-top-left-radius: 4px }

/* Typing dots */
.dots { display: inline-flex; gap: 4px; align-items: center }
.dots i {
  width: 6px; height: 6px; border-radius: 50%; background: currentColor; opacity: 0.6;
  animation: blink 1s infinite ease-in-out;
}
.dots i:nth-child(2) { animation-delay: 0.15s }
.dots i:nth-child(3) { animation-delay: 0.3s }
@keyframes blink { 0%, 80%, 100% { opacity: 0.2 } 40% { opacity: 1 } }
</style>
