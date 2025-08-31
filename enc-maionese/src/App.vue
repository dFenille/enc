<script>
  import Header from './components/shared/Header.vue';
  import Hero from './components/home/Hero.vue';
  import Prizes from './components/home/Prizes.vue';
import Steps from './components/home/Steps.vue';

  export default{
    name: 'App',
    components: {
      Header,
      Hero,
      Prizes,
      Steps
    }
  }
</script>

<template>
  <Header/>
  <Hero/>
  <Prizes/>
  <Steps/>
</template>

<style scoped></style>