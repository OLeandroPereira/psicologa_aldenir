<template>
  <section id="servicos" class="services">
    <div class="container">
      <h2>Serviços</h2>
      <div class="cards">
        <div class="card" v-for="service in services" :key="service.title">
          <h3>{{ service.title }}</h3>
          <p>{{ service.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue'

interface Service {
  title: string
  description: string
}

export default defineComponent({
  setup() {
    const services = ref<Service[]>([
      {
        title: 'Terapia Individual',
        description: 'Sessões focadas em crescimento pessoal e emocional.',
      },
      {
        title: 'Orientação Familiar',
        description: 'Apoio e mediação para relações familiares saudáveis.',
      },
      {
        title: 'Terapia de Casal',
        description: 'Resolução de conflitos e fortalecimento de relacionamentos.',
      },
    ])

    return { services }
  },
})
</script>

<style scoped lang="scss">
.services {
  padding: 6rem 0;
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

      h3 {
        margin-bottom: 1rem;
      }

      p {
        font-size: 1rem;
      }
    }
  }
}
</style>
