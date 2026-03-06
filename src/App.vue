<template>
    <AppNav/>
    <header class="container text-center my-5">
        <h1>Nubix App</h1>
    </header>
    <buscarCiudades
        :ciudades="ciudades"
        @seleccionar="cargarClima"
    />
    <div v-if="clima" class="container my-5">
        <div class="row justify-content-center">
            <div class="col-5">
                <Card
                    titulo="Hoy"
                    :ciudad="clima.ciudad"
                    :maxima="clima.maximaHoy"
                    :minima="clima.minimaHoy"
                    :estado="clima.estadoHoy"
                    :icono="clima.iconoHoy"
                    :viento="clima.vientoHoy"
                    :lluvia="clima.lluviaHoy"
                />
            </div>
            <div class="col-5">
                <Card
                    titulo="Mañana"
                    :ciudad="clima.ciudad"
                    :maxima="clima.maximaManana"
                    :minima="clima.minimaManana"
                    :estado="clima.estadoManana"
                    :icono="clima.iconoManana"
                    :viento="clima.vientoManana"
                    :lluvia="clima.lluviaManana"
                />
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import AppNav from './components/AppNav.vue';
import buscarCiudades from './components/buscarCiudades.vue';
import Card from './components/Card.vue';
import dataCiudades from './data/ciudades.json'

const ciudades = ref(dataCiudades)
const clima = ref(null)

const buscarCoordenadas = async (nombreCiudad) => {
    const url = `https://geocoding-api.open-meteo.com/v1/search?name=${nombreCiudad}&countryCode=CL`
    const response = await fetch(url)
    const data = await response.json()
    return{
        lat: data.results[0].latitude,
        lon: data.results[0].longitude
    }
}
//aqui poner de mi cosecha
const cargarClima = async (nombreCiudad) => {
    const coordenadas = await buscarCoordenadas(nombreCiudad)
    const url = `https://api.open-meteo.com/v1/forecast?latitude=${coordenadas.lat}&longitude=${coordenadas.lon}&daily=temperature_2m_max,temperature_2m_min,wind_speed_10m_max,precipitation_probability_max,weathercode`
    const response = await fetch(url)
    const data = await response.json()


    const traducirCodigo = (codigo) =>{
        if(codigo===0) return {texto: 'Despejado', icono: '☀️'}
        if(codigo <=2 ) return{texto: 'Parcialmente Nublado', icono: '⛅'}
        if(codigo ===3 ) return{texto: 'Nublado', icono: '☁️'}
        if(codigo <=49 ) return{texto: 'Niebla', icono: '🌫️'}
        if(codigo <=59 ) return{texto: 'Llovizna', icono: '🌦️'}
        if(codigo <=69 ) return{texto: 'Lluvia', icono: '🌧️'}
        if(codigo <=79 ) return{texto: 'Nieve', icono: '❄️'}
        if(codigo <=84 ) return{texto: 'Lluvias Fuertes', icono: '⛈️'}
        if(codigo <=99 ) return{texto: 'Tormerta Eléctrica', icono: '⛈️'}
        return { texto: 'Desconocido', icono: '❓' }
    }

    const infoHoy = traducirCodigo(data.daily.weathercode[0])
    const infoManana = traducirCodigo(data.daily.weathercode[1])

    clima.value = {
        ciudad: nombreCiudad,
        maximaHoy: data.daily.temperature_2m_max[0],
        minimaHoy: data.daily.temperature_2m_min[0],
        vientoHoy: data.daily.wind_speed_10m_max[0],
        lluviaHoy: data.daily.precipitation_probability_max[0],
        estadoHoy: infoHoy.texto,
        iconoHoy: infoHoy.icono,

        //datos de mañana
        maximaManana: data.daily.temperature_2m_max[1],
        minimaManana: data.daily.temperature_2m_min[1],
        vientoManana: data.daily.wind_speed_10m_max[1],
        lluviaManana: data.daily.precipitation_probability_max[1],
        estadoManana: infoManana.texto,
        iconoManana: infoManana.icono
    }
}

</script>

<style scoped>
    body{
        background-color: aqua;
    }
</style>
