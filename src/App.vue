<template>
  <div id="app">
    <h1>My Product List</h1>
    <div class="products">
      <ProductCard
        v-for="product in products"
        :key="product.id"
        :name="product.name"
        :description="product.description"
        :price="product.price"
        :image="product.image"
      />
    </div>
  </div>
</template>

<script>
import ProductCard from './components/ProductCard.vue'

export default {
  name: 'App',
  components: { ProductCard },
  data() {
    return {
      products: [
        { id: 1, name: 'iPhone 15', description: 'Apple phone', price: 1200, image: require('./assets/mungeri.png') },
        { id: 2, name: 'MacBook Pro', description: 'Apple laptop', price: 2500, image: require('./assets/rema.png') },
        { id: 3, name: 'Samsung Galaxy S23', description: 'Android phone', price: 1000, image: require('./assets/haso.png') }
      ]
    }
  }
}
</script>

<style>
.products {
  display: flex;
  gap: 20px;
}
</style>