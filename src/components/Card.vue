<template>
    <div class="card mb-5">
        <div class="card-header">
            {{titulo}}
        </div>
        <div class="card-body">
            <h5 class="card-title text-center">{{ciudad}}</h5>
            <p class="icono text-center">{{ icono }}</p>
            <p class="temp text-center">{{maxima}} / {{ minima }} &deg;C</p>
            <p class="estado text-center">{{ estado }}</p>
        </div>
        <div class="detalleCard">
            <div class="detalle">
                <span class="detalleEtiqueta">viento</span>
                <span class="detalleValor">{{ viento }} km/h</span>
            </div>
            <div class="detalle">
                <span class="detalleEtiqueta">PROB. LLUVIA</span>
                <span class="detalleValor">{{ lluvia }} %</span>
            </div>
        </div>
    </div>
</template>

<script setup>
defineProps({
        titulo: String,
        ciudad: String,
        maxima: Number,
        minima: Number,
        estado: String,
        icono: String,
        viento: String,
        lluvia: String,
    })

</script>

<style scoped>
</style>