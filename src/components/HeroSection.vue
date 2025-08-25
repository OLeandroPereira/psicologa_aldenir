<template>
  <section id="home" class="hero">
    <div class="container">
      <h1>Psicóloga Beatriz Neves</h1>
      <p>Transformando vidas através da psicologia.</p>
      <a href="#contato" class="btn">Agende uma sessão</a>
    </div>
  </section>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'HeroSection',
})
</script>

<style scoped lang="scss">
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(to right, #6b5b95, #8d6ba0);
  color: #fff;

  .container {
    text-align: center;

    h1 {
      font-size: 3rem;
      margin-bottom: 1rem;
    }

    p {
      font-size: 1.2rem;
      margin-bottom: 2rem;
    }

    .btn {
      background: #fff;
      color: #6b5b95;
      padding: 1rem 2rem;
      border-radius: 8px;
      font-weight: bold;
      text-decoration: none;
      transition: 0.3s;

      &:hover {
        background: #f3f4f6;
      }
    }
  }
}
</style>
