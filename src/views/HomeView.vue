<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import InstagramFeed from '../components/InstagramFeed.vue'
import { redes } from '../data/redes'

import Postulaciones from '../components/Postulaciones.vue'

/* ---------- Datos (edita aquí el contenido) ---------- */
const enlaces = [
  { texto: 'Inicio', href: 'inicio' },
  { texto: 'Próximos Eventos', href: '#fechas' },
  { texto: 'Links y Postulaciones', href: '#postulaciones' },
  { texto: 'Sobre nosotros', href: '#nosotros' },
  { texto: 'Nuestros eventos', href: '#eventos' },
  { texto: 'Contáctanos', href: '#contacto' },
]

const slides = [
  {
    titulo: 'NOELIA LESTANI LLEGA A KIZUNA SHOWTIME',
    texto: '¡La voz de Pomni de Digital Circus llega por primera vez a La Serena el domingo 24 de Enero! Entradas a través de PortalDisc.',
    imagen: '/img/slides/slide_lestani.webp',
    imagenMovil: '/img/slides/slide_lestani_movil.webp',
    enlace: 'https://portaldisc.com/evento/kizunashowtime2027',
    textoEnlace: 'Comprar entradas'
  },
  {
    titulo: 'KIZUNA SHOWTIME: PREVENTA 1 ACTIVA',
    texto: '¡Ya están disponibles las entradas para Kizuna Showtime 2027! No te quedes fuera del EVENTO DEL VERANO. Entradas a través de PortalDisc.',
    imagen: '/img/slides/slide_showtime.webp',
    imagenMovil: '/img/slides/slide_showtime_movil.webp',
    enlace: 'https://portaldisc.com/evento/kizunashowtime2027',
    textoEnlace: 'Comprar entradas'
  },
  {
    titulo: 'FRIKIFERIA NAVIDEÑA 2026',
    texto: 'La feria más friki de la región llega con todo para celebrar la navidad',
    imagen: '/img/slides/slide_frikiferia.webp',
    imagenMovil: '/img/slides/slide_frikiferia_movil.webp',
  },
  { titulo: 'Spooky Yokai 2026',
    texto: 'El Kizuna más aterrador volvió en su tercera SpoOOooKy versión', 
    imagen: '/img/slides/slide_yokai.webp',
    imagenMovil: '/img/slides/slide_yokai_movil.webp',
   },
  { titulo: 'KizunaFonda 2026', texto: 'Tikitikitiii, volvimos con el evento más geek de fiestas patrias, esta vez en Parque Pedro de Valdivia', imagen: '/img/slides/slide_fonda.webp', imagenMovil: '/img/slides/slide_fonda_movil.webp' },
  { titulo: 'Paseo Artsuki vuelve muy pronto', texto: 'Artistas, ilustradores y creatividad.', imagen: '/img/slides/slide_artsuki.webp', imagenMovil: '/img/slides/slide_artsuki_movil.webp' },
]

const eventos = [
  { nombre: 'Kizuna Fest', logo: '/img/logo-kizuna.svg', href: 'https://www.instagram.com/kizunafest.cl/' },
  { nombre: 'Koreanity', logo: '/img/koreanity.svg', href: 'https://www.instagram.com/koreanity.cl/' },
  { nombre: 'Artsuki', logo: '/img/logo-artsuki.svg', href: 'https://www.instagram.com/artsuki.cl/' },
  { nombre: 'Rewindverso', logo: '/img/rewindverso.svg', href: 'https://www.instagram.com/rewindverso.cl/' },
  { nombre: 'R4', logo: '/img/r4.svg', href: 'https://www.instagram.com/r4rock.cl/' },
]

const esExterno = (url) => /^https?:\/\//.test(url)

const fechas = [
  {
    nombre: 'KizunaFest: SHOWTIME',
    lugar: 'Parque Pedro de Valdivia, La Serena',
    fecha: '2027-01-24',
    hora: '12:00',
    precio: 'Desde $5.000',
    estado: 'disponible',
    flyer: '/img/eventos/showtime2027.webp',
    href: 'https://portaldisc.com/evento/kizunashowtime2027',
  },
  // Ejemplos para que veas los distintos estados: reemplázalos por tus eventos reales
  {
    nombre: 'FRIKIFERIA NAVIDEÑA 2026',
    lugar: 'Plaza Gabriela Mistral, La Serena',
    fecha: '2026-12-19',
    hora: '15:00',
    precio: 'ENTRADA LIBERADA',
    estado: 'gratis',
    flyer: '/img/eventos/kizuna_navidad_2026.webp',
    href: 'https://www.instagram.com/p/Dg8U44Lt2xZ/',
  },
]

