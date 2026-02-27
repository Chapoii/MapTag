<template>
  <div class="test-map">
    <div id="map" style="width: 100%; height: 600px;"></div>
  </div>
</template>

<script setup>
import { onMounted } from 'vue'
import L from 'leaflet'

onMounted(() => {
  console.log('TestMap mounted')
  
  // 确保 Leaflet CSS 已加载
  console.log('Leaflet loaded:', typeof L)
  
  // 创建地图
  const map = L.map('map').setView([39.9042, 116.4074], 10)
  
  // 添加底图
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; OpenStreetMap contributors'
  }).addTo(map)
  
  // 添加标记
  L.marker([39.9042, 116.4074]).addTo(map)
    .bindPopup('北京天安门')
    .openPopup()
  
  console.log('Map initialized')
})
</script>

<style scoped>
.test-map {
  padding: 20px;
  height: 100vh;
  box-sizing: border-box;
}
</style>