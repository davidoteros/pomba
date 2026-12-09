<script setup>
// Enlace al código de Pomba en GitHub, con el mismo aspecto que el botón de tema
import Button from 'primevue/button'

const URL_REPO = 'https://github.com/davidoteros/pomba'
</script>

<template>
  <Button
    as="a"
    :href="URL_REPO"
    target="_blank"
    rel="noopener noreferrer"
    icon="pi pi-github"
    rounded
    text
    title="Código en GitHub"
    aria-label="Código de Pomba en GitHub (se abre en otra pestaña)"
    class="hover:bg-primary/10 dark:hover:bg-primary/20 transition-colors duration-300"
  />
</template>
