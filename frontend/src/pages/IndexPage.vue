<template>
  <q-page padding>
    <div class="text-h4 q-mb-md">
      Version Control + Docker Demo (Quasar)
    </div>

    <!-- Git Workflow -->
    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Git Workflow (ตัวอย่างขั้นตอนทำงาน)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(step, index) in gitSteps" :key="index">
            <q-item-section avatar>
              <q-badge>{{ index + 1 }}</q-badge>
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ step.title }}</q-item-label>
              <q-item-label caption>{{ step.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <!-- Docker Concepts -->
    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Docker Concepts (สรุปสั้น ๆ)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(item, index) in dockerItems" :key="index">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <!-- Backend API Demo -->
    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Data from Backend API</div>

        <q-spinner v-if="loading" color="primary" size="2em" />

        <q-list v-else bordered separator>
          <q-item>
            <q-item-section>
              <q-item-label>Advanced Git</q-item-label>
              <q-item-label caption>{{ apiData.git.detail }}</q-item-label>
            </q-item-section>
          </q-item>

          <q-item>
            <q-item-section>
              <q-item-label>Advanced Docker</q-item-label>
              <q-item-label caption>{{ apiData.docker.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>

        <q-btn
          v-if="!loading"
          class="q-mt-md"
          color="primary"
          @click="fetchData"
        >
          Refresh Data
        </q-btn>
      </q-card-section>
    </q-card>

    <!-- Map -->
    <q-card>
      <q-card-section>
        <div class="text-h6">Map</div>
        <div id="map" style="width: 100%; height: 600px;"></div>
      </q-card-section>
    </q-card>

  </q-page>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';
import iconUrl from 'leaflet/dist/images/marker-icon.png?url';
import iconShadowUrl from 'leaflet/dist/images/marker-shadow.png?url';

/* ------------------------ Leaflet setup ------------------------ */
L.Icon.Default.mergeOptions({
  iconUrl,
  shadowUrl: iconShadowUrl,
  iconSize: [25, 41],
  iconAnchor: [12, 41]
});

/* ------------------------ Backend API ------------------------ */
const apiData = ref({ git: {}, docker: {} });
const loading = ref(true);

const fetchData = async () => {
  loading.value = true;
  try {
    const response = await axios.get(import.meta.env.VITE_API_URL + "/api/demo");
    apiData.value = response.data;
  } catch (error) {
    console.error("API ERROR:", error);
  } finally {
    loading.value = false;
  }
};

/* ------------------------ Page Mounted ------------------------ */
onMounted(() => {
  fetchData();

  const lat = 18.8946321;
  const lng = 99.0108616;

  const map = L.map("map").setView([lat, lng], 10);

  L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
    attribution: "&copy; OpenStreetMap contributors"
  }).addTo(map);

  const myName = "นายจีรศักดิ์ ชำนิกุล";
  const myID = "6604101316";

  L.marker([lat, lng])
    .addTo(map)
    .bindPopup(`<b>ตำแหน่งของฉัน</b><br>ชื่อ: ${myName}<br>รหัส: ${myID}`)
    .openPopup();
});

/* ------------------------ Git Steps ------------------------ */
const gitSteps = [
  { title: 'แก้โค้ด Quasar ใน src/', detail: 'เพิ่มหน้า / component ใหม่ เช่น IndexPage.vue, Layout ต่าง ๆ' },
  { title: 'ตรวจสอบสถานะไฟล์', detail: 'ใช้คำสั่ง `git status` ดูว่าไฟล์ไหนเปลี่ยนแปลงบ้าง' },
  { title: 'เพิ่มไฟล์เข้า staging', detail: 'ใช้ `git add .` หรือ `git add src/pages/IndexPage.vue`' },
  { title: 'สร้าง commit แบบ Conventional Commits', detail: 'เช่น `feat: add Git workflow demo page`' },
  { title: 'push ขึ้น GitHub', detail: 'ใช้ `git push origin feature/quasar-demo` แล้วเปิด Pull Request' },
];

/* ------------------------ Docker Items ------------------------ */
const dockerItems = [
  { title: 'Image', detail: 'แม่พิมพ์ container สร้างจาก Dockerfile เช่น image สำหรับ Quasar SPA' },
  { title: 'Container', detail: 'instance ของ image ที่กำลังรัน เช่น container ที่รัน Nginx เสิร์ฟไฟล์ Quasar' },
  { title: 'Volume', detail: 'ใช้เก็บข้อมูลถาวร เช่น log / ไฟล์ upload' },
  { title: 'Network', detail: 'เชื่อม container เช่น frontend คุย backend ได้ผ่าน docker network' },
];
</script>