const etiquetas = {
  disponible: 'Entradas disponibles',
  agotado: 'Agotado',
  proximamente: 'Próximamente',
  gratis: 'Entrada liberada',
}

// Convierte 'AAAA-MM-DD' a fecha local (evita desfases por zona horaria)
const aFecha = (iso) => {
  const [a, m, d] = iso.split('-').map(Number)
  return new Date(a, m - 1, d)
}

// Oculta eventos pasados, ordena por fecha y prepara los textos
const fechasVisibles = computed(() => {
  const hoy = new Date()
  hoy.setHours(0, 0, 0, 0)

  return fechas
    .map((f) => ({ ...f, _f: aFecha(f.fecha) }))
    .filter((f) => f._f >= hoy)
    .sort((a, b) => a._f - b._f)
    .map((f) => ({
      ...f,
      dia: f._f.getDate(),
      mes: f._f.toLocaleDateString('es-CL', { month: 'short' }).replace('.', ''),
      fechaLarga: f._f.toLocaleDateString('es-CL', {
        weekday: 'long',
        day: 'numeric',
        month: 'long',
        year: 'numeric',
      }),
    }))
})

const equipo = [
  { nombre: 'Diego González', descripcion: 'Descripción breve del integrante.', foto: '/img/emojis/kizu_emoji1.webp' },
  { nombre: 'Javiera Barrera', descripcion: 'Descripción breve del integrante.', foto: '/img/emojis/kizu_emoji1.webp' },
  { nombre: 'Vicente Fernández', descripcion: 'Descripción breve del integrante.', foto: '/img/emojis/kizu_emoji1.webp' },
]

const anio = new Date().getFullYear()

/* ---------- Menú móvil ---------- */
const menuAbierto = ref(false)
const cerrarMenu = () => (menuAbierto.value = false)

/* ---------- Carrusel ---------- */
const actual = ref(0)
const pausado = ref(false)
let temporizador = null

const irA = (i) => (actual.value = i)
const siguiente = () => (actual.value = (actual.value + 1) % slides.length)

const anterior = () =>
  (actual.value = (actual.value - 1 + slides.length) % slides.length)

/* ---------- Gestos: dedo en celular ---------- */
let inicioX = 0
let inicioY = 0

const alTocar = (e) => {
  inicioX = e.touches[0].clientX
  inicioY = e.touches[0].clientY
}

const alSoltar = (e) => {
  const dx = e.changedTouches[0].clientX - inicioX
  const dy = e.changedTouches[0].clientY - inicioY

  // Solo cuenta si el movimiento fue más horizontal que vertical y suficientemente largo
  if (Math.abs(dx) < 50 || Math.abs(dx) < Math.abs(dy)) return
  dx < 0 ? siguiente() : anterior()
}

/* ---------- Gestos: trackpad ---------- */
let bloqueado = false

const alDeslizarTrackpad = (e) => {
  // Si el gesto es más vertical, dejamos que la página haga scroll normal
  if (Math.abs(e.deltaX) < Math.abs(e.deltaY) || Math.abs(e.deltaX) < 10) return

  e.preventDefault() // evita que el navegador interprete el gesto como "atrás/adelante"
  if (bloqueado) return

  e.deltaX > 0 ? siguiente() : anterior()

  // El trackpad envía muchos eventos por un solo gesto: pausamos un momento
  bloqueado = true
  setTimeout(() => (bloqueado = false), 600)
}

onMounted(() => {
  const reducirMovimiento = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (!reducirMovimiento) {
    temporizador = setInterval(() => {
      if (!pausado.value) siguiente()
    }, 6000)
  }
})

onBeforeUnmount(() => clearInterval(temporizador))
</script>

