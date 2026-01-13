<template>
  <div class="app">
    <NavBar />
    <router-view />
    <Footer />
  </div>
</template>

<script>
  import Button from './components/Button.vue'
  import LandingPage from './views/LandingPage.vue'
  import NavBar from './components/NavBar.vue'
  import Footer from './components/Footer.vue'
  export default {
    components: { Button, LandingPage, NavBar, Footer }
  }
</script>

<style lang="scss" scoped>
  .app {
    font-family: 'Roboto', sans-serif;
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    color: white;
  }
</style>