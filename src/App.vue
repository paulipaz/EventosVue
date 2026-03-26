

<template>
  <main class="container">
    <h1>Trabajo Práctico – AE4</h1>
    
    <BotonContador />

    <EntradaTexto />

    <FormularioUsuario />
  </main>
</template>

<script setup>
import BotonContador from './components/BotonContador.vue'
import EntradaTexto from './components/EntradaTexto.vue'
import FormularioUsuario from './components/FormularioUsuario.vue'
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: sans-serif;
}
</style>