<template>
  <div class="home">
    <!-- ENCABEZADO -->
    <header class="cabecera">
      <button
        class="burger"
        :aria-expanded="menuAbierto"
        aria-controls="menu-principal"
        aria-label="Abrir menú"
        @click="menuAbierto = !menuAbierto"
      >
        <span></span><span></span><span></span>
      </button>

      <a href="#inicio" class="logo" @click="cerrarMenu">
        <img src="/img/logo-kizuna.svg" alt="Logo KIZUNA Producciones" />
      </a>

      <nav id="menu-principal" :class="{ abierto: menuAbierto }" aria-label="Principal">
        <a v-for="e in enlaces" :key="e.href" :href="e.href" @click="cerrarMenu">{{ e.texto }}</a>
      </nav>
    </header>

    <main>
      <!-- INICIO: carrusel -->
      <section
        id="inicio"
        class="hero"
        aria-roledescription="carrusel"
        @mouseenter="pausado = true"
        @mouseleave="pausado = false"
        @focusin="pausado = true"
        @focusout="pausado = false"
        @touchstart.passive="alTocar"
        @touchend.passive="alSoltar"
        @wheel="alDeslizarTrackpad"
      >
        <article
            v-for="(s, i) in slides"
            :key="s.titulo"
            class="slide"
            :class="{ activa: i === actual }"
            :style="{
              '--img': s.imagen ? `url(${s.imagen})` : 'none',
              '--img-movil': s.imagenMovil ? `url(${s.imagenMovil})` : (s.imagen ? `url(${s.imagen})` : 'none'),
              '--pos': s.posicion || 'center',
            }"
            :aria-hidden="i !== actual"
            >
            <div class="slide-texto">
                <h1 v-if="i === 0">{{ s.titulo }}</h1>
                <h2 v-else class="titulo-slide">{{ s.titulo }}</h2>
                <p>{{ s.texto }}</p>
                <span v-if="s.enlace" class="slide-boton" aria-hidden="true">
                  {{ s.textoEnlace || 'Ver más' }} →
                </span>
            </div>
            <a
              v-if="s.enlace"
              class="slide-enlace"
              :href="s.enlace"
              :target="esExterno(s.enlace) ? '_blank' : null"
              :rel="esExterno(s.enlace) ? 'noopener' : null"
              :aria-label="`${s.titulo}: ${s.textoEnlace || 'ver más'}`"
            ></a>
        </article>

        <div class="puntos" role="tablist" aria-label="Seleccionar diapositiva">
          <button
            v-for="(s, i) in slides"
            :key="s.titulo"
            role="tab"
            :aria-selected="i === actual"
            :aria-label="`Ir a: ${s.titulo}`"
            :class="{ activo: i === actual }"
            @click="irA(i)"
          ></button>
        </div>
      </section>

      <!-- PRÓXIMAS FECHAS -->
      <section id="fechas" class="seccion alterna">
        <h2>Próximos eventos</h2>

        <p v-if="!fechasVisibles.length" class="vacio">
          Aún no hay fechas confirmadas. Síguenos en redes para enterarte primero.
        </p>

        <ul v-else class="fechas">
          <li
            v-for="(f, i) in fechasVisibles"
            :key="f.nombre + f.fecha"
            class="tarjeta"
            :class="{ destacada: i === 0, agotada: f.estado === 'agotado' }"
          >
            <div class="flyer">
              <img :src="f.flyer" :alt="`Flyer de ${f.nombre}`" loading="lazy" />
              <time class="calendario" :datetime="f.fecha">
                <strong>{{ f.dia }}</strong>
                <span>{{ f.mes }}</span>
              </time>
            </div>

            <div class="info">
              <span class="estado" :class="f.estado">{{ etiquetas[f.estado] }}</span>
              <h3>{{ f.nombre }}</h3>
              <p class="fecha-larga">{{ f.fechaLarga }}, {{ f.hora }} h</p>
              <p>{{ f.lugar }}</p>
              <p>{{ f.precio }}</p>
              <a
                v-if="f.estado === 'disponible'"
                class="boton"
                :href="f.href"
                target="_blank"
                rel="noopener"
              >
                Comprar entradas
              </a>
            </div>
          </li>
        </ul>
      </section>

      <!-- INSTAGRAM FEED -->
      <section id="instagram" class="seccion">
        <h2>
          Síguenos en Instagram
          @<a
            href="https://www.instagram.com/kizunafest.cl/"
            target="_blank"
            rel="noopener"
          >kizunafest.cl</a>
        </h2>
        <InstagramFeed />
      </section>

      <!-- POSTULACIONES -->
      <section id="postulaciones" class="seccion alterna">
        <h2>Links y Postulaciones</h2>
        <Postulaciones />
      </section>

      <!-- SOBRE NOSOTROS -->
      <section id="nosotros" class="seccion">
        <h2>Sobre nosotros</h2>
        <ul class="equipo">
          <li v-for="(m, i) in equipo" :key="i">
            <img :src="m.foto" :alt="`Foto de ${m.nombre}`" loading="lazy" />
            <h3>{{ m.nombre }}</h3>
            <p>{{ m.descripcion }}</p>
          </li>
        </ul>
      </section>

      <!-- NUESTROS EVENTOS -->
      <section id="eventos" class="seccion">
        <h2>Nuestros eventos</h2>
        <ul class="eventos">
          <li v-for="ev in eventos" :key="ev.nombre">
            <a :href="ev.href" :aria-label="ev.nombre">
              <img :src="ev.logo" :alt="`Logo ${ev.nombre}`" loading="lazy" />
            </a>
          </li>
        </ul>
      </section>

      <!-- CONTACTO -->
      <section id="contacto" class="seccion alterna contacto">
        <h2>Contáctanos</h2>
        <!-- Cambia el correo por el real. Más adelante puedes reemplazarlo por un formulario -->
        <a class="boton" href="mailto:contacto@ejemplo.cl">Enviar mensaje</a>
      </section>
    </main>

    <!-- PIE DE PÁGINA -->
    <footer class="pie">

      <div>
        <h3>Síguenos en:</h3>
        <div class="iconos">
          <a
            v-for="r in redes"
            :key="r.nombre"
            :href="r.href"
            target="_blank"
            rel="noopener"
            :aria-label="r.nombre"
            :title="r.nombre"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true" focusable="false">
              <path :d="r.icono" />
            </svg>
          </a>
        </div>
      </div>

      <p class="copy">© {{ anio }} KIZUNA Producciones. Todos los derechos reservados.</p>
    </footer>
  </div>
