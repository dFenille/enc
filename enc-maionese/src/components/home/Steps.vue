<template>
    <section id="como-participar" class="steps scroll-mt-34 relative bg-primary-darker px-8 lg:px-4 pt-14 text-center">
        <div class="steps-title inline-flex">
            <h2 class="sr-only">
                Como jogar
            </h2>
            <picture>
                <img class="-mt-32" src="/assets/images/home/steps/steps-title.webp" width="463" height="85" alt="Os prêmios são distribuídos conforme a classificação no ranking">
            </picture>
        </div>
        <div class="steps-description bg-secondary max-w-xl lg:max-w-6xl mx-auto px-0 py-2 rounded-4xl">
            <div class="flex flex-wrap justify-around mx-4 my-6 px-2 py-6 border-primary border-4 rounded-4xl">
                <div class="steps-description-image step my-4">
                    <picture>
                        <img src="/assets/images/home/steps/steps-description-01.webp" width="327" height="237" alt="Acesse Hellmann's Loot Irresistível com o código 3860-0142-3072 no campo de busca do Fortnite">
                    </picture>                
                </div>
                <div class="steps-description-image step my-4">
                    <picture>
                        <img src="/assets/images/home/steps/steps-description-02.webp" width="327" height="237" alt="Jogue e receba seu código exclusivo para cadastro ao final da sua gameplay">
                    </picture>
                </div>
                <div class="steps-description-image step my-4">
                    <a href="" target="_blank">
                        <picture>
                            <img src="/assets/images/home/steps/steps-description-03.webp" width="327" height="237" alt="Inscreva-se aqui fornecendo seus dados pessoais e o código recebido">
                        </picture>
                    </a>
                </div>
            </div>
        </div>
        <div class="steps-additional-info inline-flex py-12">
            <picture>
                <source media="(min-width: 1024px)" srcset="/assets/images/home/steps/steps-additional.webp" width="820" height="248">
                <img src="/assets/images/home/steps/steps-additional-mob.webp" width="600" height="312" alt="Você pode se desafiar quantas vezes quiser! Cada nova participação requer um novo código de performance obtido ao jogar novamente. Os pontos são armazenados em sua conta e formam um ranking. Apenas a maior pontuação obtida será considerada. Só é possível cadastrar novos códigos até o dia 25/11.">
            </picture>
        </div>
    </section>
</template>

<script>
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

export default{
    name: "Steps",
    mounted() {
        ScrollTrigger.refresh();
        gsap.fromTo(
        ".steps-title",
        {   
            opacity: 0,
            y: -200
        }, {
            opacity: 1,
            y: 0,
            duration: 1,
            scrollTrigger: {
                trigger: '.steps',
                start: 'top 90%',
            }      
        }
        )
        gsap.fromTo(
            ".steps-description-image",
            {   
                opacity: 0,
                y: -200
            }, {
                opacity: 1,
                y: 0,
                duration: 1,
                stagger: .5,
                scrollTrigger: {
                    trigger: '.steps-description',
                    start: 'top center',
                }
            }
        )
        gsap.fromTo(
            ".steps-additional-info",
            {   
                opacity: 0,
                y: -200
            }, {
                opacity: 1,
                y: 0,
                duration: 1,
                scrollTrigger: {
                    trigger: '.steps',
                    start: '70% 90%',
                }      
            }
        )
    },        
}
</script>