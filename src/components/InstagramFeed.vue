<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// Cambia esta dirección por la que te mostró `wrangler deploy`
const URL_FEED =
  import.meta.env.VITE_FEED_URL ||
  'https://kizuna-social-feed.diegosapbee.workers.dev/instagram'

const PERFIL = 'https://www.instagram.com/kizunafest.cl/'

const posts = ref([])
const estado = ref('cargando') // 'cargando' | 'listo' | 'error' | 'vacio'
const pista = ref(null)

const etiquetas = {
  VIDEO: 'Reel',
  CAROUSEL_ALBUM: 'Álbum',
  IMAGE: 'Foto',
}

const formatearFecha = (iso) =>
  new Date(iso).toLocaleDateString('es-CL', { day: 'numeric', month: 'short', year: 'numeric' })

let controlador = null

onMounted(async () => {
  controlador = new AbortController()
  try {
    const resp = await fetch(URL_FEED, { signal: controlador.signal })
    if (!resp.ok) throw new Error(`Estado ${resp.status}`)
    const datos = await resp.json()
    posts.value = datos.posts ?? []
    estado.value = posts.value.length ? 'listo' : 'vacio'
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

    <p v-else-if="estado === 'error' || estado === 'vacio'" class="mensaje">
      No pudimos cargar las publicaciones ahora.
      <a :href="PERFIL" target="_blank" rel="noopener">Míralas directamente en Instagram</a>.
    </p>

    <div v-else class="marco">
      <button class="flecha izq" aria-label="Publicaciones anteriores" @click="mover(-1)">‹</button>

      <ul ref="pista" class="pista">
        <li v-for="p in posts" :key="p.id" class="tarjeta">
          <a :href="p.enlace" target="_blank" rel="noopener" class="imagen">
            <img
              :src="p.imagen"
              :alt="p.texto || 'Publicación de Instagram'"
              loading="lazy"
              referrerpolicy="no-referrer"
            />
            <span class="tipo">{{ etiquetas[p.tipo] || 'Post' }}</span>
          </a>
          <div class="cuerpo">
            <time :datetime="p.fecha">{{ formatearFecha(p.fecha) }}</time>
            <p>{{ p.texto }}</p>
            <a :href="p.enlace" target="_blank" rel="noopener">Ver en Instagram</a>
          </div>
        </li>
      </ul>

      <button class="flecha der" aria-label="Publicaciones siguientes" @click="mover(1)">›</button>
    </div>

    <p v-if="estado === 'listo'" class="seguir">
      <a class="boton" :href="PERFIL" target="_blank" rel="noopener">Síguenos en Instagram</a>
    </p>
  </div>
</template>

<style scoped>
/* Usa las variables de color definidas en HomeView (.home) */
.mensaje { text-align: center; color: var(--texto-suave); }
.mensaje a { color: var(--acento); }

.marco { position: relative; }

.pista {
  display: flex;
  gap: 1rem;
  margin: 0;
  padding: 0 0 1rem;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  list-style: none;
}

.tarjeta {
  flex: 0 0 75%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  scroll-snap-align: start;
  background: var(--fondo-alterno);
  border: 1px solid var(--borde);
  border-radius: var(--radio);
  transition: border-color 0.2s;
}
.tarjeta:hover { border-color: var(--acento); }

.imagen { position: relative; display: block; }
.imagen img {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  display: block;
}

.tipo {
  position: absolute;
  top: 0.6rem;
  right: 0.6rem;
  padding: 0.15rem 0.6rem;
  font-size: 0.8rem;
  font-weight: 600;
  background: var(--fondo);
  border: 1px solid var(--borde);
  border-radius: 999px;
}

.cuerpo { display: grid; gap: 0.4rem; padding: 0.9rem; }
.cuerpo time { font-size: 0.85rem; color: var(--texto-suave); }
.cuerpo p {
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.cuerpo a { color: var(--acento); font-weight: 600; text-decoration: none; }
.cuerpo a:hover { text-decoration: underline; }

.flecha { display: none; }

.seguir { margin: 1.5rem 0 0; text-align: center; }
.boton {
  display: inline-block;
  padding: 0.85rem 2rem;
  border-radius: var(--radio);
  background: var(--acento);
  color: #0b1220;
  font-weight: 700;
  text-decoration: none;
}
.boton:hover { filter: brightness(1.1); }

@media (min-width: 768px) {
  .tarjeta { flex-basis: 18rem; }

  .flecha {
    position: absolute;
    top: 40%;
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
  .tarjeta { transition: none; }
}
</style>