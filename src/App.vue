<template>
  <div class="app slide-up">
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

  @keyframes slideUp {
  from {
    transform: translateY(30px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.slide-up {
  animation: slideUp 1.0s ease-out forwards;
}
</style>