</template>

<style scoped>
/* Colores y medidas en un solo lugar: cámbialos a tu gusto */
.home {
  --fondo: #101827;
  --fondo-alterno: #172136;
  --texto: #eef2f8;
  --texto-suave: #b4c0d4;
  --acento: #7fd6f0;
  --borde: #2a3750;
  --radio: 10px;
  --ancho: 72rem;

  background: var(--fondo);
  color: var(--texto);
  font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  line-height: 1.6;
  min-height: 100vh;
}

a { color: inherit; }
img { max-width: 100%; height: auto; display: block; }
ul { list-style: none; margin: 0; padding: 0; }

:focus-visible { outline: 3px solid var(--acento); outline-offset: 3px; }

/* ---------- Cabecera: celular ---------- */
.cabecera {
  position: sticky;
  top: 0;
  z-index: 10;
  display: grid;
  grid-template-columns: 1fr auto 1fr; /* botón | logo | espacio vacío */
  align-items: center;
  padding: 0.75rem 1rem;
  background: var(--fondo-header, var(--fondo));
  border-bottom: 1px solid var(--borde);
}

.burger {
  grid-column: 1;
  justify-self: start;
  display: grid;
  gap: 5px;
  padding: 0.6rem;
  background: none;
  border: 1px solid var(--borde);
  border-radius: var(--radio);
  cursor: pointer;
}
.burger span { display: block; width: 1.4rem; height: 2px; background: var(--texto); }

.logo { grid-column: 2; }
.logo img {
  display: block;
  height: clamp(2.5rem, 8vw, 4rem);
  width: auto;
}

.cabecera nav {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  flex-direction: column;
  background: var(--fondo-header, var(--fondo));
  border-bottom: 1px solid var(--borde);
}
.cabecera nav.abierto { display: flex; }
.cabecera nav a {
  padding: 1rem;
  text-decoration: none;
  border-top: 1px solid var(--borde);
}
.cabecera nav a:hover { color: var(--acento); }

/* ---------- Cabecera: escritorio ---------- */
@media (min-width: 768px) {
  .cabecera {
    display: flex;
    justify-content: flex-start;
    gap: 2rem;
    padding: 0.75rem 2rem;
  }

  .burger { display: none; }
  .logo { grid-column: auto; }

  .cabecera nav {
    display: flex;
    position: static;
    flex-direction: row;
    gap: 1.5rem;
    background: none;
    border: 0;
  }
  .cabecera nav a { padding: 0.5rem 0; border: 0; }
}

