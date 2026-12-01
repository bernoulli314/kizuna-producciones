<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

/* ---------- Datos (edita aquí el contenido) ---------- */
const enlaces = [
  { texto: 'Inicio', href: 'inicio' },
  { texto: 'Nuestros eventos', href: '#eventos' },
  { texto: 'Próximas fechas', href: '#fechas' },
  { texto: 'Sobre nosotros', href: '#nosotros' },
  { texto: 'Contáctanos', href: '#contacto' },
]

const slides = [
  {
    titulo: '¿Feria Navideña? ¿Kizuna Feria Navideña?',
    texto:
      'Se vienen cositas (?)',
    imagen: '/img/slides/slide_proximamente.webp',
    imagenMovil: '/img/slides/slide_proximamente_movil.webp',
  },
  { titulo: 'Spooky Yokai 2026', texto: 'El Kizuna más aterrador volvió en su tercera SpoOOooKy versión', imagen: '/img/slides/slide_yokai.webp',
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

const fechas = [
  {
    nombre: 'Kizuna Spooky Yokai 2026',
    lugar: 'Parque Pedro de Valdivia, La Serena',
    fecha: '31 de octubre de 2026',
    flyer: '/img/eventos/yokai2026.webp',
    href: 'https://portaldisc.com/evento/spookyyokai2026',
  },
]

const equipo = [
  { nombre: 'Diego González', descripcion: 'Descripción breve del integrante.', foto: '/img/emojis/kizu_emoji1.webp' },
  { nombre: 'Javiera Barrera', descripcion: 'Descripción breve del integrante.', foto: '/img/emojis/kizu_emoji1.webp' },
  { nombre: 'Vicente Fernández', descripcion: 'Descripción breve del integrante.', foto: '/img/emojis/kizu_emoji1.webp' },
]

const redes = [
  { nombre: 'Instagram', href: 'https://www.instagram.com/kizunafest.cl/' },
  { nombre: 'TikTok', href: 'https://www.tiktok.com/@kizunafest.cl' },
  { nombre: 'YouTube', href: 'https://www.youtube.com/@KIZUNAFEST' },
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
            </div>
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

      <!-- PRÓXIMAS FECHAS -->
      <section id="fechas" class="seccion alterna">
        <h2>Próximas fechas</h2>
        <ul class="fechas">
          <li v-for="f in fechas" :key="f.nombre + f.fecha">
            <a :href="f.href" target="_blank" rel="noopener">
              <img :src="f.flyer" :alt="`Flyer de ${f.nombre}`" loading="lazy" />
              <h3>{{ f.nombre }}</h3>
              <p>{{ f.lugar }} · {{ f.fecha }}</p>
            </a>
          </li>
        </ul>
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

      <!-- CONTACTO -->
      <section id="contacto" class="seccion alterna contacto">
        <h2>Contáctanos</h2>
        <!-- Cambia el correo por el real. Más adelante puedes reemplazarlo por un formulario -->
        <a class="boton" href="mailto:contacto@ejemplo.cl">Enviar mensaje</a>
      </section>
    </main>

    <!-- PIE DE PÁGINA -->
    <footer class="pie">
      <img class="logo-pie" src="/img/logo-kizuna.svg" alt="Logo KIZUNA" />

      <div>
        <h3>Enlaces</h3>
        <a href="#inicio">Inicio</a>
        <a href="#eventos">Eventos</a>
        <a href="#fechas">Próximas fechas</a>
        <a href="#contacto">Contacto</a>
      </div>

      <div>
        <h3>Nuestras redes</h3>
        <a v-for="r in redes" :key="r.nombre" :href="r.href" target="_blank" rel="noopener">
          {{ r.nombre }}
        </a>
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

/* ---------- Cabecera (móvil primero) ---------- */
.cabecera {
  position: sticky;
  top: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.75rem 1rem;
  background: var(--fondo);
  border-bottom: 1px solid var(--borde);
}
.logo img { height: 2.5rem; width: auto; }

.burger {
  display: grid;
  gap: 5px;
  padding: 0.6rem;
  background: none;
  border: 1px solid var(--borde);
  border-radius: var(--radio);
  cursor: pointer;
}
.burger span { display: block; width: 1.4rem; height: 2px; background: var(--texto); }

.cabecera nav {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  flex-direction: column;
  background: var(--fondo);
  border-bottom: 1px solid var(--borde);
}
.cabecera nav.abierto { display: flex; }
.cabecera nav a {
  padding: 1rem;
  text-decoration: none;
  border-top: 1px solid var(--borde);
}
.cabecera nav a:hover { color: var(--acento); }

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
.fechas {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr));
  gap: 1.5rem;
}
.fechas a { text-decoration: none; }
.fechas img { width: 100%; border-radius: var(--radio); }
.fechas h3 { margin: 0.75rem 0 0.25rem; font-size: 1.2rem; }
.fechas p { margin: 0; color: var(--texto-suave); }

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
.pie h3 { margin: 0 0 0.5rem; font-size: 1rem; }
.pie div a {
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

@media (prefers-reduced-motion: reduce) {
  .slide { transition: none; }
}

@media (max-width: 767px) {
  .slide { background-image: var(--img-movil); }
}

</style>