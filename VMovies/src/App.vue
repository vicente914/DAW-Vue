<script setup>
import { ref, computed, watch, onMounted, onUnmounted, nextTick } from 'vue';

import { buscarPeliculas, obtenerDetalle } from './api';
import { IMG_POR_DEFECTO } from './config';

const texto = ref(''); //Lo que se escribe en el buscador
const tipo = ref('movie'); //Serie o pelicula, tipo de resultados
const peliculas = ref([]); //Lista de resultados

const cargando = ref(false); // Hay una petición en curso?
const mensaje = ref(''); // Aviso para el usuario en caso de "sin resultados" o "error"

// ---- Estado de la busqueda en curso ----
let busquedaActual = '';
let tipoActual = 'movie';
let paginaActual = 1;
let hayMas = false;

let idBusqueda = 0;           // número de la búsqueda actual
let temporizadorBusqueda;     // el temporizador de "buscar al escribir"
const MIN_CARACTERES = 3;

//---- Detalle (modal) -----
const modalAbierto = ref(false);
const detalle = ref(null); //Datos en detalle de la pelicula
const mensajeDetalle = ref(''); // "Cargando", errores....
let idActual = null; //La ultima pelicula que se pidio

const camposDetalle = computed( () => {
  if(!detalle.value) return [];
  const d = detalle.value;

  // Campos que se muestran del detalle de una pelicula
  const campos = [
    { etiqueta: 'Valoración IMDb', valor: d.imdbRating },
    { etiqueta: 'Género', valor: d.Genre },
    { etiqueta: 'Duración', valor: d.Runtime },
    { etiqueta: 'Temporadas', valor: d.totalSeasons }, // solo existe en series
    { etiqueta: 'Director', valor: d.Director },
    { etiqueta: 'Reparto', valor: d.Actors },
    { etiqueta: 'Idioma', valor: d.Language },
    { etiqueta: 'Premios', valor: d.Awards },
    { etiqueta: 'Sinopsis', valor: d.Plot }
  ];


  return campos.filter(campo => campo.valor && campo.valor !== 'N/A');
});

async function abrirDetalle(id){
  idActual = id;
  modalAbierto.value = true;
  detalle.value = null;
  mensajeDetalle.value = 'Cargando...';
  document.body.style.overflow = 'hidden'; //Evitamos scroll mientras se ve el detalle de una pelicula

  let datos;
  try{
    datos = await obtenerDetalle(id);
  }  
  catch(error){
    console.error('Error al conectar con la API:', error);
    if(idActual === id) mensajeDetalle.value = 'No se pudo cargar el detalle';
    return;
  }

  // Si mientras cargaba cerraron el modal o abrieron otra pelicula, esta respuesta no sirve
  if(idActual !== id) return;

  if(datos.Response === 'False'){
    mensajeDetalle.value = datos.Error;
    return;
  }

  mensajeDetalle.value = '';
  detalle.value = datos;
}

function cerrarDetalle(){
  idActual = null;
  modalAbierto.value = false;
  document.body.style.overflow = '';
}


async function buscar(){
  clearTimeout(temporizadorBusqueda); //Por si se pulsa el boton buscar,cuando ya había una busqueda pendiente
  idBusqueda++;
  cargando.value = false;
  peliculas.value = [];
  mensaje.value = '';
  
  const textoLimpio = texto.value.trim();
  if(!textoLimpio){
    hayMas = false;
    return;
  } //Si no hay texto no se hace nada

  //Se empieza desde 0;
  busquedaActual = textoLimpio;
  tipoActual = tipo.value;
  paginaActual = 1;
  hayMas = true;

  await cargarPagina();
}

