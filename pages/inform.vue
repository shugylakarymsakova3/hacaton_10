<template>
  <div class="h-full w-full">
    <div class="mb-4">
      <h1 class="text-2xl font-bold text-[##001f5c] mb-2">Риск патогенного заражения озер</h1>
      <p class="text-gray-600">Информация о наличии патогенных микроорганизмов в водоемах</p>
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
        
        <LMarker :lat-lng="petropavl" :draggable="false">
          <LTooltip permanent direction="top">Петропавловск (СКО)</LTooltip>
        </LMarker>
        
        <LMarker
          v-for="(lake, i) in lakes"
          :key="i"
          :lat-lng="[lake.lat, lake.lng]"
          :draggable="false"
        >
          <LTooltip permanent direction="top">{{ lake.name }}</LTooltip>
          <LPopup>
            <strong>{{ lake.name }}</strong><br />
            Риск патогенов: {{ lake.patogens }}<br />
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
  patogens: string
}

const petropavl = ref<LatLngTuple>([54.88, 69.16])

const lakes = ref<Lake[]>([
  { name: 'Озеро Пёстрое', lat: 54.836699, lng: 69.111328, patogens: "Отсутствуют" },
  { name: 'Озеро Белое', lat: 54.927154, lng: 69.254322, patogens: "Отсутствуют" },
  { name: 'Озеро Горькое', lat: 54.947573, lng: 68.951122, patogens: "Есть небольшой риск" },
  { name: 'Озеро Поганка', lat: 54.921205, lng: 69.053476, patogens: "Отсутствуют" },
  { name: 'Озеро Дикое', lat: 54.840156, lng: 69.131957, patogens: "Отсутствуют" }
])
</script>