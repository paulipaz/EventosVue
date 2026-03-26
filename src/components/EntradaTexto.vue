

<template>
  <section class="card">
    <h2>2. Entrada de texto reactiva</h2>
    <input 
      type="text" 
      @input="actualizarTexto" 
      placeholder="Escribe algo..."
    >
    <p>Resultado: <strong>{{ mensaje }}</strong></p>
  </section>
</template>

<script>
export default {
  data() {
    return {
      mensaje: ''
    }
  },
  methods: {
    actualizarTexto(event) {
      this.mensaje = event.target.value
    }
  }
}
</script>

<style scoped>
.card { border: 1px solid #ddd; padding: 1rem; margin-bottom: 1rem; border-radius: 8px; }
</style>