/* ---------- Carrusel ---------- */
.hero {
  position: relative;
  min-height: 70vh;
  overflow: hidden;
  background: var(--fondo-alterno);
  touch-action: pan-y;
  overscroll-behavior-x: contain;
}

.slide {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: flex-end;     /* texto abajo */
  justify-content: flex-start; /* texto a la izquierda */
  padding: 2rem 1.25rem 4rem;
  background-color: var(--fondo-alterno);
  background-size: cover;
  background-position: center;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.5s ease, visibility 0.5s;
  background-image: var(--img);
  background-position: var(--pos);
}
.slide.activa { opacity: 1; visibility: visible; }

/* Degradado de abajo hacia arriba */
.slide::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgb(16 24 39 / 0.95) 0%,
    rgb(16 24 39 / 0.6) 35%,
    rgb(16 24 39 / 0) 70%
  );
}

.slide-texto {
  position: relative; /* queda por encima del degradado */
  max-width: 40rem;
  text-align: left;
}

.slide h1,
.titulo-slide {
  margin: 0 0 0.75rem;
  font-size: clamp(2rem, 7vw, 3.75rem);
  line-height: 1.1;
}
.slide p { margin: 0; color: var(--texto); font-size: 1.1rem; }

/* Los puntos pasan a la derecha para no chocar con el texto */
.puntos {
  position: absolute;
  z-index: 1;
  bottom: 1.25rem;
  right: 1.25rem;
  display: flex;
  gap: 0.75rem;
}

/* ---------- Secciones ---------- */
.seccion {
  padding: 3.5rem 1.25rem;
  max-width: var(--ancho);
  margin: 0 auto;
}
.seccion.alterna {
  max-width: none;
  background: var(--fondo-alterno);
}
.seccion.alterna > * { max-width: var(--ancho); margin-left: auto; margin-right: auto; }
.seccion h2 {
  margin: 0 0 2rem;
  font-size: clamp(1.5rem, 4vw, 2.25rem);
  text-align: center;
}

/* Eventos */
.eventos {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}
.eventos a {
  display: grid;
  place-items: center;
  height: 100%;
  padding: 1.25rem;
  border: 1px solid var(--borde);
  border-radius: var(--radio);
  transition: border-color 0.2s;
}
.eventos a:hover { border-color: var(--acento); }
.eventos img { max-height: 5rem; width: auto; }

/* Fechas */
/* ---------- Próximas fechas ---------- */
.vacio { text-align: center; color: var(--texto-suave); }

/* Celular: carrusel horizontal con scroll */
.fechas {
  display: flex;
  gap: 1rem;
  overflow-x: auto;
  padding-bottom: 1rem;
  scroll-snap-type: x mandatory;
}

.tarjeta {
  flex: 0 0 78%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  scroll-snap-align: start;
  background: var(--fondo);
  border: 1px solid var(--borde);
  border-radius: var(--radio);
  box-shadow: 0 6px 18px rgb(0 0 0 / 0.25);
  transition: border-color 0.2s, transform 0.2s;
}
.tarjeta:hover { border-color: var(--acento); transform: translateY(-3px); }

.flyer { position: relative; }
.flyer img { width: 100%; aspect-ratio: 4 / 5; object-fit: cover; }
.agotada .flyer img { filter: grayscale(1) brightness(0.7); }

/* Fecha con diseño de calendario */
.calendario {
  position: absolute;
  top: 0.75rem;
  left: 0.75rem;
  display: grid;
  justify-items: center;
  min-width: 3.25rem;
  padding: 0.4rem 0.5rem;
  line-height: 1.1;
  text-align: center;
  background: var(--fondo);
  border: 1px solid var(--borde);
  border-top: 4px solid var(--acento);
  border-radius: 8px;
}
.calendario strong { font-size: 1.4rem; }
.calendario span { font-size: 0.8rem; color: var(--texto-suave); text-transform: capitalize; }

.info { display: grid; gap: 0.35rem; align-content: start; padding: 1rem; }
.info h3 { margin: 0; font-size: 1.2rem; }
.info p { margin: 0; color: var(--texto-suave); }
.fecha-larga::first-letter { text-transform: uppercase; }
.info .boton { justify-self: start; margin-top: 0.5rem; }

