
<template>
    <section class="card">
        <h2>1. Botón contador</h2>
            <button @click="incrementar">Hacer clic</button>
        <p>Has hecho clic {{ contador }} veces.</p>
    </section>
</template>

<script>
export default {
    data() {
        return {
        contador: 0
    }
},
    methods: {
        incrementar() {
            this.contador++
        }
    }
}
</script>

<style scoped>
.card { border: 1px solid #ddd; padding: 1rem; margin-bottom: 1rem; border-radius: 8px; }
</style>
