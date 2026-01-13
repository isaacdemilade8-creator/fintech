<template>
    <div>
        <main>
            <div class="textimage">
                <HeroText />
                <HeroImage />
            </div>
        </main>
    </div>
</template>

<script>
    import HeroText from '@/components/HeroText.vue'
    import HeroImage from '@/components/HeroImage.vue'
    export default {
        components: { HeroText, HeroImage }
    }
</script>

<style lang="scss" scoped>
    main {
        height: 90vh;
        display: flex;
        justify-content: center;
        align-items: center;
        background: linear-gradient(95deg, #2E1661 50%, #FF0069 100%);

        .textimage {
            display: flex;
            justify-content: space-around;
            align-items: center;
            width: 80%;
        }
    }
</style>