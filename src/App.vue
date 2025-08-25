<template>
  <div id="app">
    <HeroSection />
    <AboutSection />
    <ServicesSection />
    <Testimonial />
    <ContactSection />
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import Testimonial from './components/Testimonial.vue'
import ContactSection from './components/ContactSection.vue'

export default defineComponent({
  components: {
    HeroSection,
    AboutSection,
    ServicesSection,
    Testimonial,
    ContactSection,
  },
})
</script>
