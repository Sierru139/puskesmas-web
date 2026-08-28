<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)
const isModalOpen = ref(false)

const modalData = ref({
  title: '',
  phone: '',
  template: '',
})

const formData = ref({
  nama: '',
  pesan: '',
})

const menuItems = ref([
  {
    label: 'Layanan Pandawa',
    type: 'direct',
    href: 'https://wa.me/628118165165?text=P',
    icon: 'fab fa-whatsapp',
    bgColor: 'bg-[#25D366]',
    variant: 'default',
  },
  {
    label: 'Admin Puskesmas',
    type: 'modal',
    phone: '6285314716715',
    template: 'Halo Admin Puskesmas Borong Rappoa',
    icon: 'fab fa-whatsapp',
    bgColor: 'bg-[#25D366]',
    variant: 'default',
  },
  {
    label: 'Kontak Pengaduan',
    type: 'modal',
    phone: '6285342116132',
    template: 'Halo, saya ingin menyampaikan pengaduan ke Puskesmas Borong Rappoa',
    icon: 'fas fa-headset',
    bgColor: 'bg-[#25D366]',
    variant: 'default',
  },
  {
    label: 'Kontak Darurat (UGD)',
    type: 'modal',
    phone: '6282311837259',
    template: 'Halo UGD Puskesmas Borong Rappoa, saya butuh penanganan darurat segera!',
    icon: 'fas fa-ambulance',
    bgColor: 'bg-rose-600',
    variant: 'emergency',
  },
])

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}

function openModal(item) {
  modalData.value = {
    title: item.label,
    phone: item.phone,
    template: item.template,
  }
  formData.value = { nama: '', pesan: '' }
  isModalOpen.value = true
}

function closeModal() {
  isModalOpen.value = false
}

function handleSubmit() {
  const { nama, pesan } = formData.value
  if (!nama || !pesan) return

  const message = `*${modalData.value.title}*\n\nNama: ${nama}\nPesan: ${pesan}`
  const waUrl = `https://wa.me/${modalData.value.phone}?text=${encodeURIComponent(message)}`
  window.open(waUrl, '_blank')

  closeModal()
}

function handleItemClick(item) {
  if (item.type === 'direct') {
    window.open(item.href, '_blank')
  } else {
    openModal(item)
  }
  isMenuOpen.value = false
}
</script>

