<template>
    <div class="relative w-full h-screen flex items-center justify-center bg-brown-800 font-pixel px-2">
        <!-- Fondo -->
        <img src="/images/stardew_valley_sky.jpg" alt="Fondo cielo"
            class="absolute inset-0 w-full h-full object-cover z-0" />

        <!-- Panel estilo Stardew -->
        <div
            class="relative z-10 flex flex-col bg-[#f3c178] border-4 border-[#a06229] rounded-lg shadow-xl max-w-4xl w-full min-h-[250px] overflow-hidden">

            <!-- Contenido interior -->
            <div class="flex flex-col sm:flex-row h-full">
                <!-- Texto -->
                <div class="flex-1 p-4 text-black flex flex-col justify-between max-h-[200px] overflow-y-auto">
                    <p v-if="current_response" class="text-lg leading-snug break-words whitespace-pre-line">
                        {{ current_response }}
                    </p>
                </div>

                <!-- Personaje -->
                <div class="flex flex-col items-center border-l-4 border-[#9e6524] px-3 py-4 w-full sm:w-[160px]"
                    style="background-image: url('/images/ui/wood.png'); background-size: cover;">
                    <!-- Marco del personaje con fondo -->
                    <div class="relative w-[96px] h-[96px] mb-3">
                        <!-- Imagen de Korbus por delante -->
                        <img src="/images/village/Krobus_Happy.png" alt="Korbus"
                            class="absolute inset-0 w-full h-full object-contain z-20" />
                        <!-- Marco por detrás -->
                        <img src="/images/ui/portrait-frame.jpg" alt="Marco"
                            class="absolute inset-0 w-full h-full z-10 pointer-events-none" />
                    </div>

                    <!-- Nombre -->
                    <div
                        class="bg-[#f3e1b3] border-2 border-[#9e6524] rounded px-4 py-1 text-sm text-black font-bold shadow-sm">
                        {{ character_name }}
                    </div>
                </div>
            </div>

            <!-- Input + botón -->
            <div class="flex items-center gap-2 px-4 py-3 border-t border-[#a06229] bg-[#f3c178]">
                <input v-model="user_input" @keydown.enter="sendMessage"
                    class="flex-1 px-3 py-2 bg-[#fff5dd] border border-[#a06229] rounded-md text-black placeholder:text-[#a06229] focus:outline-none"
                    placeholder="Escribe tu mensaje..." />

                <button @click="sendMessage"
                    class="px-4 py-2 bg-[#ecd9b0] border-2 border-[#9e6524] rounded-md shadow-sm text-black hover:brightness-95 transition">
                    Enviar
                </button>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const current_response = ref("")
const user_input = ref("")
const character_name = "Korbus"

const sendMessage = async () => {
    if (!user_input.value.trim()) return

    const prompt = user_input.value
    user_input.value = ""
    current_response.value = "Esperando respuesta..."

    try {
        console.log("prompt", prompt)
        const res = await fetch("https://stardew-valley-chatbot.vercel.app/open-ai/generate-conversation", {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
            },
            body: JSON.stringify({ prompt }),
        })

        const data = await res.json()
        current_response.value = data.content || "Sin respuesta válida."
    } catch (err) {
        console.error(err)
        current_response.value = "Ocurrió un error al contactar con el servidor."
    }
}

onMounted(() => {
    // Podrías poner lógica extra si quieres algo al cargar
})
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=VT323&display=swap');

.font-pixel {
    font-family: 'VT323', monospace;
}

.bg-brown-800 {
    background-color: #3b2d1f;
}
</style>
