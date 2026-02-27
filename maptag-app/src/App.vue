<template>
  <div class="app">
    <h1>地图展示应用</h1>
    <div class="map-container" ref="mapContainer"></div>
    <div class="debug-info">
      <p>地图容器尺寸: {{ containerSize }}</p>
      <p>地图状态: {{ mapStatus }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const mapContainer = ref(null)
const containerSize = ref('计算中...')
const mapStatus = ref('初始化中...')

onMounted(async () => {
  console.log('App mounted')
  
  // 等待 DOM 更新
  await new Promise(resolve => setTimeout(resolve, 100))
  
  if (mapContainer.value) {
    const width = mapContainer.value.clientWidth
    const height = mapContainer.value.clientHeight
    containerSize.value = `${width}px × ${height}px`
    console.log('Map container size:', width, 'x', height)
    
    if (width > 0 && height > 0) {
      try {
        mapStatus.value = '加载 Leaflet 库...'
        
        // 检查 Leaflet 是否加载
        if (typeof L !== 'undefined') {
          console.log('Leaflet is loaded:', L)
          initMap()
        } else {
          // 动态加载 Leaflet
          mapStatus.value = '动态加载 Leaflet...'
          const script = document.createElement('script')
          script.src = 'https://unpkg.com/leaflet@1.9.4/dist/leaflet.js'
          script.onload = initMap
          script.onerror = () => {
            mapStatus.value = '错误: 加载 Leaflet 失败'
            console.error('Failed to load Leaflet')
          }
          document.head.appendChild(script)
        }
      } catch (error) {
        console.error('Error initializing map:', error)
        mapStatus.value = `错误: ${error.message}`
      }
    } else {
      console.error('Map container has zero size')
      mapStatus.value = '错误: 地图容器尺寸为0'
    }
  } else {
    console.error('Map container is null')
    mapStatus.value = '错误: 地图容器不存在'
  }
})

const initMap = () => {
  try {
    mapStatus.value = '创建地图实例...'
    console.log('Creating map instance...')
    
    // 创建地图
    const map = L.map(mapContainer.value, {
      center: [39.9042, 116.4074],
      zoom: 10
    })
    
    console.log('Map instance created:', map)
    mapStatus.value = '添加底图图层...'
    
    // 添加底图
    const tileLayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
    })
    
    console.log('Tile layer created:', tileLayer)
    tileLayer.addTo(map)
    console.log('Tile layer added')
    mapStatus.value = '添加标记...'
    
    // 添加标记
    const marker = L.marker([39.9042, 116.4074])
    marker.bindPopup('北京天安门')
    marker.addTo(map)
    console.log('Marker added')
    
    mapStatus.value = '地图初始化完成'
    console.log('Map initialized successfully')
  } catch (error) {
    console.error('Error in initMap:', error)
    mapStatus.value = `错误: ${error.message}`
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

.app {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
  color: #333;
}

.map-container {
  width: 100%;
  height: 600px;
  border: 2px solid #ddd;
  border-radius: 8px;
  overflow: hidden;
  background: #fff;
}

.debug-info {
  margin-top: 20px;
  padding: 15px;
  background: #f0f8ff;
  border-radius: 8px;
  font-family: monospace;
  font-size: 14px;
}

/* 确保 Leaflet 容器占满空间 */
.leaflet-container {
  width: 100% !important;
  height: 100% !important;
}
</style>

<!-- Leaflet CSS -->
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />