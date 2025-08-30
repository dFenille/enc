<script>
  import Header from './components/shared/Header.vue';
  import Hero from './components/home/Hero.vue';

  export default{
    name: 'App',
    components: {
      Header,
      Hero
    }
  }
</script>

<template>
  <Header/>
  <Hero/>
</template>

<style scoped></style>