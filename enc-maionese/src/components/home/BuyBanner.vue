<template>
    <section id="compre-agora" class="buy-banner relative font-expanded text-center text-2xl lg:text-3xl text-primary pt-8 pb-12 shadow-[inset_0_-10px_20px_rgba(0,0,0,0.35)]">
        <div>
            <div class="mayo hidden lg:block absolute top-5 left-[calc(50%)] lg:left-[calc(50%-460px)] lg:rotate-none">
                <picture>
                    <img src="/assets/images/home/buy-banner/mayo.webp" alt="">
                </picture>
            </div>
            <div class="mayo hidden lg:block absolute top-5 left-[calc(50%)] lg:left-[calc(50%+380px)] lg:rotate-none">
                <picture>
                    <img src="/assets/images/home/buy-banner/mayo.webp" alt="">
                </picture>
            </div>
        </div>
        <p>Garanta aqui o sabor irresistível<br/> para a sua gameplay</p>
        <div class="cta mt-8">
            <a class="btn-primary transition-colors" href="">Compre agora</a>
        </div>   
    </section>
</template>

<script>
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

export default{
    name: "BuyBanner",
    mounted() {
        gsap.fromTo(
            ".mayo",
            {   
                opacity: 0,
                y: -200
            }, {
                opacity: 1,
                y: 0,
                duration: 1,
                scrollTrigger: {
                    trigger: ".mayo",
                    start: "center center",
                }
            }
        )
        gsap.fromTo(
        ".buy-banner p, .buy-banner .cta",
        {   
            opacity: 0,
            y: -200
        }, {
            opacity: 1,
            y: 0,
            duration: 1,
            stagger: .5,
            scrollTrigger: {
                trigger: ".buy-banner p",
                start: "center center",
            }            
        }
        )
    },        
}
</script>