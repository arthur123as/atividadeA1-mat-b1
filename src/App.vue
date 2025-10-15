<template>
  <div style="background-color: #ffe600; min-height: 100vh;">
    <Navbar />
    <Carousel />
    <div  class="grid md:grid-cols-3 lg:grid-cols-4">
      <Card :produto ="p" v-for="p in produtos" :key="p.id"/>
    </div>
    <Footer />
  </div>
</template>

<script>
  import Navbar from './components/Navbar.vue'
  import Card from './components/Card.vue'
  import Carousel from './components/Carousel.vue'
  import Footer from './components/Footer.vue'

  import produtos from './assets/produtos.json'
  export default {
    name: "App",
    components: {
      Navbar,
      Card,
      Carousel,
      Footer
    },
    data(){
      return {
        produtos
      }
    }
  }
</script>