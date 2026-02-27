<template>
  <div class="map-container">
    <div class="map-header">
      <h1>🗺️ 地图展示应用</h1>
      <p>基于 Vue3 + Leaflet 的开源地图展示</p>
    </div>

    <div class="map-controls">
      <button @click="resetView" class="control-btn">重置视图</button>
      <button @click="toggleFullscreen" class="control-btn">
        {{ isFullscreen ? "退出全屏" : "全屏显示" }}
      </button>
      <div class="zoom-info">当前缩放: {{ zoom }}</div>
    </div>

    <div
      class="map-wrapper"
      :class="{ fullscreen: isFullscreen }"
      ref="mapContainer"
    ></div>

    <div class="map-info">
      <div class="info-card">
        <h3>功能说明</h3>
        <ul>
          <li>🖱️ 滚轮缩放 / 拖拽移动</li>
          <li>👆 点击地图添加自定义标记</li>
          <li>📍 点击标记查看详情</li>
          <li>🔍 使用控件缩放地图</li>
        </ul>
      </div>
      <div class="info-card">
        <h3>当前状态</h3>
        <p>
          中心点: {{ center[0].toFixed(4) }}°N, {{ center[1].toFixed(4) }}°E
        </p>
        <p>缩放级别: {{ zoom }}</p>
        <p>自定义标记数: {{ customMarkers.length }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import L from "leaflet";

const mapContainer = ref(null);
const map = ref(null);
const zoom = ref(10);
const center = ref([39.9042, 116.4074]);
const isFullscreen = ref(false);
const customMarkers = ref([]);

const markers = [
  {
    id: 1,
    position: [39.9042, 116.4074],
    title: "北京天安门",
    description: "中国的政治中心，位于北京市中心",
  },
  {
    id: 2,
    position: [39.989, 116.3063],
    title: "北京故宫",
    description:
      "明清两代的皇家宫殿，世界上现存规模最大、保存最完整的木质结构古建筑群",
  },
  {
    id: 3,
    position: [39.9289, 116.3973],
    title: "北京天坛",
    description: "古代帝王祭天、祈谷的场所",
  },
];

const circles = [
  {
    id: 1,
    center: [39.9042, 116.4074],
    radius: 1000,
    color: "#e74c3c",
    title: "天安门广场区域",
  },
  {
    id: 2,
    center: [39.989, 116.3063],
    radius: 800,
    color: "#3498db",
    title: "故宫区域",
  },
];

onMounted(() => {
  // 初始化地图
  initMap();

  // 监听窗口大小变化
  window.addEventListener("resize", handleResize);
});

onUnmounted(() => {
  if (map.value) {
    map.value.remove();
  }
  window.removeEventListener("resize", handleResize);
});

const initMap = () => {
  console.log("开始初始化地图");
  if (!mapContainer.value) {
    console.error("地图容器不存在");
    return;
  }

  console.log("地图容器存在:", mapContainer.value);
  console.log(
    "地图容器尺寸:",
    mapContainer.value.clientWidth,
    "x",
    mapContainer.value.clientHeight,
  );

  // 创建地图实例
  try {
    map.value = L.map(mapContainer.value, {
      center: center.value,
      zoom: zoom.value,
      zoomControl: true,
      attributionControl: true,
    });
    console.log("地图实例创建成功:", map.value);
  } catch (error) {
    console.error("创建地图实例失败:", error);
    return;
  }

  // 添加底图图层
  L.tileLayer(
    "https://webrd0{s}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&scale=1&style=8&x={x}&y={y}&z={z}",
    {
      subdomains: ["1", "2", "3", "4"],
      attribution: "&copy; 高德地图",
    },
  ).addTo(map.value);

  console.log("地图底图已添加");

  // 添加示例标记
  markers.forEach((markerData) => {
    L.marker(markerData.position)
      .bindPopup(
        `
        <div class="popup-content">
          <h3>${markerData.title}</h3>
          <p>${markerData.description}</p>
          <span class="coords">坐标: ${markerData.position[0].toFixed(4)}, ${markerData.position[1].toFixed(4)}</span>
        </div>
      `,
      )
      .addTo(map.value);
  });

  console.log("示例标记已添加");

  // 添加圆形区域
  circles.forEach((circleData) => {
    L.circle(circleData.center, {
      radius: circleData.radius,
      color: circleData.color,
      fillColor: circleData.color,
      fillOpacity: 0.3,
    })
      .bindPopup(
        `
      <div class="popup-content">
        <h3>${circleData.title}</h3>
        <p>半径: ${circleData.radius} 米</p>
      </div>
    `,
      )
      .addTo(map.value);
  });

  // 监听地图点击事件
  map.value.on("click", (e) => {
    const { lat, lng } = e.latlng;
    addCustomMarker([lat, lng]);
  });

  // 监听缩放变化
  map.value.on("zoomend", () => {
    zoom.value = map.value.getZoom();
  });

  // 监听中心点变化
  map.value.on("moveend", () => {
    const newCenter = map.value.getCenter();
    center.value = [newCenter.lat, newCenter.lng];
  });
};

const addCustomMarker = (position) => {
  if (!map.value) return;

  const marker = L.marker(position)
    .bindPopup(
      `
      <div class="popup-content">
        <h3>自定义标记</h3>
        <p>坐标: ${position[0].toFixed(4)}, ${position[1].toFixed(4)}</p>
        <button class="delete-btn" onclick="removeMarker(${customMarkers.value.length})">删除</button>
      </div>
    `,
    )
    .addTo(map.value);

  customMarkers.value.push({ position, marker });

  // 绑定删除事件
  marker.on("popupopen", () => {
    setTimeout(() => {
      const deleteBtn = marker
        .getPopup()
        .getElement()
        .querySelector(".delete-btn");
      if (deleteBtn) {
        deleteBtn.onclick = () => {
          removeMarker(customMarkers.value.length - 1);
        };
      }
    }, 0);
  });
};

const removeMarker = (index) => {
  if (!map.value || !customMarkers.value[index]) return;

  const { marker } = customMarkers.value[index];
  map.value.removeLayer(marker);
  customMarkers.value.splice(index, 1);
};

const resetView = () => {
  if (!map.value) return;

  center.value = [39.9042, 116.4074];
  zoom.value = 10;
  map.value.setView(center.value, zoom.value);
};

const toggleFullscreen = () => {
  isFullscreen.value = !isFullscreen.value;
  setTimeout(() => {
    if (map.value) {
      map.value.invalidateSize();
    }
  }, 100);
};

const handleResize = () => {
  if (map.value) {
    map.value.invalidateSize();
  }
};
</script>

<style scoped>
.map-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  padding: 20px;
  box-sizing: border-box;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 600px;
}

