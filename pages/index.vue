<template>
  <div class="h-full w-full">
    <div class="mb-4">
      <h1 class="text-2xl font-bold text-[#001а5с] mb-2">Гидрологический портал Северо-Казахстанской области</h1>
      <p class="text-gray-600">Обзорная карта озер Петропавловска и surrounding areas</p>
    </div>
    
    <div style="height: calc(100vh - 200px); width: 100%">
      <LMap
        :zoom="11"
        :center="petropavl"
        :use-global-leaflet="false"
        style="height: 100%; width: 100%"
      >
        <LTileLayer
          url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
          attribution="&copy; OpenStreetMap contributors"
        />
        
        <!-- Маркер города -->
        <LMarker :lat-lng="petropavl" :draggable="false">
          <LTooltip permanent direction="top">Петропавловск (СКО)</LTooltip>
          <LPopup>Петропавловск, Северо-Казахстанская область</LPopup>
        </LMarker>
        
        <!-- Озёра -->
        <LMarker
          v-for="(lake, i) in lakes"
          :key="i"
          :lat-lng="[lake.lat, lake.lng]"
          :draggable="false"
        >
          <LTooltip permanent direction="top">{{ lake.name }}</LTooltip>
          <LPopup>
            <strong>{{ lake.name }}</strong><br />
            Координаты: {{ lake.lat.toFixed(6) }}, {{ lake.lng.toFixed(6) }}
          </LPopup>
        </LMarker>
      </LMap>
    </div>
  </div>
</template>

<script setup lang="ts">
import { LMap, LTileLayer, LMarker, LTooltip, LPopup } from '@vue-leaflet/vue-leaflet'
import 'leaflet/dist/leaflet.css'

type LatLngTuple = [number, number]

interface Lake {
  name: string
  lat: number
  lng: number
}

// Центр карты — Петропавловск
const petropavl = ref<LatLngTuple>([54.88, 69.16])

// Список озёр
const lakes = ref<Lake[]>([
  { name: 'Озеро Пёстрое', lat: 54.836699, lng: 69.111328 },
  { name: 'Озеро Белое', lat: 54.927154, lng: 69.254322 },
  { name: 'Озеро Горькое', lat: 54.947573, lng: 68.951122 },
  { name: 'Озеро Поганка', lat: 54.921205, lng: 69.053476 },
  { name: 'Озеро Дикое', lat: 54.840156, lng: 69.131957 }
])
</script>
