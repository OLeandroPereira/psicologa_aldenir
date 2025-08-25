<template>
  <section id="sobre" class="about">
    <div class="container">
      <h2>Sobre Mim</h2>
      <p>
        Sou psicóloga clínica formada, com experiência em terapias individuais e orientação
        emocional.
      </p>
      <img src="@/assets/about-photo.jpg" alt="Psicóloga Beatriz Neves" />
    </div>
  </section>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({})
</script>

<style scoped lang="scss">
.about {
  padding: 6rem 0;
  background: #f3f4f6;
  text-align: center;

  h2 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
  }

  p {
    font-size: 1.2rem;
    margin-bottom: 2rem;
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
  }

  img {
    max-width: 300px;
    border-radius: 50%;
    margin-top: 1rem;
  }
}
</style>
