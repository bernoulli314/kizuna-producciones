<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// Cambia esta dirección por la que te mostró `wrangler deploy`
const URL_FEED =
  import.meta.env.VITE_FEED_URL ||
  'https://kizuna-social-feed.diegosapbee.workers.dev/instagram'

const PERFIL = 'https://www.instagram.com/kizunafest.cl/'

const posts = ref([])
const estado = ref('cargando') // 'cargando' | 'listo' | 'error'
const pista = ref(null)

let controlador = null

onMounted(async () => {
  controlador = new AbortController()
  try {
    const resp = await fetch(URL_FEED, { signal: controlador.signal })
    if (!resp.ok) throw new Error(`Estado ${resp.status}`)
    const datos = await resp.json()
    posts.value = datos.posts ?? []
    estado.value = posts.value.length ? 'listo' : 'error'
  } catch (e) {
    if (e.name !== 'AbortError') estado.value = 'error'
  }
})

onBeforeUnmount(() => controlador?.abort())

// Flechas (solo visibles en pantallas grandes)
const mover = (direccion) => {
  const pasos = pista.value?.clientWidth * 0.8 || 300
  pista.value?.scrollBy({ left: direccion * pasos, behavior: 'smooth' })
}
</script>

<template>
  <div class="feed">
    <p v-if="estado === 'cargando'" class="mensaje" role="status">Cargando publicaciones…</p>

    <p v-else-if="estado === 'error'" class="mensaje">
      No pudimos cargar las publicaciones ahora.
      <a :href="PERFIL" target="_blank" rel="noopener">Míralas directamente en Instagram</a>.
    </p>

    <div v-else class="marco">
      <button class="flecha izq" aria-label="Publicaciones anteriores" @click="mover(-1)">‹</button>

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

      <button class="flecha der" aria-label="Publicaciones siguientes" @click="mover(1)">›</button>
    </div>
  </div>
</template>

<style scoped>
/* Usa las variables de color definidas en HomeView (.home) */
.mensaje { text-align: center; color: var(--texto-suave); }
.mensaje a { color: var(--acento); }

.marco { position: relative; }

.pista {
  display: flex;
  gap: 0.75rem;
  margin: 0;
  padding: 0 0 0.5rem;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  list-style: none;
}

.item { flex: 0 0 70%; scroll-snap-align: start; }

.post {
  position: relative;
  display: block;
  overflow: hidden;
  aspect-ratio: 1;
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