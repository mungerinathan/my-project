<template>
  <div class="product-card">
    <img :src="product.image" :alt="product.name" />
    <h3>{{ product.name }}</h3>
    <p>{{ product.description }}</p>
    <p class="price">${{ product.price }}</p>
    <button @click="buyProduct">Buy Now</button>
  </div>
</template>

<script>
export default {
  name: "ProductCard",
  props: {
    product: Object
  },
  methods: {
    buyProduct() {
      alert(`You clicked Buy for ${this.product.name}!`);
    }
  }
}
</script>

<style scoped>
.product-card {
  border: 1px solid #ddd;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
  width: 200px;
  margin: 10px;
}
.product-card img {
  width: 150px;
  height: 150px;
  object-fit: cover;
  margin-bottom: 10px;
}
.price {
  font-weight: bold;
  color: green;
}
button {
  padding: 5px 10px;
  cursor: pointer;
  border-radius: 5px;
  background-color: #42b883;
  color: white;
  border: none;
}
button:hover {
  background-color: #2c8c6d;
}
</style>