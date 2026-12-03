<template>
  <section class="shell about-page" aria-labelledby="about-title">
    <p class="eyebrow" style="color: var(--color-green)">Nossa cozinha</p>
    <h1 id="about-title">Comida de verdade, feita com carinho.</h1>
    <p class="about-page__lead">A Raizê nasceu da vontade de levar para a mesa pratos simples, ingredientes frescos e o aconchego de uma refeição preparada com tempo e cuidado.</p>
    <div class="about-page__values">
      <article><span aria-hidden="true">🌱</span><h2>Ingredientes frescos</h2><p>Escolhemos ingredientes de qualidade para cada receita do nosso cardápio.</p></article>
      <article><span aria-hidden="true">🍲</span><h2>Feito na nossa cozinha</h2><p>Cada prato é preparado com atenção para chegar gostoso até você.</p></article>
      <article><span aria-hidden="true">💚</span><h2>Receitas com afeto</h2><p>Acreditamos que uma boa refeição deixa o dia mais leve e feliz.</p></article>
    </div>
    <RouterLink class="primary-button" to="/">Conhecer o cardápio <span aria-hidden="true">→</span></RouterLink>
  </section>
</template>

<style scoped>
.about-page {
  min-height: calc(100vh - 165px);
  padding-top: 86px;
  padding-bottom: 80px;
}

.about-page h1 {
  max-width: 700px;
  margin: 0;
  font-family: var(--font-display);
  font-size: clamp(38px, 6vw, 64px);
  font-weight: 800;
  letter-spacing: -3px;
  line-height: 1.08;
}

.about-page__lead {
  max-width: 640px;
  margin: 20px 0 40px;
  color: var(--color-muted);
  font-size: 16px;
  line-height: 1.8;
}

.about-page__values {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin-bottom: 34px;
}

.about-page__values article {
  padding: 23px;
  border: 1px solid var(--color-line);
  border-radius: 18px;
  background: #fff;
}

.about-page__values article > span {
  font-size: 30px;
}

.about-page__values h2 {
  margin: 14px 0 7px;
  font-family: var(--font-display);
  font-size: 16px;
  font-weight: 800;
}

.about-page__values p {
  margin: 0;
  color: var(--color-muted);
  font-size: 13px;
  line-height: 1.7;
}

@media (max-width: 700px) {
  .about-page {
    min-height: calc(100vh - 150px);
    padding-top: 52px;
  }

  .about-page h1 {
    letter-spacing: -2px;
  }

  .about-page__values {
    grid-template-columns: 1fr;
  }
}
</style>
