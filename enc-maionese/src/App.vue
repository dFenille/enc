<script>
  import Header from './components/shared/Header.vue';
  import Hero from './components/home/Hero.vue';
  import Prizes from './components/home/Prizes.vue';
import Steps from './components/home/Steps.vue';
import BuyBanner from './components/home/BuyBanner.vue';

  export default{
    name: 'App',
    components: {
      Header,
      Hero,
      Prizes,
      Steps,
      BuyBanner
    }
  }
</script>

<template>
  <Header/>
  <Hero/>
  <Prizes/>
  <Steps/>
  <BuyBanner/>
</template>

<style scoped></style>