/* Etiqueta de estado */
.estado {
  justify-self: start;
  padding: 0.15rem 0.65rem;
  font-size: 0.85rem;
  font-weight: 600;
  border: 1px solid currentColor;
  border-radius: 999px;
}
.estado.disponible { color: #6ee7a8; }
.estado.agotado { color: #ff8a8a; }
.estado.proximamente { color: var(--acento); }

/* Tablet y escritorio: cuadrícula con el próximo evento destacado */
@media (min-width: 768px) {
  .fechas {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
    gap: 1.5rem;
    overflow: visible;
  }
  .tarjeta { flex: none; }

  .tarjeta.destacada { grid-column: 1 / -1; flex-direction: row; }
  .tarjeta.destacada .flyer { flex: 0 0 min(24rem, 40%); }
  .tarjeta.destacada .info { align-content: center; padding: 2rem; }
  .tarjeta.destacada h3 { font-size: clamp(1.6rem, 3vw, 2.25rem); }
}

@media (prefers-reduced-motion: reduce) {
  .tarjeta { transition: none; }
  .tarjeta:hover { transform: none; }
}

/* Equipo */
.equipo {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr));
  gap: 2rem;
  text-align: center;
}
.equipo img {
  width: 9rem;
  height: 9rem;
  margin: 0 auto 1rem;
  border-radius: 50%;
  object-fit: cover;
}
.equipo h3 { margin: 0 0 0.25rem; }
.equipo p { margin: 0; color: var(--texto-suave); }

/* Contacto */
.contacto { text-align: center; }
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

/* ---------- Pie ---------- */
.pie {
  display: grid;
  gap: 2rem;
  padding: 2.5rem 1.25rem 1.5rem;
  border-top: 1px solid var(--borde);
}
.logo-pie { height: 3rem; width: auto; }
.pie h3 { text-align: center; margin: 0 0 0.5rem; font-size: 1rem; }
.pie div a {
  text-align: center;
  display: block;
  padding: 0.25rem 0;
  color: var(--texto-suave);
  text-decoration: none;
}
.pie div a:hover { color: var(--acento); }
.copy { margin: 0; color: var(--texto-suave); font-size: 0.9rem; }

/* ---------- Tablet y escritorio ---------- */
@media (min-width: 768px) {
  .hero { min-height: 80vh; }
  .slide { padding: 3rem 2rem 4.5rem; }
  .puntos { right: 2rem; }
  .burger { display: none; }

  .cabecera { padding: 0.75rem 2rem; }
  .cabecera nav {
    display: flex;
    position: static;
    flex-direction: row;
    gap: 1.5rem;
    border: 0;
    background: none;
  }
  .cabecera nav a { padding: 0.5rem 0; border: 0; }

  .eventos { grid-template-columns: repeat(5, 1fr); }
  .pie { grid-template-columns: 1.5fr 1fr 1fr; align-items: start; padding: 3rem 2rem 1.5rem; }
  .copy { grid-column: 1 / -1; }
}

.iconos {
  display: flex;
  gap: 0.75rem;
}
.pie .iconos a {
  display: grid;
  place-items: center;
  width: 2.75rem;
  height: 2.75rem;
  padding: 0;
  color: var(--texto-suave);
  border: 1px solid var(--borde);
  border-radius: 50%;
  transition: color 0.2s, border-color 0.2s;
}
.pie .iconos a:hover {
  color: var(--acento);
  border-color: var(--acento);
}
.iconos svg {
  width: 1.4rem;
  height: 1.4rem;
  fill: currentColor;
}

@media (prefers-reduced-motion: reduce) {
  .slide { transition: none; }
}

@media (max-width: 767px) {
  .slide { background-image: var(--img-movil); }
}

/* Enlace invisible que cubre toda la diapositiva */
.slide-enlace {
  position: absolute;
  inset: 0;
  z-index: 1;
}
.slide-enlace:focus-visible {
  outline: 3px solid var(--acento);
  outline-offset: -6px;
}

/* Los puntos deben quedar por encima del enlace para poder pulsarlos */
.puntos { z-index: 2; }

.slide-boton {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.7rem 1.5rem;
  font-weight: 700;
  color: #0b1220;
  background: var(--acento);
  border-radius: var(--radio);
  transition: filter 0.2s, transform 0.2s;
}

/* El botón reacciona cuando el mouse está sobre cualquier parte de la diapositiva */
.slide:hover .slide-boton {
  filter: brightness(1.1);
  transform: translateX(3px);
}

@media (prefers-reduced-motion: reduce) {
  .slide-boton { transition: none; }
  .slide:hover .slide-boton { transform: none; }
}

</style>