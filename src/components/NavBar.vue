<template>
    <div class="tot">
        <nav>
            <div class="davidavo">
            <div class="davida">
            <router-link to="/"><img :src="logo" alt=""></router-link>
            <router-link to="">Davida</router-link>
            </div>
            <div class="divo">
            <router-link to="">Personal</router-link>
            <router-link to="">Business</router-link>
            </div>
            </div>
            <div class="divt">
            <router-link to="">Features</router-link>
            <router-link to="">Company</router-link>
            <router-link to="">Loan Calculator</router-link>
            <router-link to="">FAQ</router-link>
            <router-link to="">Help</router-link>
            <button onclick="location.href='/auth'">Sign Up</button>
            </div>
        </nav>
        <hr style="color: white; width: 80%; justify-self: center;">
    </div>
</template>

<script>
    import { RouterLink } from 'vue-router'
    import logo from '@/assets/logo.png'
    import Auth from '@/views/Auth.vue'

    export default {
        data() {
            return {
                logo: logo
            }

            view: {
                RouterLink,
                Auth
            }
        }
    }
</script>

<style lang="scss" scoped>
    .tot {
        position: sticky;
        top: 0;
        z-index: 1000;
    }
    nav {
        display: flex;
        justify-content: space-around;
        align-items: center;
        font-family: 'Poppins', sans-serif;
        height: 6rem;
        color: white;
        background-color: #2E1661;
        font-weight: 600;
        // border: 2px solid red;
        // padding: 0 5rem;

        button {
            background-color: white;
            border-radius: 5px;
            width: 8rem;
            height: 3rem;
            color: blueviolet;
            font-family: 'Poppins', sans-serif;
            font-weight: 400;
        }

        .divo, .divt {
            display: flex;
            gap: 2rem;
            align-items: center;
        }

        .davida {
            font-size: 2rem;
            font-weight: 700;
            display: flex;
            align-items: center;
        }

        // hr {
        //     width: 10rem;
        //     color: white;
        // }

        .davidavo {
            display: flex;
            gap: 5rem;
        }

        img {
            width: 10rem;
            height: 8rem;
            position: relative;
        }
    }
</style>