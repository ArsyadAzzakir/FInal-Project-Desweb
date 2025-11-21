<script setup>
import { ref } from 'vue'
import { ChevronDownIcon } from 'lucide-vue-next'

// --- BARU DI SINI: Import gambar lokal ---
// Pastikan file home.jpg sudah ada di folder src/assets/
import homeImage from '../assets/home.jpg'

const isExpanded = ref(false)

const handleMouseEnter = () => {
  isExpanded.value = true
}

const handleMouseLeave = () => {
  isExpanded.value = false
}
</script>

<template>
  <section id="home" class="w-full pt-52 pb-10 px-4 md:px-12 flex justify-center bg-[#F3E5D0]">
    
    <div 
      class="relative w-full max-w-[1400px] rounded-[3rem] overflow-hidden shadow-2xl group transition-all duration-1000 ease-in-out bg-black"
      :class="isExpanded ? 'h-[650px]' : 'h-[300px] cursor-pointer'"
      @mouseenter="handleMouseEnter"
      @mouseleave="handleMouseLeave"
    >
      
      <img 
        :src="homeImage" 
        alt="Alhidayah Home Collection" 
        class="absolute inset-0 w-full h-full object-cover object-top transition-all duration-1000"
        :class="isExpanded ? 'scale-105 grayscale-0 brightness-100' : 'scale-100 grayscale brightness-75'"
      />

      <div class="absolute inset-0 bg-gradient-to-b from-black/40 via-transparent to-black/80 transition-opacity duration-700"></div>

      <div class="relative z-10 h-full w-full flex flex-col justify-between p-8 md:p-16 text-white">
        
        <div 
          class="flex flex-col transition-all duration-1000 ease-in-out"
          :class="isExpanded ? 'items-end text-right mt-0' : 'items-center justify-center h-full'"
        >
          
          <h1 class="text-6xl md:text-8xl lg:text-9xl font-oswald font-bold uppercase tracking-tighter drop-shadow-lg transition-all duration-700 leading-none text-center md:text-right">
            Welcome
          </h1>
          
          <div 
            class="flex flex-col items-center mt-4 text-amber-200/80 transition-opacity duration-500"
            :class="isExpanded ? 'opacity-0 hidden' : 'opacity-100 animate-bounce'"
          >
            <span class="text-xs md:text-sm tracking-widest uppercase mb-1">Explore Us</span>
            <ChevronDownIcon class="w-6 h-6" />
          </div>

          <div 
            class="max-w-xl text-sm md:text-lg leading-relaxed font-medium drop-shadow-md text-stone-100 mt-6 transition-all duration-1000 delay-300"
            :class="isExpanded ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10 pointer-events-none absolute'"
          >
            <p class="mb-4">
              Al-Hidayah Tailor. Kami adalah penjahit terpercaya dengan pengalaman bertahun-tahun yang melayani kebutuhan pakaian custom di Balikpapan.
            </p>
            <p>
              Dengan dedikasi tak terputus, kami menjamin presisi, kualitas tinggi, dan fitting sempurna.
            </p>
          </div>

        </div>

        <div 
          class="transition-all duration-1000 delay-500"
          :class="isExpanded ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-20 absolute bottom-0 left-0'"
        >
          <h2 class="text-5xl md:text-8xl font-oswald font-bold uppercase leading-none drop-shadow-xl tracking-wide">
            Alhidayah<br/>
            Collection
          </h2>
        </div>

      </div>
    </div>

  </section>
</template>

<style scoped>
.font-oswald {
  font-family: 'Oswald', sans-serif;
}
</style>