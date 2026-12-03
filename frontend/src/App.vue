<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header class="topbar">
    <div class="shell topbar__inner">
      <RouterLink class="brand" to="/" aria-label="Raizê, página inicial">
        <span class="brand__mark" aria-hidden="true">R</span>
        <span>raizê<span class="brand__accent">.</span></span>
      </RouterLink>

      <nav class="nav-links" aria-label="Navegação principal">
        <RouterLink to="/">Cardápio</RouterLink>
        <a href="#sobre">Nossa cozinha</a>
      </nav>

      <div class="nav-actions">
        <div class="location-chip" aria-label="Local de entrega">
          <span aria-hidden="true">⌖</span>
          <span>Entregando em <strong>São Paulo</strong></span>
        </div>
        <button class="icon-button" type="button" aria-label="Ver carrinho">
          <span aria-hidden="true">♧</span>
          <span class="icon-button__badge">0</span>
        </button>
      </div>
    </div>
  </header>

  <main>
    <RouterView />
  </main>

  <footer id="sobre" class="site-footer">
    <div class="shell site-footer__inner">
      <span>Comida de verdade, feita com carinho. 🌱</span>
      <span>© 2026 Raizê Cozinha</span>
    </div>
  </footer>
</template>
