<template>
  <div class="product-card">
    <img :src="image" :alt="name" width="150" />
    <h2>{{ name }}</h2>
    <p>{{ description }}</p>
    <p>Price: ${{ price }}</p>
  </div>
</template>

<script>
export default {
  name: "ProductCard",
  props: {
    name: String,
    description: String,
    price: Number,
    image: String
  }
};
</script>

<style scoped>
.product-card {
  border: 1px solid #ccc;
  padding: 10px;
  width: 200px;
}
</style>