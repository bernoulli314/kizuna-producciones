<script setup>

import InstagramFeed from '../components/InstagramFeed.vue'

</script>

<template>
    <div>
        <header class="cabecera">
            <a href="inicio" class="logo" @click="cerrarMenu">
                <img src="/img/logo-kizuna.svg" alt="Logo KIZUNA Producciones" />
            </a>
        </header>

        <main class="main-content">
            <router-view/>
            
        </main>

        <footer class="footer">
            <p>KIZUNAFEST-KIZUNAFEST-KIZUNAFEST-KIZUNAFEST-KIZUNAFEST-KIZUNAFEST-KIZUNAFEST-KIZUNAFEST-KIZUNAFEST-KIZUNAFEST-KIZUNAFEST
            </p>
        </footer>
    </div>
</template>

<style scoped>

.cabecera {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 0.75rem 1rem;
  background: #101827;
}

.logo img {
  height: clamp(2.5rem, 8vw, 5rem);
  width: auto;
  display: block;
}

</style>