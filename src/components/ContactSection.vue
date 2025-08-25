<template>
  <section id="contato" class="contact">
    <div class="container">
      <h2>Contato</h2>
      <form @submit.prevent="submitForm">
        <input v-model="name" type="text" placeholder="Seu nome" required />
        <input v-model="email" type="email" placeholder="Seu email" required />
        <textarea v-model="message" placeholder="Mensagem" required></textarea>
        <button type="submit">Enviar</button>
      </form>
    </div>
  </section>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue'

export default defineComponent({
  setup() {
    const name = ref('')
    const email = ref('')
    const message = ref('')

    const submitForm = () => {
      console.log({ name: name.value, email: email.value, message: message.value })
      alert('Mensagem enviada! (simulação)')
      name.value = ''
      email.value = ''
      message.value = ''
    }

    return { name, email, message, submitForm }
  },
})
</script>

<style scoped lang="scss">
.contact {
  padding: 6rem 0;
  text-align: center;

  h2 {
    font-size: 2.5rem;
    margin-bottom: 3rem;
  }

  form {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    max-width: 500px;
    margin: 0 auto;

    input,
    textarea {
      width: 100%;
      padding: 1rem;
      border-radius: 8px;
      border: 1px solid #ccc;
    }

    button {
      padding: 1rem 2rem;
      border: none;
      background: #6b5b95;
      color: #fff;
      border-radius: 8px;
      font-weight: bold;
      cursor: pointer;

      &:hover {
        background: #5a4a85;
      }
    }
  }
}
</style>
