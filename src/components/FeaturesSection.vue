<script setup>
import { ref } from 'vue'

const sectionTitle = ref({
  label: 'Layanan Unggulan',
  heading: 'Fasilitas Medis Lengkap & Modern',
  description: 'Kami menyediakan layanan kesehatan komprehensif mulai dari pemeriksaan dasar, pengobatan penyakit, hingga layanan kebidanan dan keperawatan prima.',
})

const services = ref([
  {
    icon: 'fa-stethoscope',
    title: 'KLASTER 3 USIA DEWASA & LANSIA',
    description: 'Pemeriksaan kesehatan menyeluruh oleh dokter umum yang berpengalaman dan ramah.',
    color: 'teal',
    delay: 0,
  },
  {
    icon: 'fa-tooth',
    title: 'LINTAS KLASTER GIGI & MULUT',
    description: 'Perawatan kesehatan gigi, pencabutan, pembersihan karang gigi dengan higienitas tinggi.',
    color: 'blue',
    delay: 100,
  },
  {
    icon: 'fa-baby',
    title: 'KLASTER 2 IBU DAN ANAK',
    description: 'Konsultasi kesehatan ibu hamil, imunisasi anak balita, dan layanan keluarga berencana.',
    color: 'pink',
    delay: 200,
  },
  {
    icon: 'fa-ambulance',
    title: 'LINTAS KLASTER UGD 24 Jam',
    description: 'Unit Gawat Darurat yang siaga 24 jam dengan penanganan cepat, tepat, dan sigap.',
    color: 'rose',
    delay: 300,
  },
])

function getColorClasses(color) {
  const map = {
    teal: {
      bg: 'bg-teal-500/10',
      iconBg: 'group-hover:bg-teal-500/20',
      iconText: 'text-teal-400',
      iconBorder: 'border-teal-500/30',
      titleHover: 'group-hover:text-teal-300',
      linkColor: 'text-teal-400',
    },
    blue: {
      bg: 'bg-blue-500/10',
      iconBg: 'group-hover:bg-blue-500/20',
      iconText: 'text-blue-400',
      iconBorder: 'border-blue-500/30',
      titleHover: 'group-hover:text-blue-300',
      linkColor: 'text-blue-400',
    },
    pink: {
      bg: 'bg-pink-500/10',
      iconBg: 'group-hover:bg-pink-500/20',
      iconText: 'text-pink-400',
      iconBorder: 'border-pink-500/30',
      titleHover: 'group-hover:text-pink-300',
      linkColor: 'text-pink-400',
    },
    rose: {
      bg: 'bg-rose-500/10',
      iconBg: 'group-hover:bg-rose-500/20',
      iconText: 'text-rose-400',
      iconBorder: 'border-rose-500/30',
      titleHover: 'group-hover:text-rose-300',
      linkColor: 'text-rose-400',
    },
  }
  return map[color] || map.teal
}
</script>

<template>
  <div class="py-20 relative z-10 border-t border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-16 perspective-1000">
        <h2 class="text-sm text-green-400 font-bold tracking-widest uppercase mb-3">{{ sectionTitle.label }}</h2>
        <p class="text-3xl md:text-4xl font-extrabold text-white tracking-tight mb-4 drop-shadow-lg">
          {{ sectionTitle.heading }}
        </p>
        <p class="text-lg text-slate-400">
          {{ sectionTitle.description }}
        </p>
      </div>

      <!-- Service Cards Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <a v-for="service in services" :key="service.title"
          href="#"
          class="block group relative bg-slate-800/30 backdrop-blur-md p-8 rounded-3xl border border-white/10 shadow-[0_8px_30px_rgb(0,0,0,0.12)] hover:shadow-[0_8px_30px_rgba(16,185,129,0.2)] hover:-translate-y-2 transition-all duration-300 overflow-hidden z-10">

          <!-- Decorative Gradient Blob -->
          <div :class="[getColorClasses(service.color).bg, 'absolute top-0 right-0 w-32 h-32 rounded-bl-full -mr-8 -mt-8 transition-transform duration-700 group-hover:scale-[2.5] -z-10 blur-xl']"></div>

          <!-- Icon Box -->
          <div :class="[
            'w-16 h-16 rounded-2xl bg-slate-900/50 flex items-center justify-center mb-6 group-hover:scale-110 transition-all duration-300 shadow-inner ring-1 ring-white/10',
            getColorClasses(service.color).iconText,
            getColorClasses(service.color).iconBg,
            'border',
            getColorClasses(service.color).iconBorder
          ]">
            <i :class="['fas', service.icon, 'text-3xl']"></i>
          </div>

          <!-- Title -->
          <h3 :class="['text-xl font-bold text-white mb-3 transition-colors drop-shadow-md', getColorClasses(service.color).titleHover]">
            {{ service.title }}
          </h3>

          <!-- Description -->
          <p class="text-slate-300 text-sm leading-relaxed mb-4">
            {{ service.description }}
          </p>

          <!-- Link -->
          <div :class="['flex items-center font-bold text-sm opacity-0 group-hover:opacity-100 transition-opacity translate-x-4 group-hover:translate-x-0 duration-300', getColorClasses(service.color).linkColor]">
            Selengkapnya <i class="fas fa-arrow-right ml-2 text-xs"></i>
          </div>
        </a>
      </div>
    </div>
  </div>
</template>
