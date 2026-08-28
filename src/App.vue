<script setup>
import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import AwardsSection from './components/AwardsSection.vue'
import FooterSection from './components/FooterSection.vue'
import WhatsAppFloat from './components/WhatsAppFloat.vue'
</script>

<template>
  <div class="flex flex-col min-h-screen">
    <!-- Navbar -->
    <Navbar />

    <!-- Main Content -->
    <main class="flex-grow">
      <!-- Hero wraps the dark-themed content area -->
      <HeroSection>
        <!-- Features Section (inside dark area) -->
        <FeaturesSection />

        <!-- Awards Section (inside dark area) -->
        <AwardsSection />
      </HeroSection>
    </main>

    <!-- Footer -->
    <FooterSection />

    <!-- Floating WhatsApp Button -->
    <WhatsAppFloat />
  </div>
</template>
