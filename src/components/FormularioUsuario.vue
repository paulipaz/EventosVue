

<template>
  <section class="card">
    <h2>3. Formulario</h2>
    <form @submit.prevent="procesarFormulario">
      <input v-model="nombre" placeholder="Tu nombre" required>
      <button type="submit">Enviar</button>
    </form>
    <p v-if="mensajeFinal" class="exito">{{ mensajeFinal }}</p>
  </section>
</template>

<script>
export default {
  data() {
    return {
      nombre: '',
      mensajeFinal: ''
    }
  },
  methods: {
    procesarFormulario() {
      if (this.nombre.trim()) {
        this.mensajeFinal = `Formulario enviado por ${this.nombre}`
      }
    }
  }
}
</script>

<style scoped>
.card { border: 1px solid #ddd; padding: 1rem; margin-bottom: 1rem; border-radius: 8px; }
.exito { color: #2e7d32; font-weight: bold; margin-top: 10px; }
</style>
