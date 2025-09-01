<template>
    <section id="premios" class="prizes scroll-mt-12 relative min-h-[612px] lg:min-h-[1200px] bg-[url('/assets/images/home/prizes/prizes-bg-mob.webp')] lg:bg-[url('/assets/images/home/prizes/prizes-bg.webp')] bg-position-[top_center] bg-primary-darker bg-contain lg:bg-cover bg-no-repeat text-center px-8 lg:px-4 py-20 lg:py-8">
        <div class="hidden lg:block balloon absolute -top-35 left-0">
            <picture>
                <img src="/assets/images/home/prizes/prizes-balloon-01.webp" alt="">
            </picture>
        </div>
        <div class="hidden lg:block balloon absolute bottom-12 left-[calc(50%+520px)]">
            <picture>
                <img src="/assets/images/home/prizes/prizes-balloon-02.webp" alt="">
            </picture>
        </div>
        <div class="prizes-title inline-flex mb-8">
            <h2 class="sr-only">
                Prêmios
            </h2>
            <picture>
                <source media="(min-width: 1024px)" srcset="/assets/images/home/prizes/prizes-title.webp">
                <source srcset="/assets/images/home/prizes/prizes-title-mob.webp">
                <img src="/assets/images/home/prizes/prizes-title-mob.webp" alt="Os prêmios são distribuídos conforme a classificação no ranking">
            </picture>
        </div>
        <div class="prizes-position flex flex-wrap justify-center max-w-7xl mx-auto">
            <div class="prizes-position-image mb-8">
                <picture>
                    <img src="/assets/images/home/prizes/prizes-first.webp" alt="Primeiro lugar: um ano de clube Fortnite, kit exclusivo Hellmann's e Fúria e uma experiência Fúria em São Paulo, com acompanhante">
                </picture>
            </div>
            <div class="prizes-position-image mb-8">
                <picture>
                    <img src="/assets/images/home/prizes/prizes-second.webp" alt="Segundo lugar: seis meses de clube Fortnite e kit exclusivo da Hellmann's e Fúria">
                </picture>
            </div>
            <div class="prizes-position-image mb-8">
                <picture>
                    <img src="/assets/images/home/prizes/prizes-third.webp" alt="Terceiro lugar: três meses de clube Fortnite e kit exclusivo Hellmann's e Fúria">
                </picture>
            </div>
            <div class="prizes-position-image mb-8">
                <picture>
                    <img src="/assets/images/home/prizes/prizes-fourth.webp" alt="Quarto ao décimo lugar: um mês de clube Fortnite e kit exclusivo Hellmann's e Fúria">
                </picture>
            </div>
        </div>
    </section>
</template>

<script>
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

export default{
    name: "Prizes",
    mounted() {
        gsap.fromTo(
        ".prizes-title",
        {   
            opacity: 0,
            y: -200
        }, {
            opacity: 1,
            y: 0,
            duration: 1,
            scrollTrigger: {
                trigger: ".prizes-title",
                start: "bottom 50%",
            }            
        }
        )
        gsap.fromTo(
        ".prizes-position-image",
        {   
            opacity: 0,
            y: -200
        }, {
            opacity: 1,
            y: 0,
            duration: 1,
            stagger: .5,
            scrollTrigger: {
                trigger: ".prizes-position-image",
                start: "bottom 70%",
            }
        }
        )
    },        
}
</script>