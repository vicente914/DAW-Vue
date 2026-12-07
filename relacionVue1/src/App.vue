<script setup>
import {ref, computed} from 'vue'

  const contador = ref(0);

  const nombre = 'Vicente';
  const anioActual = '2026';


  const precioBase = 10;
  const iva = 21;  
  const precioFinal = computed( () => precioBase + (precioBase * iva) / 100);

  const coche = {
    marca: 'Audi',
    modelo: 'A3',
    kilometros: '50'
  }

  const mensaje = ref('');
  
  const texto = ref('');

  const ciudadSeleccionada = ref('');

  const acepta = ref(false);


  const frutas = ['Manzana', 'Pera', 'Naranja'];

  const lenguajes = ['HTML', 'CSS', 'JavaScript']

  const productos = ref([
    {id: 1, nombre: 'peluche', precio:15},
    {id: 2,nombre: 'libro',precio: 20},
    {id: 3,nombre: 'camisa',precio: 40}
  ])


  const tituloSeccion = ref('');
  const tareas = [
    'tarea1',
    'tarea2',
    'tarea3'
  ]
</script>

<template>
  <h1>Relacion de ejercicios 1</h1>
  <h2> a </h2>

  <main>
    <article>
      <h2>Ejercicio 1, CONTADOR</h2>
        <button @click="contador++">Click aquí para sumar</button>
        <label>:   {{ contador }}</label>
      
    </article>


    <article>
      <h2>Ejercicio 2, SALUDO</h2>
      <p>Hola soy {{ nombre }} y estamos en {{ anioActual }}</p>
    </article>

    <article>
      <h2>Ejercicio 3, PRECIO E IVA</h2>
      <p>Precio base: {{ precioBase }}</p>
      <p>IVA: {{ iva }}%</p>
      <p>Precio con iva incluido: {{ precioFinal}}</p>
    </article>

    <article>
      <h2>Ejercicio 4, ACCESO A UN OBJETO</h2>
      <h3>Datos de nuestro coche</h3>
      <p>Marca: {{ coche.marca }}</p>
      <p>Modelo: {{ coche.modelo }}</p>
      <p>Kilometros: {{ coche.kilometros }}</p>
    </article>
     

    <article>
      <h2>Ejercicio 5, ECO DE TEXTO</h2>
      <input type="text" v-model="mensaje">
      <p>Has escrito: {{ mensaje }}</p>
    </article>


    <article>
      <h2>Ejercicio 6, Contador de caracteres</h2>
      <textarea v-model="texto"></textarea>
      <p>Longitud: {{ texto.length }}</p>
    </article>

    <article>
      <h2>Ejercicio 7, Selector de ciudad</h2>
      <select v-model="ciudadSeleccionada">
        <option>Granada</option>
        <option>Málaga</option>
        <option>Madrid</option>
        <option>Sevilla</option>
      </select>
      <p>Ciudad seleccionada: {{ ciudadSeleccionada }}</p>
    </article>

    <article>
      <h2>Ejercicio 8, Casilla de confirmacion</h2>
      <input type="checkbox" v-model="acepta"><label>Estado: {{ acepta }}</label>
    </article>

    <article>
      <h2>Ejercicio 9, Lista simple</h2>
      <h3>Nuestra lista de frutas</h3>
      <ul>
        <li v-for="fruta in frutas">
          {{ fruta }}
        </li>
      </ul>
    </article>

    <article>
      <h2>Ejercicio 10, Lista con posicion</h2>
      <p v-for="(lenguaje, index) in lenguajes">{{ index+1 }}. {{ lenguaje }}</p>
    </article>

    <article>
      <h2>Ejercicio 11, Objetos con :key</h2>
      <ol>
        <li v-for="producto in productos" :key = "producto.id">
          {{producto.nombre}} - {{ producto.precio }}
        </li>
      </ol>
    </article>

    <article>
      <h2>Ejercicio 12, editar un dato de una lista</h2>
      <ol>
        <li v-for="producto in productos" :key = "producto.id">
          {{producto.nombre}} - {{ producto.precio }}
          <input type="number" v-model="producto.precio">
        </li>
      </ol>
    </article>

    <article>
      <h2>Ejercicio 13, titulo dinamico desde input</h2>
      <input v-model="tituloSeccion">
      <h3>{{ tituloSeccion }}</h3>
      <ul>
        <li v-for="tarea in tareas">
          {{ tarea }}
        </li>
      </ul>
    </article>
  </main>
</template>


