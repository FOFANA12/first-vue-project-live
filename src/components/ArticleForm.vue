<template>
    <h1>Liste des articles</h1>
    <ul>
        <li v-for="art in articles" :key="art.id"
        class="myLi"
        :class="{'red-line' : art.price > 10}">
            Id : {{ art.id }}, Nom : {{ art.name }}, Prix : {{ art.price }}
        </li>
    </ul>
    <p v-html="description" />
</template>

<script setup>
const articles = [
    {id: 1, name: "Article 1", price: 10},
    {id: 2, name: "Article 2", price: 30},
    {id: 3, name: "Article 3", price: 50},
]

const description = "<strong>Find</strong> your perfect <br> royalty-free image or video to download and use. ✓ Royalty-free ✓ No attribution required ✓ High quality images."
</script>

<style scoped>
.red-line{
    color: red;
}
</style>