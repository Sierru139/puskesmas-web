<script setup>
import { ref } from 'vue'
import heroImage from '../assets/uploads/hero-image.jpg'

const badge = ref('Melayani Dengan Sepenuh Hati')

const heroTitle = ref({
  line1: 'Kesehatan Anda,',
  line2: 'Prioritas Utama Kami',
})

const heroDescription = ref(
  'Puskesmas Borong Rappoa menghadirkan layanan kesehatan modern, profesional, dan terpercaya dengan didukung fasilitas dokter dan tenaga medis terbaik.'
)

const stats = ref([
  { value: '3', suffix: '+', label: 'Dokter Umum & 1 Dokter Gigi' },
  { value: '9.455', suffix: '+', label: 'total Peserta BPJS Aktif' },
])

const accreditationBadge = ref({
  label: 'Terakreditasi',
  value: 'Paripurna',
})

const floatingIcons = ref([
  { icon: 'fa-capsules', class: 'text-white/20 text-6xl animate-fall-3', style: 'left: 20%; top: -20%; animation-delay: 2s;' },
  { icon: 'fa-user-md', class: 'text-green-400/20 text-7xl animate-fall-4', style: 'left: 65%; top: -15%; animation-delay: 4s;' },
  { icon: 'fa-stethoscope', class: 'text-emerald-300/20 text-5xl animate-fall-5', style: 'left: 40%; top: -35%; animation-delay: 1s;' },
  { icon: 'fa-vial', class: 'text-green-300/30 text-4xl animate-fall-1', style: 'left: 80%; top: -45%; animation-delay: 6s;' },
  { icon: 'fa-star-of-life', class: 'text-emerald-400/30 text-3xl animate-fall-2', style: 'left: 15%; top: -15%; animation-delay: 3s;' },
  { icon: 'fa-pills', class: 'text-white/30 text-2xl animate-fall-3', style: 'left: 55%; top: -25%; animation-delay: 0.5s;' },
  { icon: 'fa-laptop-medical', class: 'text-green-400/30 text-4xl animate-fall-4', style: 'left: 85%; top: -10%; animation-delay: 2.5s;' },
  { icon: 'fa-syringe', class: 'text-emerald-500/30 text-3xl animate-fall-5', style: 'left: 30%; top: -50%; animation-delay: 4.5s;' },
])
</script>

