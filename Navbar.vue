<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { ShoppingCartIcon, UserIcon, SearchIcon } from 'lucide-vue-next' 
import logoImage from '../assets/logo-alhidayah.png'

// --- MENU CONFIG ---
const menuItems = [
  { name: 'HOME', target: 'home' },
  { name: 'ABOUT US', target: 'about' },
  { name: 'SERVICES', target: 'services' },
  { name: 'PORTFOLIO', target: 'portfolio' },
  { name: 'CONTACTS', target: 'contacts' }
]

const activeIndex = ref(0) 

// --- LOGIKA SCROLL (DIPERBAIKI) ---
const scrollToSection = (targetId, index) => {
  activeIndex.value = index 
  
  // KHUSUS HOME: Paksa scroll ke paling atas (koordinat 0)
  if (targetId === 'home') {
    window.scrollTo({
      top: 0,
      behavior: 'smooth'
    })
  } 
  // UNTUK MENU LAIN: Cari elemen berdasarkan ID
  else {
    const element = document.getElementById(targetId)
    if (element) {
      // scrollIntoView bisa kadang meleset karena navbar fixed, 
      // jadi kita gunakan hitungan manual sedikit agar pas
      const y = element.getBoundingClientRect().top + window.scrollY - 100 // -100 untuk space navbar
      window.scrollTo({ top: y, behavior: 'smooth' })
    }
  }
}

// --- LOGIKA AUTO HIDE/SHOW ---
const isNavbarVisible = ref(true)

const checkVisibility = (e) => {
  const scrollY = window.scrollY
  const mouseY = e ? e.clientY : -1 
  
  if (scrollY < 50 || (mouseY >= 0 && mouseY < 100)) {
    isNavbarVisible.value = true
  } else {
    isNavbarVisible.value = false
  }
}

onMounted(() => {
  window.addEventListener('mousemove', checkVisibility)
  window.addEventListener('scroll', () => checkVisibility(null))
})

onUnmounted(() => {
  window.removeEventListener('mousemove', checkVisibility)
  window.removeEventListener('scroll', () => checkVisibility(null))
})
</script>

<template>
  <nav 
    class="fixed top-0 left-0 w-full z-50 flex items-center justify-between p-4 bg-[#F3E5D0]/95 backdrop-blur-sm shadow-sm transition-transform duration-300 ease-in-out"
    :class="[isNavbarVisible ? 'translate-y-0' : '-translate-y-full']"
  >
    
    <div class="hidden md:flex items-center border border-stone-400 rounded-full px-6 py-2 bg-[#EADDCD]/50 shadow-sm">
      <ul class="flex space-x-6">
        <li 
          v-for="(item, index) in menuItems" 
          :key="index"
          @click="scrollToSection(item.target, index)"
          class="cursor-pointer text-sm font-bold text-stone-700 hover:text-black transition-colors duration-300 relative group"
        >
          {{ item.name }}
          <span 
            class="absolute -bottom-1 left-0 h-0.5 bg-black transition-all duration-300"
            :class="activeIndex === index ? 'w-full' : 'w-0 group-hover:w-full'"
          ></span>
        </li>
      </ul>
    </div>

    <div class="flex-shrink-0 mx-4">
      <div class="w-28 h-28 flex items-center justify-center hover:scale-105 transition-transform duration-300 cursor-pointer">
        <img 
          :src="logoImage" 
          alt="Alhidayah Logo" 
          class="w-full h-full object-contain"
          @click="scrollToSection('home', 0)"
        />
      </div>
    </div>

    <div class="flex items-center gap-4 border border-stone-400 rounded-full px-4 py-2 bg-[#EADDCD]/50 w-full md:w-auto shadow-sm">
      <div class="flex items-center gap-2 border-r border-stone-400 pr-4">
        <SearchIcon class="w-5 h-5 text-stone-600" />
        <input 
          type="text" 
          placeholder="search" 
          class="bg-transparent border-none outline-none text-stone-700 placeholder-stone-500 w-24 md:w-48 focus:w-60 transition-all duration-500"
        />
      </div>
      <div class="flex gap-3 pl-2">
        <ShoppingCartIcon class="w-6 h-6 text-stone-700 hover:text-black cursor-pointer hover:scale-110 transition-transform" />
        <UserIcon class="w-6 h-6 text-stone-700 hover:text-black cursor-pointer hover:scale-110 transition-transform" />
      </div>
    </div>

  </nav>
</template>