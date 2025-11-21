<script setup>
// Import gambar dari folder assets
// Pastikan nama file di folder assets kamu sama persis (besar kecil hurufnya)
import bannerImage from '../assets/about-banner.jpg' 
import historyImage from '../assets/about-history.jpg'
import storyImage from '../assets/about-story.jpg'
</script>

<template>
  <section id="about" class="bg-[#F3E5D0] min-h-screen pb-20">
    
    <div class="relative w-full h-[300px] md:h-[400px] overflow-hidden">
      <img 
        :src="bannerImage" 
        alt="About Us Banner" 
        class="w-full h-full object-cover"
      />
      <div class="absolute inset-0 bg-black/30"></div>
      
      <div class="absolute inset-0 flex items-center justify-center">
        <h1 class="text-white text-4xl md:text-6xl font-bold uppercase tracking-widest shadow-lg">
          About Us
        </h1>
      </div>
    </div>

    <div class="max-w-5xl mx-auto px-6 md:px-12">

      <div class="mt-16 text-center">
        <h2 class="text-3xl font-bold text-[#3E2723] uppercase mb-6 tracking-wide font-serif">
          Our History
        </h2>
        <p class="text-stone-800 leading-relaxed max-w-4xl mx-auto text-sm md:text-base font-medium">
          Sejarah Al-Hidayah Tailor berakar dari hasrat untuk menghadirkan kualitas jahitan superior di jantung Kota Minyak. Kami resmi didirikan pada tahun 2003, dengan dedikasi penuh pada keahlian tangan (craftsmanship) yang otentik. Sejak hari itu, lokasi kami di Jalan Siaga Alas No. 12, RT 37, Balikpapan, telah menjadi saksi bisu setiap pakaian custom berkualitas yang kami ciptakan. Kami terus berupaya menghormati warisan keterampilan menjahit sambil membangun reputasi sebagai penjahit terpercaya di komunitas Balikpapan.
        </p>
        
        <div class="mt-8 flex justify-center">
          <img 
            :src="historyImage" 
            alt="Sejarah Toko" 
            class="w-64 h-48 md:w-80 md:h-56 object-cover rounded-2xl shadow-lg grayscale hover:grayscale-0 transition-all duration-500"
          />
        </div>
      </div>

      <div class="mt-16 text-center">
        <h2 class="text-3xl font-bold text-[#3E2723] uppercase mb-6 tracking-wide font-serif">
          Our Story
        </h2>
        <p class="text-stone-800 leading-relaxed max-w-4xl mx-auto text-sm md:text-base font-medium mb-4">
          Sejak pembukaan di Jalan Siaga Atas, Al-Hidayah Tailor berkomitmen memberikan presisi tak tertandingi untuk pakaian formal, seragam korporat, dan bespoke di Balikpapan. Kami memulainya dengan satu prinsip: potongan yang sempurna adalah kunci menuju kepercayaan diri klien.
        </p>
        <p class="text-stone-800 leading-relaxed max-w-4xl mx-auto text-sm md:text-base font-medium">
          Selama lebih dari dua dekade, kami telah mengadaptasi teknik pengukuran modern dan memperluas katalog kami dengan kain-kain premium terbaik yang tahan lama dan elegan. Kami memastikan setiap produk kami luar biasa, stylish, dan awet, menjadikan kami pilihan utama bagi mereka yang mendambakan kualitas tanpa kompromi.
        </p>

        <div class="mt-8 flex justify-center">
          <img 
            :src="storyImage" 
            alt="Proses Menjahit" 
            class="w-64 h-48 md:w-80 md:h-56 object-cover rounded-2xl shadow-lg grayscale hover:grayscale-0 transition-all duration-500"
          />
        </div>
      </div>

    </div>
  </section>
</template>