<template>
  <div class="bg-slate-900 relative overflow-hidden min-h-screen font-sans">
    <!-- Fixed Antigravity Background -->
    <div class="fixed inset-0 z-0 pointer-events-none">
      <div class="absolute inset-0 bg-[url('data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIHZpZXdCb3g9IjAgMCA2MCA2MCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48ZyBmaWxsPSJub25lIiBmaWxsLXJ1bGU9ImV2ZW5vZGQiPjxnIGZpbGw9IiM0ZmE4YTAiIGZpbGwtb3BhY2l0eT0iMC4wNSI+PHBhdGggZD0iTTM2IDM0djIwaDJWMzRoLTJ6bS0yLWhWMTRIMTR2MjBoMjB6bS0yLTh2OEgxNnYtOGgxOHptLTItOFYyNEgxOHYtOGgxNnptLTYtOGgzMHYyMGgtM0YxNi0yMFpNMzYgMzBIMTRWMTBINHYyMGg0VjMwek0wIDBoNjB2NjBIMHoiLz48L2c+PC9nPjwvc3ZnPg==')] opacity-20"></div>

      <!-- Floating Healthcare Particles -->
      <i class="fas fa-plus absolute text-green-500/10 text-[15rem] animate-fall-1" style="left: -5%; top: -10%;"></i>
      <i class="fas fa-heartbeat absolute text-emerald-500/10 text-[20rem] animate-fall-2" style="right: -10%; top: 20%; animation-delay: 5s;"></i>

      <i v-for="(fi, idx) in floatingIcons" :key="idx"
        :class="['fas', fi.icon, 'absolute', fi.class]"
        :style="fi.style"></i>

      <!-- Floating Color Orbs -->
      <div class="absolute top-[-10%] left-[-10%] w-[50vw] h-[50vw] rounded-full bg-green-500/20 blur-[120px] animate-float-slow"></div>
      <div class="absolute bottom-[-10%] right-[-10%] w-[60vw] h-[60vw] rounded-full bg-emerald-600/20 blur-[150px] animate-float-medium"></div>
    </div>

    <!-- Hero Section -->
    <div class="relative min-h-[90vh] flex items-center pt-20 pb-20 z-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 w-full animate-levitate -mt-12" style="animation-delay: 0.5s;">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <!-- Text Content -->
          <div class="text-center lg:text-left perspective-1000">
            <div class="inline-flex items-center px-5 py-2.5 rounded-full bg-slate-800/50 backdrop-blur-md text-green-400 font-semibold text-sm mb-6 border border-green-500/30 shadow-lg animate-fade-in-up">
              <span class="flex h-2.5 w-2.5 rounded-full bg-green-500 mr-3 animate-pulse shadow-[0_0_10px_rgba(34,197,94,0.8)]"></span>
              {{ badge }}
            </div>

            <h1 class="text-5xl md:text-6xl font-extrabold text-white tracking-tight leading-[1.1] mb-6 drop-shadow-2xl animate-fade-in-up" style="animation-delay: 0.1s;">
              {{ heroTitle.line1 }} <br class="hidden lg:block"/>
              <span class="text-transparent bg-clip-text bg-gradient-to-r from-green-400 to-emerald-400 drop-shadow-lg">{{ heroTitle.line2 }}</span>
            </h1>

            <p class="text-lg md:text-xl text-slate-300 mb-10 max-w-2xl mx-auto lg:mx-0 leading-relaxed font-light animate-fade-in-up" style="animation-delay: 0.2s;">
              {{ heroDescription }}
            </p>

            <div class="flex flex-col sm:flex-row gap-5 justify-center lg:justify-start animate-fade-in-up" style="animation-delay: 0.3s;">
              <a href="#" class="group/btn1 relative px-8 py-4 bg-transparent border-2 border-green-500 text-green-400 font-bold rounded-full shadow-[0_4px_15px_-3px_rgba(16,185,129,0.3)] hover:shadow-[0_8px_30px_-5px_rgba(16,185,129,0.5)] hover:border-green-400 transition-all duration-300 overflow-hidden">
                <div class="absolute inset-0 bg-green-500/20 translate-y-full group-hover/btn1:translate-y-0 transition-transform duration-300 ease-in-out"></div>
                <span class="relative flex items-center justify-center gap-3">
                  Antrean Online
                  <i class="fas fa-arrow-right text-sm group-hover/btn1:translate-x-1 transition-transform duration-300"></i>
                </span>
              </a>
            </div>

            <!-- Quick Stats -->
            <div class="mt-12 grid grid-cols-2 gap-3 md:gap-6 pt-8 border-t border-white/10">
              <div v-for="stat in stats" :key="stat.label"
                class="p-3 md:p-4 rounded-2xl bg-white/5 backdrop-blur-sm border border-white/5 hover:bg-white/10 transition-colors cursor-default">
                <div class="text-xl sm:text-2xl md:text-3xl font-extrabold text-white">
                  {{ stat.value }}<span class="text-green-400">{{ stat.suffix }}</span>
                </div>
                <div class="text-xs sm:text-sm font-medium text-emerald-200/70 mt-1">{{ stat.label }}</div>
              </div>
            </div>
          </div>

          <!-- Hero Image -->
          <div class="relative lg:-mr-8 mt-12 lg:mt-0">
            <!-- Rotating Rings -->
            <div class="absolute inset-0 rounded-[3rem] border border-green-500/30 pointer-events-none -z-10" style="animation: spin-slow 15s linear infinite; transform: scale(1.05);"></div>
            <div class="absolute inset-0 rounded-[3rem] border border-dashed border-emerald-400/40 pointer-events-none -z-10" style="animation: spin-slow-reverse 20s linear infinite; transform: scale(1.1);"></div>

            <!-- Decorative Glow -->
            <div class="absolute -inset-4 bg-gradient-to-tr from-green-500 to-emerald-400 rounded-[3rem] blur-2xl opacity-40 -z-10"></div>

            <div class="relative rounded-[3rem] overflow-hidden shadow-2xl border border-white/30 bg-slate-800/40 backdrop-blur-md p-6 flex items-center justify-center min-h-[400px]">
              <img :src="heroImage" alt="Tenaga Medis Puskesmas" class="w-full h-full max-h-[500px] rounded-[2rem] shadow-inner object-contain opacity-95 transition-all duration-700 hover:opacity-100 hover:scale-105">

              <!-- Sweep Overlay -->
              <div class="absolute inset-0 bg-gradient-to-b from-transparent via-white/10 to-transparent pointer-events-none" style="animation: sweep 4s ease-in-out infinite;"></div>

              <!-- Floating Badge -->
              <div class="absolute -bottom-4 -left-4 bg-slate-800/80 backdrop-blur-xl p-3 sm:p-4 rounded-3xl shadow-[0_10px_40px_-10px_rgba(16,185,129,0.5)] border border-green-400/30 flex items-center gap-3 animate-levitate" style="animation-duration: 4s; max-width: 80%;">
                <div class="w-10 h-10 sm:w-12 sm:h-12 flex-shrink-0 rounded-full bg-gradient-to-br from-green-400/20 to-emerald-500/20 flex items-center justify-center text-green-400 text-xl sm:text-2xl shadow-inner border border-green-500/50">
                  <i class="fas fa-shield-alt animate-pulse"></i>
                </div>
                <div class="min-w-0">
                  <div class="text-xs sm:text-sm text-green-200/80 font-medium tracking-wide leading-tight truncate">{{ accreditationBadge.label }}</div>
                  <div class="text-sm sm:text-lg font-extrabold text-white drop-shadow-md truncate">{{ accreditationBadge.value }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Slot for other sections below hero -->
    <slot></slot>
  </div>
</template>
