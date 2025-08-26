<template>
  <section id="home" class="hero">
    <div class="container">
      <h1>Psicóloga Aldenir Reis</h1>
      <p>Transformando vidas através da psicologia.</p>
      <a href="#contato" class="btn">Agendar sua sessão</a>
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
  align-items: right;
  justify-content: center;
  background-image: url('@/assets/bg1-1.jpg');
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
      font-family: Arial, Helvetica, sans-serif;
      background: #612626;
      color: #ffffff;
      padding: 1rem 2rem;
      border-radius: 20px;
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
