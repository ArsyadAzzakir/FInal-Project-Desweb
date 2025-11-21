<script setup>
import { ScissorsIcon, RulerIcon, ShirtIcon, StarIcon } from 'lucide-vue-next'

const services = [
  {
    title: 'Custom Tailoring',
    description: 'Pembuatan jas, kemeja, dan celana dengan ukuran presisi yang disesuaikan khusus untuk bentuk tubuh Anda.',
    icon: RulerIcon
  },
  {
    title: 'Wedding & Formal',
    description: 'Spesialisasi dalam pakaian pernikahan, tuxedo, dan busana formal yang elegan untuk momen spesial Anda.',
    icon: StarIcon
  },
  {
    title: 'Uniforms',
    description: 'Layanan pembuatan seragam korporat atau instansi dengan kualitas jahitan yang konsisten dan rapi.',
    icon: ShirtIcon
  },
  {
    title: 'Alterations',
    description: 'Layanan permak profesional untuk menyesuaikan pakaian lama Anda agar pas kembali saat dikenakan.',
    icon: ScissorsIcon
  }
]
</script>

<template>
  <section id="services" class="bg-[#F3E5D0] py-20 px-6">
    <div class="max-w-6xl mx-auto">
      
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-oswald font-bold text-[#3E2723] uppercase tracking-wider mb-4">
          Our Services
        </h2>
        <div class="h-1 w-24 bg-[#3E2723] mx-auto rounded-full"></div>
        <p class="mt-4 text-stone-700 max-w-2xl mx-auto">
          Kami menawarkan berbagai layanan menjahit profesional dengan standar kualitas tertinggi.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div 
          v-for="(service, index) in services" 
          :key="index"
          class="bg-[#EADDCD]/40 border border-stone-400/30 p-8 rounded-[2rem] hover:bg-white hover:shadow-xl hover:-translate-y-2 transition-all duration-300 group cursor-default"
        >
          <div class="w-14 h-14 bg-[#3E2723] rounded-full flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
            <component :is="service.icon" class="w-7 h-7 text-[#F3E5D0]" />
          </div>

          <h3 class="text-xl font-bold text-[#3E2723] font-serif mb-3">
            {{ service.title }}
          </h3>
          <p class="text-sm text-stone-700 leading-relaxed">
            {{ service.description }}
          </p>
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