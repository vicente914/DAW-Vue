<script setup>
    import Pelicula from './components/Pelicula.vue'

    var titulos = ["dylan 1", "dylan 2", "dylan 3"];
</script>
   
<template>
    <Pelicula v-for="tituloPeli in titulos" :titulo="tituloPeli"></Pelicula>
    
</template>