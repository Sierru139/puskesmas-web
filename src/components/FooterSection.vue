<script setup>
import { ref } from 'vue'

const contactInfo = ref({
  address: 'Jl. Poros Borong Rappoa, Kab. Bulukumba, Sulawesi Selatan',
  phone: '+6285399141776',
  email: 'pkmborongrappoa@gmail.com',
})

const socialLinks = ref([
  { icon: 'fab fa-facebook-f', href: 'https://web.facebook.com/PkmBorongRappoa/', label: 'Facebook' },
  { icon: 'fab fa-instagram', href: 'https://www.instagram.com/bluduptpuskesmasborongrappoa/', label: 'Instagram' },
  { icon: 'fab fa-twitter', href: '#', label: 'Twitter' },
])

const operatingHours = ref([
  { day: 'Senin - Kamis', time: '08:00 - 12:00' },
  { day: 'Jumat', time: '08:00 - 11:00' },
  { day: 'Sabtu', time: '08:00 - 12:00' },
])
</script>

<template>
  <footer class="bg-slate-900 text-white mt-auto relative overflow-hidden">
    <!-- Abstract Footer Shapes -->
    <div class="absolute top-0 right-0 -mr-20 -mt-20 w-64 h-64 rounded-full bg-green-500/10 blur-3xl"></div>
    <div class="absolute bottom-0 left-0 -ml-20 -mb-20 w-80 h-80 rounded-full bg-emerald-500/10 blur-3xl"></div>

    <div class="max-w-7xl mx-auto py-16 px-4 sm:px-6 lg:px-8 relative z-10">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-12">
        <!-- Column 1-2: Logo & Description -->
        <div class="md:col-span-2">
          <a href="#" class="font-extrabold text-2xl flex items-center gap-3 mb-6">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-green-400 to-emerald-600 flex items-center justify-center text-white shadow-lg">
              <i class="fas fa-hospital-user text-xl"></i>
            </div>
            <span class="text-white">Puskesmas Borong Rappoa</span>
          </a>
          <p class="text-slate-400 text-sm leading-relaxed max-w-sm">
            Kami berkomitmen penuh memberikan pelayanan kesehatan primer terbaik, modern, dan terpercaya untuk kesejahteraan masyarakat Borong Rappoa dan wilayah sekitarnya.
          </p>
          <div class="mt-6 flex space-x-4">
            <a v-for="link in socialLinks" :key="link.label"
              :href="link.href" target="_blank" rel="noopener noreferrer"
              class="w-10 h-10 rounded-full bg-white/5 flex items-center justify-center text-slate-300 hover:bg-green-500 hover:text-white transition-all duration-300"
              :title="link.label">
              <i :class="link.icon"></i>
            </a>
          </div>
        </div>

        <!-- Column 3: Contact Info -->
        <div>
          <h3 class="text-lg font-bold mb-6 text-white border-b border-white/10 pb-2 inline-block">Hubungi Kami</h3>
          <ul class="text-slate-400 text-sm space-y-4">
            <li class="flex items-start">
              <i class="fas fa-map-marker-alt mt-1.5 mr-3 text-green-400"></i>
              <span>{{ contactInfo.address }}</span>
            </li>
            <li class="flex items-center">
              <i class="fas fa-phone mr-3 text-green-400"></i>
              <span>{{ contactInfo.phone }}</span>
            </li>
            <li class="flex items-center">
              <i class="fas fa-envelope mr-3 text-green-400"></i>
              <span>{{ contactInfo.email }}</span>
            </li>
          </ul>
        </div>

        <!-- Column 4: Operating Hours -->
        <div>
          <h3 class="text-lg font-bold mb-6 text-white border-b border-white/10 pb-2 inline-block">Jam Operasional</h3>
          <ul class="text-slate-400 text-sm space-y-3">
            <li v-for="hour in operatingHours" :key="hour.day"
              class="flex justify-between items-center border-b border-white/5 pb-2">
              <span>{{ hour.day }}</span>
              <span class="text-green-400 font-medium">{{ hour.time }}</span>
            </li>
            <li class="flex justify-between items-center pt-1">
              <span class="text-rose-400 font-bold">UGD & Inap</span>
              <span class="bg-rose-500/20 text-rose-400 px-2 py-1 rounded text-xs font-bold">24 Jam</span>
            </li>
          </ul>
        </div>
      </div>

      <!-- Bottom Bar -->
      <div class="mt-16 border-t border-white/10 pt-8 flex flex-col md:flex-row justify-between items-center text-sm text-slate-500">
        <p>&copy; 2026 <strong class="text-slate-300">Puskesmas Borong Rappoa</strong>. Hak Cipta Dilindungi.</p>
        <p class="mt-2 md:mt-0">Ditenagai oleh Tim IT Pkm Borong Rappoa</p>
      </div>
    </div>
  </footer>
</template>
