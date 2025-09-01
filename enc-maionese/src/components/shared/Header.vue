<template>
    <header>
        <div class="min-h-[64px]"></div>
        <nav class="fixed top-0 left-0 w-full bg-secondary shadow-md z-50 text-end lg:text-center">
            <div class="flex lg:hidden justify-between items-center px-4">
                <div class="logo max-w-22">
                    <picture>
                        <img src="/assets/images/shared/logo.png" alt="Hellmann's">
                    </picture>
                </div>
                <button 
                class="lg:hidden text-blue-900 focus:outline-none py-5"
                @click="isOpen = !isOpen"
                >
                    <p class="sr-only">Alternar menu</p>
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7" fill="none"
                            viewBox="0 0 24 24" stroke="currentColor">
                        <path v-if="!isOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                            d="M4 6h16M4 12h16M4 18h16"/>
                        <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                            d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>

            <ul class="hidden lg:inline-flex w-full max-w-6xl justify-between items-center font-bold text-primary font-expanded">
                <li v-for="(link, i) in links" :key="i" class="mx-6 py-5">
                    <a :href="link.href" class="uppercase hover:underline">
                        {{ link.name }}
                    </a>
                </li>
                <li class="ml-6">
                    <a href="#"
                    class="uppercase bg-primary hover:bg-primary-darker text-secondary hover:underline px-6 py-5 block transition">
                        Participe
                    </a>
                </li>
            </ul>

            <transition name="fade">
                <div v-if="isOpen" class="lg:hidden bg-secondary border-t border-secondary font-expanded uppercase">
                    <ul class="flex flex-col font-bold text-primary text-center">
                    <li v-for="(link, i) in links" :key="i" class="px-6 py-3 border-b border-secondary">
                        <a :href="link.href" @click="closeMenu" class="hover:underline">
                        {{ link.name }}
                        </a>
                    </li>
                    <li>
                        <a href="#"
                        class="w-full bg-primary hover:bg-secondary text-secondary px-6 py-3 inline-block transition">
                            Participe
                        </a>
                    </li>
                    </ul>
                </div>
            </transition>
        </nav>
    </header>
</template>

<script>
export default {
    name: "Header",
  data() {
    return {
      isOpen: false,
      links: [
        { name: "HOME", href: "#" },
        { name: "PRÊMIOS", href: "#premios" },
        { name: "COMO PARTICIPAR", href: "#como-participar" },
        { name: "RANKING", href: "#" },
      ]
    }
  },
  methods: {
    closeMenu() {
      this.isOpen = false
    }
  }
}
</script>

<style>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>