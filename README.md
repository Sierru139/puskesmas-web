# Puskesmas Borong Rappoa - Vue 3 + Tailwind CSS v4

Proyek ini adalah replikasi dari website resmi **Puskesmas Borong Rappoa** yang dikembangkan menggunakan **Vue 3 (Composition API / `<script setup>`)** dan **Tailwind CSS v4 (dengan Vite Plugin)**. Tampilan modern, responsif, modular, dan bersih.

## Fitur Utama
1. **Navbar Glassmorphism & Dropdown**: Menu navigasi yang responsif, adaptif (mobile-first), dan memiliki transisi mulus.
2. **Hero Section dengan Animasi Partikel & Glowing Orbs**: Latar belakang dark-theme modern dengan icon kesehatan melayang (healthcare particles) dan 3D-effect borders.
3. **Featured Services (Layanan Unggulan)**: 4 kartu layanan interaktif (Klaster 3, Poli Gigi, Klaster 2, UGD 24 Jam) dengan hover effect warna-warni yang elegan.
4. **Prestasi & Penghargaan**: Grid kartu penghargaan BPJS Kesehatan, Akreditasi Paripurna (Bintang 5), dan Indeks Kepuasan Masyarakat (IKM).
5. **WhatsApp Float (FAB) & Kontak Modal**: Pilihan WhatsApp instan ke UGD, Pengaduan, Admin, dan Layanan Pandawa dengan input form interaktif (teleport modal).
6. **Desain Responsif**: Kompatibel dari perangkat handphone layar kecil hingga monitor desktop resolusi tinggi.

## Struktur Komponen
Proyek dipecah menjadi komponen modular di `src/components/`:
* `Navbar.vue` — Menu navigasi utama (sticky glassmorphism & mobile drawer)
* `HeroSection.vue` — Hero banner & background orbs/particles
* `FeaturesSection.vue` — Grid layanan unggulan dengan accent warna-warni
* `AwardsSection.vue` — Grid prestasi dan akreditasi
* `FooterSection.vue` — Informasi hubungi kami, alamat, sosmed, jam operasional
* `WhatsAppFloat.vue` — Floating Action Button & popup form WhatsApp

## Prasyarat
Pastikan Anda memiliki [Node.js](https://nodejs.org/) versi terbaru (direkomendasikan v18+).

## Cara Menjalankan Proyek

1. **Masuk ke folder proyek**:
   ```bash
   cd puskesmas-vue
   ```

2. **Install dependensi**:
   ```bash
   npm install
   ```

3. **Jalankan server development**:
   ```bash
   npm run dev
   ```
   Aplikasi akan berjalan di `http://localhost:5173/`.

4. **Build untuk produksi**:
   ```bash
   npm run build
   ```
   Hasil build akan disimpan di folder `dist/` yang siap dideploy.
