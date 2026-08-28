<script setup>
import { ref } from 'vue'
import awardBpjs from '../assets/uploads/award-bpjs.jpg'
import awardAkreditasi from '../assets/uploads/award-akreditasi.jpg'
import awardIkm from '../assets/uploads/award-ikm.jpg'

const awards = ref([
  {
    image: awardBpjs,
    title: 'Puskesmas Borong Rappoa Raih Penghargaan Digitalisasi Layanan Bintang 3 dari BPJS Kesehatan',
    description: 'Pusat Kesehatan Masyarakat (Puskesmas) Borong Rappoa, kecamatan Kindang, meraih penghargaan transformasi digitalisasi layanan JKN dari BPJS Kesehatan. Dari 21 Puskesmas yang ada di Bulukumba, hanya Puskesmas Borong Rappoa yang meraih penghargaan dari BPJS Kesehatan.',
    icon: 'fa-award',
    givenBy: 'Direktur Teknologi Informasi BPJS Kesehatan Edwin Aristiawan',
    year: '2025',
  },
  {
    image: awardAkreditasi,
    title: 'Akreditasi PARIPURNA (Bintang 5) - Teruji',
    description: 'Predikat kelulusan tertinggi dari Kementerian Kesehatan atas kepatuhan standar mutu pelayanan.',
    icon: 'fa-star',
    givenBy: 'Kementerian Kesehatan RI',
    year: null,
  },
  {
    image: awardIkm,
    title: 'PENILAIAN IKM',
    description: 'Terima kasih atas penilaian yang saudara berikan.',
    icon: 'fa-award',
    givenBy: '',
    year: '2026',
  },
])
</script>

<template>
  <div class="py-20 relative z-10 border-t border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-20">
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-16 perspective-1000">
        <p class="text-3xl md:text-4xl font-extrabold text-white tracking-tight mb-4 flex items-center justify-center gap-3 drop-shadow-lg">
          <i class="fas fa-trophy text-yellow-400 drop-shadow-[0_0_15px_rgba(250,204,21,0.5)]"></i>
          Prestasi & Penghargaan
        </p>
        <p class="text-lg text-slate-400">
          Pencapaian dan penghargaan yang telah kami raih sebagai bukti komitmen pelayanan terbaik.
        </p>
      </div>

      <!-- Award Cards Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div v-for="(award, index) in awards" :key="index"
          class="group bg-slate-800/20 backdrop-blur-sm rounded-3xl border border-white/10 shadow-lg hover:shadow-[0_8px_30px_rgba(250,204,21,0.15)] transition-all duration-500 overflow-hidden">

          <!-- Photo Area -->
          <div class="relative overflow-hidden bg-slate-900 border-b border-white/5" style="aspect-ratio: 16/10;">
            <img :src="award.image" :alt="award.title"
              class="object-cover w-full h-full group-hover:scale-110 group-hover:rotate-1 opacity-80 group-hover:opacity-100 transition-all duration-700">
            <div class="absolute inset-0 bg-gradient-to-t from-slate-900 via-slate-900/40 to-transparent"></div>

            <!-- Icon Badge -->
            <div class="absolute top-4 right-4 w-12 h-12 bg-blue-500/90 backdrop-blur-md text-white rounded-xl flex items-center justify-center text-xl shadow-[0_4px_20px_rgba(0,0,0,0.5)] border border-white/20 transform rotate-3 group-hover:-rotate-3 transition-transform duration-300">
              <i :class="['fas', award.icon]"></i>
            </div>

            <!-- Year Badge -->
            <div v-if="award.year" class="absolute bottom-4 left-4 right-4">
              <span class="px-3 py-1 bg-slate-800/80 text-blue-400 text-xs font-bold rounded-lg shadow-sm backdrop-blur-md border border-white/10">
                {{ award.year }}
              </span>
            </div>
          </div>

          <!-- Content Area -->
          <div class="p-6 relative">
            <div class="absolute inset-0 bg-gradient-to-t from-blue-500/5 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
            <h3 class="text-lg font-bold text-white mb-2 leading-tight group-hover:text-blue-400 transition-colors drop-shadow-sm">
              {{ award.title }}
            </h3>
            <p class="text-slate-400 text-sm leading-relaxed mb-4">
              {{ award.description }}
            </p>
            <div v-if="award.givenBy" class="flex items-center gap-2 text-xs font-medium text-slate-500">
              <i class="fas fa-award text-blue-400/70"></i>
              Diberikan oleh: <span class="text-slate-300">{{ award.givenBy }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- CTA Button -->
      <div class="mt-16 text-center">
        <a href="#" class="inline-flex items-center gap-3 px-8 py-4 bg-transparent text-white font-bold border-2 border-white/20 rounded-full shadow-[0_0_20px_rgba(255,255,255,0.05)] hover:border-white/50 hover:bg-white/5 transition-all duration-300 hover:shadow-[0_0_30px_rgba(255,255,255,0.1)] hover:-translate-y-1">
          Lihat Semua Prestasi & Informasi <i class="fas fa-arrow-right text-sm"></i>
        </a>
      </div>
    </div>
  </div>
</template>