.map-header {
  text-align: center;
  color: white;
  margin-bottom: 15px;
}

.map-header h1 {
  margin: 0;
  font-size: 28px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.map-header p {
  margin: 5px 0 0;
  opacity: 0.9;
}

.map-controls {
  display: flex;
  gap: 10px;
  align-items: center;
  margin-bottom: 15px;
  justify-content: center;
  flex-wrap: wrap;
}

.control-btn {
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  background: white;
  color: #667eea;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.control-btn:hover {
  background: #f0f0f0;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.zoom-info {
  background: rgba(255, 255, 255, 0.9);
  padding: 6px 12px;
  border-radius: 6px;
  font-weight: 600;
  color: #333;
}

.map-wrapper {
  flex: 1;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  position: relative;
  min-height: 400px;
}

.map-wrapper.fullscreen {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 9999;
  border-radius: 0;
}

.map-info {
  display: flex;
  gap: 15px;
  margin-top: 15px;
  flex-wrap: wrap;
  justify-content: center;
}

.info-card {
  background: rgba(255, 255, 255, 0.95);
  padding: 15px 20px;
  border-radius: 10px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.2);
  min-width: 200px;
}

.info-card h3 {
  margin: 0 0 10px;
  color: #667eea;
  font-size: 16px;
}

.info-card ul {
  margin: 0;
  padding-left: 20px;
}

.info-card li {
  margin: 5px 0;
  color: #555;
  font-size: 14px;
}

.info-card p {
  margin: 5px 0;
  color: #555;
  font-size: 14px;
}

.popup-content {
  min-width: 150px;
}

.popup-content h3 {
  margin: 0 0 8px;
  color: #667eea;
  font-size: 16px;
}

.popup-content p {
  margin: 0 0 8px;
  color: #555;
  font-size: 13px;
}

.popup-content .coords {
  font-size: 12px;
  color: #888;
}

.delete-btn {
  margin-top: 8px;
  padding: 4px 12px;
  border: none;
  border-radius: 4px;
  background: #e74c3c;
  color: white;
  cursor: pointer;
  font-size: 12px;
}

.delete-btn:hover {
  background: #c0392b;
}

/* 确保地图容器占满空间 */
:deep(.leaflet-container) {
  width: 100% !important;
  height: 100% !important;
}
</style>
