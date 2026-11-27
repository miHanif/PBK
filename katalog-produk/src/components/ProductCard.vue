<script setup>
defineProps({
  nama: {
    type: String,
    required: true,
  },
  harga: {
    type: [Number, String],
    required: true,
  },
  kategori: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <article class="product-card">
    <div class="product-card__header">
      <span class="product-card__category">{{ kategori }}</span>
    </div>
    <h2 class="product-card__name">{{ nama }}</h2>
    <p class="product-card__price">Rp {{ harga }}</p>
  </article>
</template>

<style scoped>
.product-card {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 280px;
  padding: 20px;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  background: #ffffff;
  box-shadow: 0 4px 14px rgb(15 23 42 / 8%);
  transition:
    transform 180ms ease,
    box-shadow 180ms ease;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 24px rgb(15 23 42 / 14%);
}

.product-card__header {
  display: flex;
  justify-content: flex-start;
}

.product-card__category {
  display: inline-block;
  padding: 6px 10px;
  border-radius: 999px;
  background: #eef2ff;
  color: #4338ca;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.product-card__name {
  margin: 0;
  color: #111827;
  font-size: 20px;
  line-height: 1.3;
}

.product-card__price {
  margin: 0;
  color: #16a34a;
  font-size: 18px;
  font-weight: 700;
}
</style>