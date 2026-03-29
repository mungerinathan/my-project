<script>
import ProductCard from './components/ProductCard.vue'

export default {
  name: 'App',
  components: { ProductCard },
  data() {
    return {
      products: [
        { id: 1, name: 'iPhone 15', description: 'Apple phone', price: 1200, image: './assets/nathan.png' },
        { id: 2, name: 'MacBook Pro', description: 'Apple laptop', price: 2500, image: './assets/nathan.png' },
        { id: 3, name: 'Samsung Galaxy S23', description: 'Android phone', price: 1000, image: './assets/nathan.png' }
      ]
    }
  }
}
</script>