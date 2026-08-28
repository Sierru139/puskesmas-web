<script setup>
import { ref } from 'vue'

const isMobileMenuOpen = ref(false)
const openSubMenus = ref({})

const menuItems = ref([
  { label: 'Beranda', href: '#', type: 'link' },
  { label: 'Profil & Visi-Misi', href: '#visi-misi', type: 'link' },
  {
    label: 'Inovasi Kami', type: 'dropdown',
    children: [
      { label: 'Surat Keterangan Sehat', href: '#' },
      { label: 'Surat Keterangan Catin', href: '#' },
      { label: 'Pembuatan BPJS Mandiri', href: '#' },
      { label: 'Input CKG', href: '#' },
    ]
  },
  {
    label: 'Tentang', type: 'dropdown',
    children: [
      { label: 'BPJS Kesehatan', href: '#' },
      { label: 'Struktur Organisasi', href: '#' },
      { label: 'Maklumat Pelayanan', href: '#' },
      { label: 'Jam Pelayanan', href: '#' },
      { label: 'Alur Pelayanan', href: '#' },
      { label: 'Alur Rujukan', href: '#' },
      { label: 'Layanan', href: '#' },
      { label: 'Galeri', href: '#' },
      { label: 'Ruangan PKM', href: '#' },
      { label: 'Jadwal Dokter', href: '#' },
    ]
  },
  { label: 'Informasi', href: '#informasi', type: 'link' },
  {
    label: 'Puskesmas Pembantu', type: 'dropdown',
    children: [
      { label: "Pustu Na'na", href: '#' },
      { label: 'Pustu Kahaya', href: '#' },
      { label: 'Pustu Kindang', href: '#' },
      { label: 'Pustu Orogading', href: '#' },
      { label: 'Pustu Tamaona', href: '#' },
      { label: 'Pustu Garuntungan', href: '#' },
      { label: 'Poskesdes Garuntungan', href: '#' },
      { label: 'Poskesdes Tamaona', href: '#' },
    ]
  },
  {
    label: 'Kritik, Saran & Survei', type: 'dropdown',
    children: [
      { label: 'Kritik & Saran', href: '#' },
      { label: 'Survei Kepuasan (SKM)', href: '#' },
      { label: 'Kontak Pengaduan', href: '#' },
    ]
  },
])

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function toggleSubMenu(label) {
  openSubMenus.value[label] = !openSubMenus.value[label]
}
</script>

<template>
  <nav class="glass-nav text-slate-800 shadow-sm sticky top-0 z-50 transition-all duration-300">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        <!-- Logo -->
        <div class="flex-shrink-0 flex items-center">
          <a href="#" class="font-extrabold text-2xl flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-green-400 to-emerald-600 flex items-center justify-center text-white shadow-lg group-hover:scale-105 transition-transform duration-300">
              <i class="fas fa-hospital-user text-xl"></i>
            </div>
            <span class="bg-clip-text text-transparent bg-gradient-to-r from-green-700 to-emerald-600">PKM Borong Rappoa</span>
          </a>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden lg:flex items-center space-x-1 ml-10">
          <template v-for="item in menuItems" :key="item.label">
            <!-- Regular Link -->
            <a v-if="item.type === 'link'"
              :href="item.href"
              class="hover:text-green-600 px-3 py-2 rounded-md text-sm font-semibold transition duration-150">
              {{ item.label }}
            </a>

            <!-- Dropdown -->
            <div v-else class="relative group">
              <button class="flex items-center hover:text-green-600 px-3 py-2 rounded-md text-sm font-semibold transition duration-150 focus:outline-none">
                <span>{{ item.label }}</span>
                <i class="fas fa-chevron-down ml-1.5 text-[10px] opacity-70 group-hover:rotate-180 transition-transform duration-300"></i>
              </button>
              <div class="dropdown-menu absolute left-0 mt-4 w-60 bg-white rounded-xl shadow-[0_10px_40px_-10px_rgba(0,0,0,0.1)] opacity-0 invisible group-hover:opacity-100 group-hover:visible z-50 border border-slate-100 overflow-y-auto overflow-x-hidden max-h-[75vh] overscroll-contain before:absolute before:-top-3 before:left-0 before:w-full before:h-4 before:bg-transparent">
                <div class="py-2">
                  <a v-for="child in item.children" :key="child.label"
                    :href="child.href"
                    class="block px-5 py-2.5 text-sm text-slate-600 hover:bg-green-50 hover:text-green-700 hover:pl-6 transition-all duration-200">
                    {{ child.label }}
                  </a>
                </div>
              </div>
            </div>
          </template>
        </div>

        <!-- Mobile menu button -->
        <div class="-mr-2 flex lg:hidden">
          <button type="button" @click="toggleMobileMenu"
            class="bg-slate-100 inline-flex items-center justify-center p-2 rounded-lg text-slate-500 hover:text-green-600 hover:bg-slate-200 focus:outline-none transition-colors duration-200">
            <span class="sr-only">Open main menu</span>
            <i :class="isMobileMenuOpen ? 'fas fa-times' : 'fas fa-bars'" class="text-xl"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div v-show="isMobileMenuOpen"
      class="lg:hidden bg-white shadow-xl w-full border-t border-slate-100 absolute left-0 top-full max-h-[calc(100vh-5rem)] overflow-y-auto overscroll-contain">
      <div class="px-4 pt-4 pb-6 space-y-2">
        <template v-for="item in menuItems" :key="item.label">
          <!-- Regular Link -->
          <a v-if="item.type === 'link'"
            :href="item.href"
            @click="isMobileMenuOpen = false"
            class="block px-4 py-3 rounded-lg text-base font-semibold text-slate-700 hover:bg-green-50 hover:text-green-600 transition-colors">
            {{ item.label }}
          </a>

          <!-- Dropdown -->
          <div v-else>
            <button @click="toggleSubMenu(item.label)"
              class="w-full text-left flex justify-between items-center px-4 py-3 rounded-lg text-base font-semibold text-slate-700 hover:bg-green-50 hover:text-green-600 focus:outline-none transition-colors">
              <span>{{ item.label }}</span>
              <i :class="{ 'rotate-180': openSubMenus[item.label] }"
                class="fas fa-chevron-down text-xs transition-transform duration-300"></i>
            </button>
            <div v-show="openSubMenus[item.label]"
              class="px-2 pb-2 space-y-1 mt-1 border-l-2 border-green-100 ml-2">
              <a v-for="child in item.children" :key="child.label"
                :href="child.href"
                @click="isMobileMenuOpen = false"
                class="block px-4 py-2 rounded-md text-sm text-slate-500 hover:text-green-600">
                {{ child.label }}
              </a>
            </div>
          </div>
        </template>
      </div>
    </div>
  </nav>
</template>
