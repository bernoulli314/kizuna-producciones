<script setup>
/* ---------- Datos (edita aquí) ---------- */

// Cada tarjeta: icono (imagen), título, descripción y enlace al formulario
const postulaciones = [
  {
    titulo: 'Emprendimientos Kizuna SHOWTIME',
    descripcion: 'Ofrece tus productos en el evento del verano.',
    icono: '/img/postulaciones/tiendas.svg',
    href: 'https://forms.gle/26XasRt1JE6Xc2B98',
  },
  {
    titulo: 'Competencia cosplay Kizuna SHOWTIME',
    descripcion: 'Inscripciones abiertas para la competencia de cosplay y pasarela libre sin competencia.',
    icono: '/img/postulaciones/cosplayers.svg',
    href: 'https://forms.gle/BHdnrP4z2tj2BwMHA',
  },
  {
    titulo: 'Postulaciones Dance Covers Kizuna SHOWTIME',
    descripcion: 'Inscripciones abiertas para las presentaciones de Dance Covers.',
    icono: '/img/postulaciones/dance-covers.svg',
    href: 'https://forms.gle/4VK7w3rHTkSgpqjz9',
  }
]

// Datos de contacto: reemplaza los X por tu número real
const DM_INSTAGRAM = 'https://ig.me/m/kizunafest.cl'
const TELEFONO_TEXTO = '+56 9 2765 0539' // como se ve en pantalla
const TELEFONO_WA = '56927650539' // solo números, con código de país y sin +

// Los enlaces a otros sitios abren en pestaña nueva; los internos (#...) no
const esExterno = (url) => /^https?:\/\//.test(url)
</script>

<template>
  <div class="postulaciones">
    <ul class="cuadros">
      <li v-for="p in postulaciones" :key="p.titulo">
        <a
          class="cuadro"
          :href="p.href"
          :target="esExterno(p.href) ? '_blank' : null"
          :rel="esExterno(p.href) ? 'noopener' : null"
        >
          <img :src="p.icono" alt="" loading="lazy" />
          <h3>{{ p.titulo }}</h3>
          <p>{{ p.descripcion }}</p>
        </a>
      </li>
    </ul>

    <span></span><span></span><span></span>

    <p class="contacto-info">
      Para más información, escríbenos al
      <a :href="DM_INSTAGRAM" target="_blank" rel="noopener">DM en Instagram</a>
      o a través de WhatsApp al
      <a :href="`https://wa.me/${TELEFONO_WA}`" target="_blank" rel="noopener">{{ TELEFONO_TEXTO }}</a>.
    </p>
  </div>
</template>

<style scoped>
/* Usa las variables de color definidas en HomeView (.home) */
.cuadros {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

/* Celda: 2 por fila en celular */
.cuadros li {
  display: flex;
  flex: 0 1 calc(50% - 0.5rem);
}

.cuadro {
  box-sizing: border-box;
  flex: 1; /* ocupa todo el alto de su celda, sin usar height */
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1.5rem 1rem;
  text-align: center;
  text-decoration: none;
  color: var(--texto);
  background: var(--fondo);
  border: 1px solid var(--borde);
  border-radius: var(--radio);
  transition: transform 0.25s ease, background-color 0.25s ease,
    border-color 0.25s ease, box-shadow 0.25s ease;
}

.cuadro img {
  width: 4rem;
  height: 4rem;
  margin-bottom: 1rem;
}

.cuadro h3 {
  margin: 0 0 0.5rem;
  font-size: 1.1rem;
  transition: color 0.25s ease;
}

.cuadro p {
  margin: 0;
  font-size: 0.95rem;
  color: var(--texto-suave);
}

/* Se levanta y cambia de color al pasar el cursor o al enfocarlo con teclado */
.cuadro:hover,
.cuadro:focus-visible {
  transform: translateY(-6px);
  background: rgb(127 214 240 / 0.12);
  border-color: var(--acento);
  box-shadow: 0 12px 24px rgb(0 0 0 / 0.35);
}
.cuadro:hover h3,
.cuadro:focus-visible h3 {
  color: var(--acento);
}
.cuadro:focus-visible {
  outline: 3px solid var(--acento);
  outline-offset: 3px;
}

/* Texto inferior */
.contacto-info {
  max-width: 40rem;
  margin: 2rem auto 0;
  text-align: center;
  color: var(--texto-suave);
}
.contacto-info a {
  color: var(--acento);
  font-weight: 600;
  text-decoration: none;
}
.contacto-info a:hover {
  text-decoration: underline;
}

@media (min-width: 768px) {
  .cuadros { gap: 1.5rem; }
  .cuadros li { flex-basis: calc((100% - 3rem) / 3); }
  .cuadro { padding: 2rem 1.5rem; }
  .cuadro img { width: 5rem; height: 5rem; }
}

@media (prefers-reduced-motion: reduce) {
  .cuadro,
  .cuadro h3 { transition: none; }
  .cuadro:hover,
  .cuadro:focus-visible { transform: none; }
}
</style>