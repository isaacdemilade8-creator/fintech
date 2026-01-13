<template>
    <div>
        <img class="backmain" src="@/assets/backmain.png" alt="">
        <img class="main" src="@/assets/main.png" alt="Hero Image">
        <img class="downmain" src="@/assets/downmain.png" alt="Down Main Image">
    </div>
</template>

<script>
    export default {
        
    }
</script>

<style lang="scss" scoped>
    div {
        display: flex;
        justify-content: center;
        align-items: center;
        // border: 2px solid red;
        width: 100%;

        .main {
            width: 30rem;
            height: 43.8rem;
            border-radius: 1rem;
            z-index: 10;
            position: relative;
            right: 5rem;
        }
        .backmain {
            position: absolute;
            width: 35rem;
            height: 15rem;
            border-radius: 1rem;
            z-index: 5;
            top: 10rem;
            left: 54rem;
        }
        .downmain {
            position: absolute;
            width: 40rem;
            height: 10rem;
            border-radius: 1rem;
            z-index: 20;
            top: 39rem;
            left: 50rem;
        }
    }

</style>