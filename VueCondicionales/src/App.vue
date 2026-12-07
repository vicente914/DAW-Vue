<script setup>
import {ref, computed} from 'vue';

//Ejercicio 1
  const encendida = ref(false);


//Ejercicio 2
  const mostrar = ref(false);

//Ejercicio 3
  const contador = ref(0);


//Ejercicio 4
const edad = ref(0);

//Ejercicio 5
const nota = ref('');

//Ejercicio 6
  const clave = ref('');

//Ejercicio 7
  const nombre = ref('');

//Ejercicio 8
  const texto = ref('');

//Ejercicio 9 y 10
  const tareas = ref([]);
  const nuevaTarea = ref('');

//Ejercicio 11
  const metodoPago = ref('');

//Ejercicio 12 
  const stock = ref(5);
</script>

<template>
  <main>
    <h1>Relacion condicionales</h1>
    <h2> </h2>

    <article>
      <h2>Ejercicio 1, interruptor de luz</h2>
      <button type="button" @click="encendida = !encendida">Encender / Apagar</button><label>{{ encendida }}</label>
      <p v-if="encendida">La luz esta encendida</p>
      <p v-else>La luz esta apagada</p>
    </article>

    <article>
      <h2>Ejercicio 2, Mostrar u ocultar secreto</h2>
      <button type="button" @click="mostrar = !mostrar">Mostrar contenido</button><label>{{ mostrar }}</label>
      <p v-if="mostrar">Este es el mensaje oculto y secreto</p>
      <p v-else>Contenido oculto</p>
    </article>

    <article>
      <h2>Ejercicio 3, contador con limite visual</h2>
        <button type="button" @click="contador++">+1</button>
        <button type="button" @click="contador--">-1</button>
        <p>{{ contador }}</p>
        <p v-if="contador > 0">Valor positivo</p>
        <p v-else-if="contador < 0">Valor negativo</p>
        <p v-else>El contador esta a 0</p>
    </article>

    <article>
      <h2>Ejercicio 4, verificador de mayor de edad</h2>
      <input type="number" v-model="edad"><label>{{ edad }}</label>
      <p v-if="edad === ''">Escribe tu edad</p>
      <p v-else-if="edad < 0">Edad no valida, escribe una edad valida</p>
      <p v-else-if="edad >= 18">Acceso permitido</p>
      <p v-else>Acceso denegado</p>
    </article>


    <article>
      <h2>Ejercicio 5, Comprobador de aprobados</h2>
      <input type="number" v-model="nota">

      <p v-if="nota === ''">Escribe la nota</p>
      <p v-else-if="nota >= 5">Aprobado</p>
      <p v-else>Suspenso</p>

    </article>

    <article>
      <h2>Ejercicio 6, Validacion de contraseñas</h2>
      <input type="password" v-model="clave">

      <p v-if="clave === ''">Este campo es obligatorio</p>
      <p v-else-if="clave.length < 6">Contraseña demsiado corta</p>
      <p v-else>Longitud correcta</p>
    </article>


    <article>
      <h2>Ejercicio 7, Aviso de campo vacio</h2>
      <input type="text" v-model="nombre">
      <p v-if="nombre === ''">Por favor, escribe tu nombre</p>
      <p v-else>Hola {{ nombre }}</p>
    </article>

    <article>
      <h2>Ejercicio 8, Boton limpiar formulario</h2>
      <input v-model="texto">
      <p v-if="texto.length > 0">
        <button type="button" @click="texto = ''">Limpiar</button>
      </p>
    </article>

    <article>
      <h2>Ejercicio 9 y 10, lista tareas con añadir/eliminar y mensaje de lista vacia</h2>
      <input v-model="nuevaTarea">
      <p v-if="nuevaTarea.length > 0">
        <button type="button" @click="tareas.push(nuevaTarea)">Añadir tarea</button>
      </p>
      
      <p v-if="tareas.length === 0">
        No hay tareas pendientes
      </p>
      <p v-else>
        <ul>
          <li v-for="(tarea, index) in tareas" :key="index">
            {{ tarea }}
            <button type="button" @click="tareas.splice(index, 1)">X</button>
          </li>
        </ul>
      </p>
    </article>

    <article>
      <h2>Ejercicio 11, selector metodo de pago</h2>
      <select v-model="metodoPago">
        <option value="tarjeta">Tarjeta</option>
        <option value="efectivo">Efectivo</option>
      </select>

      <p v-if="metodoPago === 'tarjeta'">
        <label>Numero de tarjeta: </label>
        <input type="text" placeholder="ej: 0000 0000 0000 0000">
      </p>

      <p v-else-if="metodoPago === 'efectivo'">
        Pagaras al recibir el pedido
      </p>

      <p v-else>
        Elige un metodo de pago
      </p>
    </article>

    <article>
      <h2>Ejercicio 12, Carrito simple y control de stock</h2>
      <p v-if="stock > 0">
        <button type="button" @click="stock--">Comprar unidad</button>
        <label>Unidades disponibles: {{ stock }}</label>
      </p>

      <p v-else>
        Agotado
      </p>
    </article>

  </main>
</template>

<style scoped>
</style>
