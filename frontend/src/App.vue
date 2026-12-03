<script setup>
import { computed, ref, watch } from 'vue'
import { RouterLink, RouterView } from 'vue-router'

const searchTerm = ref('')
function readCart() {
  try {
    const savedCart = JSON.parse(localStorage.getItem('delivery-cart') || '[]')
    return Array.isArray(savedCart) ? savedCart : []
  } catch {
    return []
  }
}

const cartItems = ref(readCart())
const cartOpen = ref(false)
const cartCount = computed(() => cartItems.value.reduce((total, item) => total + item.quantity, 0))
const cartTotal = computed(() => cartItems.value.reduce((total, item) => total + item.price * item.quantity, 0))

function addToCart(menu) {
  const existingItem = cartItems.value.find((item) => item.id === menu.id)
  if (existingItem) existingItem.quantity += 1
  else cartItems.value.push({ id: menu.id, title: menu.title, price: Number(menu.price || 0), quantity: 1 })
}

function updateQuantity(itemId, change) {
  const item = cartItems.value.find((cartItem) => cartItem.id === itemId)
  if (!item) return
  item.quantity += change
  if (item.quantity <= 0) cartItems.value = cartItems.value.filter((cartItem) => cartItem.id !== itemId)
}

function formatPrice(value) {
  return Number(value || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
}

watch(cartItems, (items) => localStorage.setItem('delivery-cart', JSON.stringify(items)), { deep: true })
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
        <RouterLink to="/sobre">Nossa cozinha</RouterLink>
      </nav>

      <div class="nav-actions">
        <div class="location-chip" aria-label="Local de entrega">
          <span aria-hidden="true">⌖</span>
          <span>Entregando em <strong>São Paulo</strong></span>
        </div>
        <label class="search-box">
          <span aria-hidden="true">⌕</span>
          <input v-model="searchTerm" type="search" placeholder="Buscar no cardápio" aria-label="Buscar no cardápio">
        </label>
        <button class="icon-button" type="button" aria-label="Abrir carrinho" :aria-expanded="cartOpen" @click="cartOpen = !cartOpen">
          <span aria-hidden="true">🛍</span>
          <span class="icon-button__badge" aria-live="polite">{{ cartCount }}</span>
        </button>
      </div>
    </div>
  </header>

  <aside v-if="cartOpen" class="cart-panel" aria-label="Seu pedido">
    <div class="cart-panel__heading">
      <div><p class="eyebrow" style="color: var(--color-green); margin-bottom: 4px">Sua sacola</p><h2>Itens escolhidos</h2></div>
      <button class="cart-panel__close" type="button" aria-label="Fechar carrinho" @click="cartOpen = false">×</button>
    </div>
    <p v-if="cartItems.length === 0" class="cart-panel__empty">Sua sacola está vazia. Escolha algo gostoso no cardápio.</p>
    <div v-for="item in cartItems" :key="item.id" class="cart-item">
      <div class="cart-item__details"><strong>{{ item.title }}</strong><span>{{ formatPrice(item.price * item.quantity) }}</span></div>
      <div class="quantity-control">
        <button type="button" :aria-label="`Remover uma unidade de ${item.title}`" @click="updateQuantity(item.id, -1)">−</button>
        <span>{{ item.quantity }}</span>
        <button type="button" :aria-label="`Adicionar uma unidade de ${item.title}`" @click="updateQuantity(item.id, 1)">+</button>
      </div>
    </div>
    <div v-if="cartItems.length" class="cart-panel__total"><span>Subtotal</span><strong>{{ formatPrice(cartTotal) }}</strong></div>
    <a v-if="cartItems.length" class="primary-button cart-panel__checkout" href="#reservar" @click="cartOpen = false">Solicitar reserva <span aria-hidden="true">→</span></a>
    <p v-if="cartItems.length" class="cart-panel__notice">A reserva não envia nem registra os itens da sacola.</p>
  </aside>

  <main>
    <RouterView :search-term="searchTerm" :on-add-to-cart="addToCart" />
  </main>

  <footer id="sobre" class="site-footer">
    <div class="shell site-footer__inner">
      <span>Comida de verdade, feita com carinho. 🌱</span>
      <span>© 2026 Raizê Cozinha</span>
    </div>
  </footer>
</template>
