<script>
  import Header from './components/shared/Header.vue';
  import Footer from './components/shared/Footer.vue';
  import Hero from './components/home/Hero.vue';
  import Prizes from './components/home/Prizes.vue';
  import Steps from './components/home/Steps.vue';
  import BuyBanner from './components/home/BuyBanner.vue';

  export default{
    name: 'App',
    components: {
      Header,
      Footer,
      Hero,
      Prizes,
      Steps,
      BuyBanner
    }
  }
</script>

<template>
  <Header/>
    <main>
      <Hero/>
      <Prizes/>
      <Steps/>
      <BuyBanner/>
    </main>
  <Footer/>
</template>

<style scoped></style>