<script setup>
/* ---------- Datos (edita aquí) ---------- */

// Cada tarjeta: icono (imagen), título, descripción y enlace al formulario
const postulaciones = [
  {
    titulo: 'Tiendas',
    descripcion: 'Ofrece tus productos en el espacio de tiendas del evento.',
    icono: '/img/postulaciones/tiendas.svg',
    href: '#',
  },
  {
    titulo: 'Cosplayers',
    descripcion: 'Participa en concursos, pasarelas y actividades cosplay.',
    icono: '/img/postulaciones/cosplayers.svg',
    href: '#',
  },
  {
    titulo: 'Dance covers',
    descripcion: 'Sube al escenario con tu grupo de baile.',
    icono: '/img/postulaciones/dance-covers.svg',
    href: '#',
  },
  {
    titulo: 'Artistas e ilustradores',
    descripcion: 'Muestra y vende tu arte en la zona de artistas.',
    icono: '/img/postulaciones/artistas.svg',
    href: '#',
  },
  {
    titulo: 'Bandas y música',
    descripcion: 'Presenta tu banda o proyecto musical en vivo.',
    icono: '/img/postulaciones/bandas.svg',
    href: '#',
  },
  {
    titulo: 'Staff y voluntariado',
    descripcion: 'Sé parte del equipo que hace posible el evento.',
    icono: '/img/postulaciones/staff.svg',
    href: '#',
  },
]

// Datos de contacto: reemplaza los X por tu número real
const DM_INSTAGRAM = 'https://ig.me/m/kizunafest.cl'
const TELEFONO_TEXTO = '+56 9 XXXX XXXX' // como se ve en pantalla
const TELEFONO_WA = '569XXXXXXXX' // solo números, con código de país y sin +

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
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.cuadro {
  display: flex;
  flex-direction: column;
  align-items: center;
  height: 100%;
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
  .cuadros {
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }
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