<template>
  <div class="fixed bottom-[30px] right-[30px] z-[100] flex flex-col items-end">
    <!-- Menu Items -->
    <transition name="fade">
      <div v-if="isMenuOpen" class="flex flex-col gap-3 items-end mb-4">
        <template v-for="item in menuItems" :key="item.label">
          <!-- Direct WA Link -->
          <a v-if="item.type === 'direct'"
            :href="item.href" target="_blank" rel="noopener noreferrer"
            class="flex items-center gap-3 bg-white px-4 py-2 rounded-full shadow-lg border border-slate-100 hover:bg-slate-50 transition-colors group">
            <span class="text-sm font-semibold text-slate-700">{{ item.label }}</span>
            <div :class="[item.bgColor, 'w-10 h-10 text-white rounded-full flex items-center justify-center text-xl shadow-md group-hover:scale-110 transition-transform']">
              <i :class="item.icon"></i>
            </div>
          </a>

          <!-- Modal Trigger (default) -->
          <button v-else-if="item.variant === 'default'"
            @click="handleItemClick(item)"
            :class="['flex items-center gap-3 bg-white px-4 py-2 rounded-full shadow-lg border border-slate-100 hover:bg-slate-50 transition-colors group cursor-pointer']">
            <span class="text-sm font-semibold text-slate-700">{{ item.label }}</span>
            <div :class="[item.bgColor, 'w-10 h-10 text-white rounded-full flex items-center justify-center text-xl shadow-md group-hover:scale-110 transition-transform']">
              <i :class="item.icon"></i>
            </div>
          </button>

          <!-- Emergency Variant -->
          <button v-else
            @click="handleItemClick(item)"
            class="flex items-center gap-3 bg-rose-50 px-4 py-2 rounded-full shadow-[0_0_15px_rgba(225,29,72,0.3)] border border-rose-200 hover:bg-rose-100 transition-colors group relative overflow-hidden cursor-pointer">
            <div class="absolute inset-0 bg-rose-500/10 animate-pulse pointer-events-none"></div>
            <span class="text-sm font-bold text-rose-700 relative z-10">{{ item.label }}</span>
            <div class="w-10 h-10 bg-rose-600 text-white rounded-full flex items-center justify-center text-xl shadow-md group-hover:scale-110 transition-transform relative z-10">
              <i :class="item.icon"></i>
            </div>
          </button>
        </template>
      </div>
    </transition>

    <!-- Main Toggle Button -->
    <button @click="toggleMenu"
      :class="['w-14 h-14 bg-[#25D366] text-white rounded-full flex items-center justify-center text-3xl shadow-lg hover:bg-[#1ebe5d] transition-colors focus:outline-none', { 'wa-float-btn': !isMenuOpen }]"
      title="Hubungi Kami (WhatsApp)">
      <i :class="isMenuOpen ? 'fas fa-times rotate-90' : 'fab fa-whatsapp'" class="transition-transform duration-300"></i>
    </button>
  </div>

  <!-- WA Contact Modal -->
  <teleport to="body">
    <div v-if="isModalOpen" class="fixed inset-0 z-[200] flex items-center justify-center p-4">
      <div class="absolute inset-0 bg-black/60 backdrop-blur-sm" @click="closeModal"></div>
      <div class="relative bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 z-10">
        <!-- Header -->
        <div class="flex items-center gap-3 mb-5 pb-4 border-b border-gray-100">
          <div class="w-12 h-12 rounded-xl bg-[#25D366] flex items-center justify-center text-white text-2xl shadow-md">
            <i class="fab fa-whatsapp"></i>
          </div>
          <div>
            <h3 class="font-bold text-lg text-gray-800">{{ modalData.title }}</h3>
            <p class="text-sm text-gray-500">Pesan Anda akan tercatat & diteruskan via WhatsApp</p>
          </div>
          <button @click="closeModal" class="ml-auto text-gray-400 hover:text-gray-600 text-xl">
            <i class="fas fa-times"></i>
          </button>
        </div>

        <!-- Form -->
        <form @submit.prevent="handleSubmit">
          <div class="space-y-3">
            <div>
              <label class="block text-sm font-semibold text-gray-700 mb-1">
                Nama Anda <span class="text-rose-500">*</span>
              </label>
              <input v-model="formData.nama" type="text" required
                placeholder="Masukkan nama Anda"
                class="w-full px-3 py-2.5 rounded-xl border border-gray-200 focus:ring-2 focus:ring-green-400 focus:border-transparent text-sm outline-none transition-all">
            </div>
            <div>
              <label class="block text-sm font-semibold text-gray-700 mb-1">
                Pesan / Keperluan <span class="text-rose-500">*</span>
              </label>
              <textarea v-model="formData.pesan" rows="3" required
                placeholder="Tuliskan keperluan atau pertanyaan Anda..."
                class="w-full px-3 py-2.5 rounded-xl border border-gray-200 focus:ring-2 focus:ring-green-400 focus:border-transparent text-sm outline-none transition-all resize-none"></textarea>
            </div>
          </div>

          <div class="mt-5 flex gap-3">
            <button type="button" @click="closeModal"
              class="flex-1 py-2.5 rounded-xl border border-gray-200 text-gray-600 font-semibold text-sm hover:bg-gray-50 transition-colors">
              Batal
            </button>
            <button type="submit"
              class="flex-1 py-2.5 rounded-xl bg-[#25D366] text-white font-bold text-sm hover:bg-[#1ebe5d] transition-colors flex items-center justify-center gap-2 shadow-md">
              <i class="fab fa-whatsapp text-lg"></i> Kirim & Buka WA
            </button>
          </div>
          <p class="text-xs text-gray-400 text-center mt-3">Pesan Anda akan tersimpan di sistem admin Puskesmas</p>
        </form>
      </div>
    </div>
  </teleport>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
