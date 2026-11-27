<script setup>
import ProductCard from './components/ProductCard.vue'

const products = [
  {
    nama: 'Laptop',
    harga: 12000000,
    kategori: 'Elektronik',
  },
  {
    nama: 'Mouse Nirkabel',
    harga: '350.000',
    kategori: 'Aksesori',
  },
  {
    nama: 'Keyboard Mekanik',
    harga: 850000,
    kategori: 'Aksesori',
  },
]
</script>

<template>
  <main class="catalog">
    <h1 class="catalog__title">Katalog Produk</h1>
    <section class="catalog__grid" aria-label="Daftar produk">
      <ProductCard
        v-for="product in products"
        :key="product.nama"
        :nama="product.nama"
        :harga="product.harga"
        :kategori="product.kategori"
      />
    </section>
  </main>
</template>

<style scoped>
.catalog {
  min-height: 100vh;
  box-sizing: border-box;
  padding: 40px 24px;
  background: #f8fafc;
  font-family: Arial, sans-serif;
}

.catalog__title {
  margin: 0 0 24px;
  color: #111827;
  text-align: center;
  font-size: 32px;
}

.catalog__grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(220px, 280px));
  justify-content: center;
  gap: 24px;
}

@media (max-width: 900px) {
  .catalog__grid {
    grid-template-columns: repeat(2, minmax(220px, 280px));
  }
}

@media (max-width: 600px) {
  .catalog__grid {
    grid-template-columns: minmax(220px, 280px);
  }
}
</style>
