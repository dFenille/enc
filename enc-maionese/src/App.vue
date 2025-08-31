<script>
  import Header from './components/shared/Header.vue';
  import Hero from './components/home/Hero.vue';
  import Prizes from './components/home/Prizes.vue';

  export default{
    name: 'App',
    components: {
      Header,
      Hero,
      Prizes
    }
  }
</script>

<template>
  <Header/>
  <Hero/>
  <Prizes/>
</template>

<style scoped></style>