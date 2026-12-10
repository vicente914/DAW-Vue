<script setup>
    defineProps(['titulo', 'poster'])
</script>

<template>
    <img :src="poster">
    <h1>Soy una pelicula con titulo {{ titulo }}</h1>
</template>