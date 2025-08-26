<template>
  <header class="the-header">
    <div class="logo">
      <img src="@/assets/logo.jpg" alt="Logo" />
      <span class="title">Psicóloga Aldenir</span>
    </div>
    <nav class="nav">
      <ul>
        <li><a href="#inicio">Início</a></li>
        <li><a href="#atuacao">Atuação</a></li>
        <li><a href="#sobre">Sobre mim</a></li>
      </ul>
    </nav>
    <div class="header-actions">
      <a href="https://instagram.com" target="_blank" class="icon-link" aria-label="Instagram">
        <img src="@/assets/instagram.png" alt="Instagram" width="40" height="40" />
      </a>
      <a href="https://wa.me/" target="_blank" class="icon-link" aria-label="WhatsApp">
        <img src="@/assets/whatsapp.png" alt="WhatsApp" width="40" height="40" />
      </a>
      <a href="#contato" class="btn">Agendar sua Sessão</a>
    </div>
  </header>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'TheHeader',
})
</script>

<style scoped>
.the-header {
  transition: box-shadow 0.2s;
  display: flex;
  justify-content: space-evenly;
  align-items: center;
  padding: 1.2rem 2.5rem;
  background: #f8f8f8;
  box-shadow: 0 4px 16px -2px rgba(0, 0, 0, 0.18);
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}
.the-header.active-bottom {
  box-shadow: 0 8px 0 -4px #612626;
}
.logo {
  display: flex;
  align-items: center;
}
.logo img {
  height: 44px;
  margin-right: 1.2rem;
}
.title {
  font-family: Georgia, 'Times New Roman', Times, serif;
  font-size: 1.7rem;
  font-weight: bold;
  color: #333;
}
.nav ul {
  font-family: Arial, Helvetica, sans-serif;
  display: flex;
  gap: 2.2rem;
  list-style: none;
  margin: 0;
  padding: 0;
}
.nav a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
  font-size: 1.1rem;
  transition: color 0.2s;
  position: relative;
}

.nav a::after {
  content: '';
  display: block;
  position: absolute;
  left: 0;
  bottom: -32px;
  width: 100%;
  height: 4px;
  background: #612626;
  opacity: 0;
  transition: opacity 0.5s;
}

.nav a:hover::after,
.nav a:focus::after {
  opacity: 1;
}
.nav a:hover {
  color: #0077b6;
}

.nav a:hover ~ .the-header,
.nav a:focus ~ .the-header {
  box-shadow: 0 8px 0 -4px #612626;
}
.header-actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-left: 2.5rem;
}
.header-actions .btn {
  margin-left: 5rem;
}
.icon-link {
  display: flex;
  align-items: center;
  color: #333;
  transition: color 0.2s;
}
.icon-link:hover {
  color: #0077b6;
}
.schedule-btn {
  background: #0077b6;
  color: #fff;
  border: none;
  border-radius: 24px;
  padding: 0.6rem 1.6rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}
.btn {
  font-family: Arial, Helvetica, sans-serif;
  background: #612626;
  color: #ffffff;
  padding: 0.7rem 2rem;
  border-radius: 30px;
  font-weight: bold;
  text-decoration: none;
  transition: 0.3s;

  &:hover {
    background: #643e3e;
  }
}
</style>
