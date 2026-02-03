<template>
  <footer class="footer-container">
    <div class="contact-us">
      <h3 class="quick">Quick links</h3>
      <p>
        <router-link to="/help"> Helpline </router-link>
      </p>
      <p>
        <router-link to="/about"> About Us </router-link>
      </p>
      <p>
        <router-link to="/privacy">Privacy Policy</router-link>
      </p>
      <p>
        <router-link to="/"> Home </router-link>
      </p>
      <p>
        <router-link to="/feedback"> Feedback </router-link>
      </p>
    </div>

    <div class="contact-info">
      <h3>Contact Us</h3>
      <p>For inquiries, reach us at:</p>
      <p>Email: contact@dtc.com</p>
      <p>Phone: +91 123 456 7890</p>
    </div>

    <!-- Google Map Section in Footer -->
    <div class="map-box">
      <l-map
        ref="map"
        v-model:zoom="zoom"
        :center="[28.6448, 77.216721]"
        :use-global-leaflet="false"
        style="height: 100%; width: 100%"
      >
        <l-tile-layer
          url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
          layer-type="base"
          name="OpenStreetMap"
        ></l-tile-layer>
      </l-map>
    </div>
  </footer>
  <div class="social-media">
    <q-btn round flat icon="fab fa-facebook" class="social-icon" size="md" />
    <q-btn round flat icon="fab fa-x-twitter" class="social-icon" size="md" />
    <q-btn round flat icon="fab fa-instagram" class="social-icon" size="md" />
    <q-btn round flat icon="fab fa-linkedin" class="social-icon" size="md" />
    <q-btn round flat icon="fab fa-youtube" class="social-icon" size="md" />
  </div>
</template>

<script setup>
import "leaflet/dist/leaflet.css";
import { LMap, LTileLayer } from "@vue-leaflet/vue-leaflet";
import { ref } from "vue";

const zoom = ref(10);
</script>

<style scoped>
.footer-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  padding: 30px;
  background-color: rgba(4, 9, 83, 0.928);
  color: white;
  margin-top: 50px;
}
.contact-us,
.contact-info {
  flex: 1;
  padding: 20px;
}
.social-media {
  flex: 1;
  display: flex;
  background-color: rgba(24, 33, 160, 0.928);
  justify-content: center;
  gap: 10px;
  margin-top: 0;
  font-size: small;
}
.social-icon {
  font-size: 24px;
  color: white;
  transition: transform 0.3s ease;
}
.social-icon:hover {
  transform: scale(1.2);
}
.map-box {
  height: 250px;
  width: 300px;
  margin-top: 70px;
  margin-right: 30px;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2), 0 4px 8px rgba(0, 0, 0, 0.15);
  transition: transform 0.3s ease;
}
.contact-us .quick {
  text-decoration: none;
}
</style>