// Pide la siguiente página que toca y la añade debajo de las que ya tenemos (SCROLL INIFNITO)
async function cargarPagina(){
  if(cargando.value || !hayMas) return;

  const miBusqueda = idBusqueda; //a que busqueda pertenece la busqueda
  mensaje.value = '';
  cargando.value = true;

  let datos;
  try{
    datos = await buscarPeliculas(busquedaActual, tipoActual, paginaActual);
  }
  catch(error){
    if(miBusqueda !== idBusqueda) return; //si ya hay otra busqueda,detenemos el proceso de cargar la pagina
    console.error('error al conectar con la API', error);
    cargando.value = false;
    mensaje.value = paginaActual === 1
        ? 'Hubo un error al cargar las peliculas'
        : 'No se pudieron cargar más resultados';
    return;
  }

  if(miBusqueda !== idBusqueda) return;

  cargando.value = false;

  if(datos.Response === 'False'){
    hayMas = false;
    mensaje.value = paginaActual === 1
    ? `No se pudo encontrar "${busquedaActual}": ${datos.Error}`
    :`No se pudieron cargar más resultados: ${datos.Error}`;
    return;
  }

  //Añadimos nuevas peliculas a las que ya hay (sin repetir ninguna)
  const nuevas = datos.Search.filter(n => !peliculas.value.some(p => p.imdbID === n.imdbID));
  peliculas.value.push(...nuevas);

  hayMas = paginaActual * 10 < Number(datos.totalResults); //10 peliculas por página
  paginaActual++;

  await nextTick();
  comprobarScroll(); //Por si la pantalla aun no se ha llenado
}

function comprobarScroll(){
  const cercaDelFinal =
    window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 100;

  if(cercaDelFinal){
    cargarPagina(); // ya comprueba "cargando" y "hayMas"
  }
}

function cerrarDetalleEsc(e){
  if(e.key === 'Escape' && modalAbierto.value){
    cerrarDetalle();
  }
}

watch(texto, buscarAlEscribir); // al escribir
watch(tipo, buscar); //Actualiza los resultados cada vez que cambia entre series y peliculas

// Conectamos los eventos de "window" al montarse la app, y los quitamos al desmontarse
onMounted( () => {
  window.addEventListener('scroll', comprobarScroll);
  window.addEventListener('keydown', cerrarDetalleEsc);
});

//Evitamos que el evento se acumule varias veces cada vez que se ejecute
onUnmounted(() => {
  window.removeEventListener('scroll', comprobarScroll);
  window.removeEventListener('keydown', cerrarDetalleEsc);
});

function buscarAlEscribir(){
  clearTimeout(temporizadorBusqueda); // cancela el temporizador anterior
  temporizadorBusqueda = setTimeout(() => {
    const longitud = texto.value.trim().length;
    // Con el texto vacío buscar() limpia la lista; con 1-2 letras no hacemos nada
    if(longitud === 0 || longitud >= MIN_CARACTERES) buscar();
  }, 500);
}
</script>




<template>
  <header>
      <div class="header-contenido">
          <h1>VMovies</h1>
          <div class="buscador-grupo">
              <input type="text" id="inputBuscar" placeholder="Buscar película..." v-model="texto">
              <button class="boton" id="btnBuscar" @click="buscar">Buscar</button>
              <select class="boton" id="selectTipo" v-model="tipo">
                  <option value="movie">Películas</option>
                  <option value="series">Series</option>
              </select>
              <button class="boton" id="btnFavoritas">Favoritas</button>
          </div>
      </div>
  </header>
  <div id="contenedorPeliculas">

    <article v-for="pelicula in peliculas" :key="pelicula.imdbID" class="pelicula" @click="abrirDetalle(pelicula.imdbID)">
      <img :src="pelicula.Poster ==='N/A' ? IMG_POR_DEFECTO : pelicula.Poster" :alt="pelicula.Title">
      <p>{{ pelicula.Title }}</p>
      <p>{{ pelicula.Year }}</p>
    </article>

    <p v-if="cargando">Cargando...</p>
    <p v-else-if="mensaje">{{ mensaje }}</p>
  </div>

  <div v-if="modalAbierto" class="modal" @click.self="cerrarDetalle">
    <div class="modal-contenido">
      <button class="modal-cerrar" @click="cerrarDetalle">&times;</button>

      <div id="detalleContenido">
        <p v-if="mensajeDetalle">{{ mensajeDetalle }}</p>

        <template v-else-if="detalle">
          <img :src="detalle.Poster === 'N/A' ? IMG_POR_DEFECTO : detalle.Poster" :alt="detalle.Title">
          <div class="detalle-info">
            <h2>{{ detalle.Title }} ({{ detalle.Year }})</h2>
            <p v-for="campo in camposDetalle" :key="campo.etiqueta">
              <strong>{{ campo.etiqueta }}:</strong> {{ campo.valor }}
            </p>
          </div>
        </template>
      </div>
    </div>
  </div>
</template>


