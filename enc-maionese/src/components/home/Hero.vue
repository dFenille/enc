<script>
    export default{
        name: "Hero",
    }
</script>

<template>
    <section id="hero" class="hero relative min-h-[447px] lg:min-h-[648px] bg-[url('/assets/images/home/hero/hero-bg-mob.webp')] lg:bg-[url('/assets/images/home/hero/hero-bg.webp')] bg-position-[top_center] bg-primary-darker bg-contain lg:bg-auto bg-no-repeat text-center">
        <div class="hero-campaign-logo inline-flex max-w-[350px] lg:max-w-none pt-4 lg:pt-0 mx-4 lg:mx-0 lg:absolute lg:top-10 left-[calc(50%-400px)]">
            <picture>
                <img src="/assets/images/home/hero/hero-campaign-logo.webp" alt="Promoção Loot Irresistível Hellman's">
            </picture>
            <p class="sr-only">Criado no Fortnite. Isto não é patrocinado, apoiado ou administrado pela Epic Games, Inc. Código da ilha: 3860-0142-3072.</p>
        </div>
    </section>
    <section id="post-hero" class="font-expanded text-center text-2xl lg:text-3xl text-primary my-10 mx-4 md:mx-0">
        <p>Participe do <strong>Desafio Hellman's Loot Irresistível</strong><br/> e concorra a prêmios especiais</p>
        <div class="mt-8">
            <a class="btn-primary transition-colors" href="">Participe</a>
        </div>
    </section>
</template>