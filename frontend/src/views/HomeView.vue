<script setup>
import { computed, onMounted, ref } from 'vue'
import api from '../services/http'

const props = defineProps({
  searchTerm: { type: String, default: '' },
  onAddToCart: { type: Function, default: () => {} },
})

function localDateValue() {
  const now = new Date()
  return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`
}

const menus = ref([])
const selectedCategory = ref('Todas')
const loading = ref(true)
const errorMessage = ref('')
const submittingReservation = ref(false)
const reservationMessage = ref('')
const reservationError = ref('')
const reservation = ref({ name: '', phone: '', date: localDateValue(), time: '', quantity: 2 })
const backendUrl = (import.meta.env.VITE_BACKEND_URL || 'http://localhost:8000').replace(/\/$/, '')

const categories = computed(() => ['Todas', ...new Set(menus.value.map((menu) => menu.category).filter(Boolean))])
const filteredMenus = computed(() => menus.value.filter((menu) => {
  const matchesCategory = selectedCategory.value === 'Todas' || menu.category === selectedCategory.value
  const query = props.searchTerm.trim().toLocaleLowerCase('pt-BR')
  const matchesSearch = !query || `${menu.title} ${menu.description || ''} ${menu.category || ''}`.toLocaleLowerCase('pt-BR').includes(query)
  return matchesCategory && matchesSearch
}))
const menuCountLabel = computed(() => {
  if (menus.value.length === 0) return 'Novidades fresquinhas chegando por aqui'
  return `${filteredMenus.value.length} ${filteredMenus.value.length === 1 ? 'opção deliciosa' : 'opções deliciosas'} para você`
})

function imageUrl(path) {
  if (!path) return ''
  if (/^https?:\/\//i.test(path)) return path
  return `${backendUrl}${path.startsWith('/') ? '' : '/'}${path}`
}

async function loadMenus() {
  loading.value = true
  errorMessage.value = ''

  try {
    const { data } = await api.get('/menus')
    menus.value = Array.isArray(data) ? data : []
  } catch {
    errorMessage.value = 'Não foi possível carregar o cardápio agora. Confira sua conexão com a cozinha e tente novamente.'
  } finally {
    loading.value = false
  }
}

async function submitReservation() {
  submittingReservation.value = true
  reservationMessage.value = ''
  reservationError.value = ''

  try {
    await api.post('/reservations', {
      name: reservation.value.name.trim(),
      phone: reservation.value.phone.trim(),
      dta_reservation: reservation.value.date,
      hr_reservation: reservation.value.time,
      qtd: String(reservation.value.quantity),
    })
    reservationMessage.value = 'Solicitação enviada! A equipe da cozinha recebeu seus dados de reserva.'
    reservation.value = { name: '', phone: '', date: localDateValue(), time: '', quantity: 2 }
  } catch {
    reservationError.value = 'Não foi possível enviar sua solicitação agora. Confira sua conexão e tente novamente.'
  } finally {
    submittingReservation.value = false
  }
}

onMounted(loadMenus)
</script>

<template>
  <div class="shell">
    <section class="hero" aria-labelledby="hero-title">
      <div class="hero__content">
        <p class="eyebrow">Da nossa cozinha para sua casa</p>
        <h1 id="hero-title">Sabor de casa, do jeitinho que você gosta.</h1>
        <p class="hero__description">Ingredientes frescos, receitas cheias de afeto e aquele tempero que transforma qualquer dia.</p>
        <a class="hero__button" href="#cardapio">Explorar o cardápio <span aria-hidden="true">→</span></a>
      </div>
      <div class="hero__art" aria-hidden="true">
        <span class="hero__sparkle hero__sparkle--one">✳</span>
        <span class="hero__plate">🥗</span>
        <span class="hero__sparkle hero__sparkle--two">✦</span>
      </div>
    </section>

    <section id="cardapio" class="catalog" aria-labelledby="catalog-title">
      <div class="section-heading">
        <div>
          <p class="eyebrow" style="color: var(--color-green); margin-bottom: 8px">Feito na hora, com carinho</p>
          <h2 id="catalog-title">Nosso cardápio</h2>
          <p>{{ menuCountLabel }}</p>
        </div>
        <span class="section-note">Ingredientes selecionados diariamente ✳</span>
      </div>

      <div v-if="!loading && !errorMessage && menus.length" class="category-list" aria-label="Filtrar por categoria">
        <button
          v-for="category in categories"
          :key="category"
          class="category-chip"
          :class="{ 'category-chip--active': selectedCategory === category }"
          type="button"
          :aria-pressed="selectedCategory === category"
          @click="selectedCategory = category"
        >{{ category }}</button>
      </div>

      <div v-if="loading" class="catalog-state" role="status" aria-live="polite">
        <div>
          <div class="catalog-state__icon" aria-hidden="true">🥬</div>
          <h3>Preparando nosso cardápio</h3>
          <p>Estamos buscando as opções fresquinhas de hoje.</p>
        </div>
      </div>

      <div v-else-if="errorMessage" class="catalog-state" role="alert">
        <div>
          <div class="catalog-state__icon" aria-hidden="true">🍲</div>
          <h3>A cozinha está fora do ar</h3>
          <p>{{ errorMessage }}</p>
          <button class="primary-button" style="margin-top: 18px" type="button" @click="loadMenus">Tentar novamente</button>
        </div>
      </div>

      <div v-else-if="menus.length === 0" class="catalog-state">
        <div>
          <div class="catalog-state__icon" aria-hidden="true">🧑‍🍳</div>
          <h3>Estamos preparando novidades</h3>
          <p>Nosso cardápio ainda está sendo montado. Volte em breve para descobrir os sabores da casa.</p>
        </div>
      </div>

      <div v-else-if="filteredMenus.length === 0" class="catalog-state">
        <div>
          <div class="catalog-state__icon" aria-hidden="true">🔎</div>
          <h3>Nenhum prato encontrado</h3>
          <p>Tente outro termo ou escolha uma categoria diferente.</p>
        </div>
      </div>

      <div v-else class="menu-grid">
        <article v-for="menu in filteredMenus" :key="menu.id" class="menu-card">
          <div class="menu-card__image">
            <img v-if="menu.image" :src="imageUrl(menu.image)" :alt="menu.title" loading="lazy">
            <span v-else class="menu-card__placeholder" aria-hidden="true">🍽️</span>
            <span v-if="menu.category" class="menu-card__category">{{ menu.category }}</span>
          </div>
          <div class="menu-card__body">
            <h3>{{ menu.title }}</h3>
            <p class="menu-card__description">{{ menu.description || 'Preparado com ingredientes frescos e muito carinho.' }}</p>
            <div class="menu-card__footer">
              <span class="menu-card__price">{{ Number(menu.price || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' }) }}</span>
              <button class="menu-card__add" type="button" :aria-label="`Adicionar ${menu.title} ao pedido`" @click="props.onAddToCart(menu)">+</button>
            </div>
          </div>
        </article>
      </div>
    </section>

    <section id="reservar" class="reservation-section" aria-labelledby="reservation-title">
      <div class="reservation-section__intro">
        <p class="eyebrow" style="color: var(--color-green)">Um lugar à mesa</p>
        <h2 id="reservation-title">Reserve seu momento com a gente.</h2>
        <p>Informe seus dados e o horário que prefere. Nossa equipe recebe sua solicitação de reserva.</p>
        <p class="reservation-section__notice"><strong>Sobre sua sacola:</strong> esta versão registra reservas de atendimento. Os pratos e valores escolhidos no carrinho ainda não são enviados nem salvos pelo sistema.</p>
      </div>
      <form class="reservation-form" @submit.prevent="submitReservation">
        <label class="form-field form-field--wide">
          <span>Seu nome</span>
          <input v-model="reservation.name" autocomplete="name" maxlength="255" required placeholder="Como podemos chamar você?">
        </label>
        <label class="form-field">
          <span>Telefone</span>
          <input v-model="reservation.phone" type="tel" autocomplete="tel" maxlength="20" pattern="[0-9+() .-]{8,20}" required placeholder="(11) 99999-9999">
        </label>
        <label class="form-field">
          <span>Número de pessoas</span>
          <input v-model.number="reservation.quantity" type="number" min="1" max="30" required>
        </label>
        <label class="form-field">
          <span>Data</span>
          <input v-model="reservation.date" type="date" :min="localDateValue()" required>
        </label>
        <label class="form-field">
          <span>Horário</span>
          <input v-model="reservation.time" type="time" required>
        </label>
        <button class="primary-button reservation-form__submit" type="submit" :disabled="submittingReservation">
          {{ submittingReservation ? 'Enviando solicitação…' : 'Solicitar reserva' }}
          <span v-if="!submittingReservation" aria-hidden="true">→</span>
        </button>
        <p v-if="reservationMessage" class="form-feedback form-feedback--success" role="status">{{ reservationMessage }}</p>
        <p v-if="reservationError" class="form-feedback form-feedback--error" role="alert">{{ reservationError }}</p>
      </form>
    </section>
  </div>
</template>
