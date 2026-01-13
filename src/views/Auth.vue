<template>
    <div class="container">
        <div class="subcontainerone">
            <div></div>
            <div></div>
        </div>
        <div class="subcontainertwo"></div>
    </div>
</template>

<script>
    export default {
        
    }
</script>

<style lang="scss" scoped>
.container {
        width: 100%;
        height: 100vh;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        gap: 5rem;
        background-color: #FFFFFF;
    
    .subcontainerone {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 5rem;
        margin-top: 10rem;

        div {
            width: 15rem;
            height: 15rem;
            background-color: lightgray;
            border-radius: 50%;
        }
    }
}
</style>