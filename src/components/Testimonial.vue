<template>
  <section id="depoimentos" class="testimonial">
    <div class="container">
      <h2>Depoimentos</h2>
      <div class="cards">
        <div class="card" v-for="t in testimonials" :key="t.name">
          <p>"{{ t.message }}"</p>
          <strong>{{ t.name }}</strong>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue'

interface Testimonial {
  name: string
  message: string
}

export default defineComponent({
  setup() {
    const testimonials = ref<Testimonial[]>([
      { name: 'Cliente 1', message: 'Ótima profissional, me ajudou muito!' },
      { name: 'Cliente 2', message: 'Atendimento humanizado e empático.' },
    ])

    return { testimonials }
  },
})
</script>

<style scoped lang="scss">
.testimonial {
  padding: 6rem 0;
  background: #f3f4f6;
  text-align: center;

  h2 {
    font-size: 2.5rem;
    margin-bottom: 3rem;
  }

  .cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 2rem;

    .card {
      background: #fff;
      padding: 2rem;
      border-radius: 12px;
      max-width: 300px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);

      p {
        font-style: italic;
        margin-bottom: 1rem;
      }

      strong {
        font-weight: bold;
      }
    }
  }
}
</style>
