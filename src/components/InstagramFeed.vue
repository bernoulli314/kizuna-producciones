<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// Cambia esta dirección por la que te mostró `wrangler deploy`
const URL_FEED =
  import.meta.env.VITE_FEED_URL ||
  'https://kizuna-social-feed.diegosapbee.workers.dev/instagram'

const PERFIL = 'https://www.instagram.com/kizunafest.cl/'

// Cada cuántos milisegundos avanza un post (3000 = 3 segundos)
const INTERVALO_MS = 3000

const posts = ref([])
const estado = ref('cargando') // 'cargando' | 'listo' | 'error'
const pista = ref(null)
const pausado = ref(false)

let controlador = null
let temporizador = null
let reanudar = null

/* ---------- Movimiento: de a un post ---------- */

// Ancho de un post + el espacio entre posts
const paso = () => {
  const el = pista.value
  const primero = el?.firstElementChild
  if (!primero) return 0
  const espacio = parseFloat(getComputedStyle(el).columnGap) || 0
  return primero.getBoundingClientRect().width + espacio
}

const alFinal = () => {
  const el = pista.value
  return el.scrollLeft + el.clientWidth >= el.scrollWidth - 2
}

const siguiente = () => {
  const el = pista.value
  if (!el) return
  if (alFinal()) el.scrollTo({ left: 0, behavior: 'smooth' }) // vuelve al inicio
  else el.scrollBy({ left: paso(), behavior: 'smooth' })
}

const anterior = () => {
  const el = pista.value
  if (!el) return
  if (el.scrollLeft <= 2) el.scrollTo({ left: el.scrollWidth, behavior: 'smooth' }) // salta al final
  else el.scrollBy({ left: -paso(), behavior: 'smooth' })
}

/* ---------- Avance automático ---------- */

const iniciarAutoplay = () => {
  const sinMovimiento = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (sinMovimiento) return
  temporizador = setInterval(() => {
    if (!pausado.value) siguiente()
  }, INTERVALO_MS)
}

// En celular: pausa mientras el dedo toca y retoma unos segundos después
const alTocar = () => {
  pausado.value = true
  clearTimeout(reanudar)
}
const alSoltar = () => {
  reanudar = setTimeout(() => (pausado.value = false), 4000)
}

/* ---------- Carga de datos ---------- */

onMounted(async () => {
  controlador = new AbortController()
  try {
    const resp = await fetch(URL_FEED, { signal: controlador.signal })
    if (!resp.ok) throw new Error(`Estado ${resp.status}`)
    const datos = await resp.json()
    posts.value = datos.posts ?? []
    estado.value = posts.value.length ? 'listo' : 'error'
    if (estado.value === 'listo') iniciarAutoplay()
  } catch (e) {
    if (e.name !== 'AbortError') estado.value = 'error'
  }
})

onBeforeUnmount(() => {
  controlador?.abort()
  clearInterval(temporizador)
  clearTimeout(reanudar)
})
</script>

<template>
  <div class="feed">
    <p v-if="estado === 'cargando'" class="mensaje" role="status">Cargando publicaciones…</p>

    <p v-else-if="estado === 'error'" class="mensaje">
      No pudimos cargar las publicaciones ahora.
      <a :href="PERFIL" target="_blank" rel="noopener">Míralas directamente en Instagram</a>.
    </p>

    <div
      v-else
      class="marco"
      @mouseenter="pausado = true"
      @mouseleave="pausado = false"
      @focusin="pausado = true"
      @focusout="pausado = false"
      @touchstart.passive="alTocar"
      @touchend.passive="alSoltar"
    >
      <button class="flecha izq" aria-label="Publicaciones anteriores" @click="anterior">‹</button>

      <ul ref="pista" class="pista">
        <li v-for="p in posts" :key="p.id" class="item">
          <a
            :href="p.enlace"
            target="_blank"
            rel="noopener"
            class="post"
            :aria-label="`Ver en Instagram: ${p.texto || 'publicación'}`"
          >
            <img :src="p.imagen" alt="" loading="lazy" referrerpolicy="no-referrer" />
            <span class="velo">Ver en Instagram</span>
          </a>
        </li>
      </ul>

      <button class="flecha der" aria-label="Publicaciones siguientes" @click="siguiente">›</button>
    </div>
  </div>
</template>

<style scoped>
/* Usa las variables de color definidas en HomeView (.home) */
.mensaje { text-align: center; color: var(--texto-suave); }
.mensaje a { color: var(--acento); }

.marco { position: relative; }

.pista {
  position: relative;
  display: flex;
  gap: 0.75rem;
  margin: 0;
  padding: 0;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  list-style: none;
  /* Oculta la barra de desplazamiento (el carrusel sigue siendo deslizable) */
  scrollbar-width: none;
  -ms-overflow-style: none;
}
.pista::-webkit-scrollbar { display: none; }

.item { flex: 0 0 70%; scroll-snap-align: start; }

.post {
  position: relative;
  display: block;
  overflow: hidden;
  aspect-ratio: 4 / 5;
  background: var(--fondo-alterno);
  border-radius: var(--radio);
}

.post img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: filter 0.3s ease, transform 0.3s ease;
}

/* Texto que aparece sobre la imagen difuminada */
.velo {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  padding: 1rem;
  text-align: center;
  font-weight: 700;
  font-size: 1.1rem;
  color: #fff;
  background: rgb(16 24 39 / 0.45);
  opacity: 0;
  transition: opacity 0.3s ease;
}

/* Hover (mouse) y foco (teclado). En celular no se usa: el toque abre el post directo */
@media (hover: hover) {
  .post:hover img { filter: blur(6px); transform: scale(1.06); }
  .post:hover .velo { opacity: 1; }
}
.post:focus-visible img { filter: blur(6px); transform: scale(1.06); }
.post:focus-visible .velo { opacity: 1; }
.post:focus-visible { outline: 3px solid var(--acento); outline-offset: 3px; }

.flecha { display: none; }

@media (min-width: 768px) {
  .item { flex-basis: 16rem; }

  .flecha {
    position: absolute;
    top: 45%;
    z-index: 1;
    display: grid;
    place-items: center;
    width: 2.5rem;
    height: 2.5rem;
    font-size: 1.5rem;
    line-height: 1;
    color: var(--texto);
    background: var(--fondo);
    border: 1px solid var(--borde);
    border-radius: 50%;
    cursor: pointer;
  }
  .flecha:hover { border-color: var(--acento); }
  .izq { left: -1.25rem; }
  .der { right: -1.25rem; }
}

@media (prefers-reduced-motion: reduce) {
  .post img, .velo { transition: none; }
  .post:hover img, .post:focus-visible img { transform: none; }
}
</style>