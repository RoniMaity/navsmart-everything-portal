<template>
  <q-page class="q-pa-none">
    <div class="hero-image">
      <div
        class="image"
        v-for="(image, index) in heroImages"
        :key="index"
        :style="{ backgroundImage: 'url(' + image + ')' }"
      ></div>
    </div>
    <div class="search-container">
      <q-card>
        <q-item>
          <q-item-section>
            <q-select
              outlined
              dense
              v-model="source"
              :options="stopsOptions"
              option-label="label"
              placeholder="Source"
              map-options
              use-input
              input-debounce="0"
              @filter="filterStops"
              fill-input
              hide-selected
            />
          </q-item-section>
          <q-item-section side style="padding: 0">
            <q-btn flat round @click="swapLocations" icon="swap_horiz" />
          </q-item-section>
          <q-item-section>
            <q-select
              outlined
              dense
              v-model="destination"
              :options="stopsOptions"
              option-label="label"
              placeholder="Destination"
              map-options
              use-input
              input-debounce="0"
              @filter="filterStops"
              fill-input
              hide-selected
            />
          </q-item-section>
          <q-item-section>
            <q-input
              outlined
              dense
              v-model="busNumber"
              name="busNumber"
              placeholder="Bus no."
            />
          </q-item-section>
          <q-item-section>
            <q-btn
              outlined
              dense
              @click="searchTickets"
              label="Search"
              class="search-btn"
            />
          </q-item-section>
        </q-item>
      </q-card>
    </div>
    <div class="typing-animation">
      <span ref="typingText"></span>
    </div>
    <div class="popular-destinations q-pa-md" style="min-height: 250px">
      <span class="text-white" v-scroll-fire="bounceImage">trigger</span>
      <div class="row q-col-gutter-md" v-if="showItems">
        <div
          v-for="(item, index) in destinationItems"
          :key="index"
          class="col-xs-12 col-sm-6 col-md-3 destination-item"
          ref="destinationDivs"
          :class="{
            'fade-up': index % 2 == 0,
            'fade-down': index % 2 != 0,
          }"
        >
          <div>
            <img :src="item.image" alt="destination" class="image-container" />
          </div>
          <div class="name">{{ item.name }}</div>
        </div>
      </div>
    </div>
  </q-page>
</template>

<script>
import { defineComponent, onMounted, ref } from "vue";
import Typewriter from "typewriter-effect/dist/core";
import axios from "axios";
import { useRouter } from "vue-router";

export default defineComponent({
  setup() {
    const typingText = ref(null);
    const router = useRouter();
    const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000/api';

    const source = ref(null);
    const destination = ref(null);
    const busNumber = ref("");
    const stopsOptions = ref([]);

    const allStops = ref([]);

    onMounted(async () => {
       new Typewriter(typingText.value, { loop: true })
        .typeString("Find your bus route easily")
        .pauseFor(2000)
        .deleteAll()
        .typeString("Explore destinations")
        .pauseFor(2000)
        .deleteAll()
        .typeString("Plan your trip with ease")
        .pauseFor(2000)
        .start();

       // Load stops
       try {
        const response = await axios.get(`${API_URL}/stops`);
        allStops.value = response.data.map(stop => ({
            label: stop.name,
            value: stop.id
        }));
        stopsOptions.value = allStops.value;
      } catch (error) {
        console.error("Error loading stops:", error);
      }
    });

    const filterStops = (val, update) => {
      if (val === '') {
        update(() => {
          stopsOptions.value = allStops.value;
        });
        return;
      }

      update(() => {
        const needle = val.toLowerCase();
        stopsOptions.value = allStops.value.filter(v => 
          v.label.toLowerCase().indexOf(needle) > -1
        );
      });
    };
    
    const showItems = ref(false);

    const bounceImage = () => {
      setTimeout(() => { showItems.value = true; }, 500);
    };

    const swapLocations = () => {
      const temp = source.value;
      source.value = destination.value;
      destination.value = temp;
    };

    const searchTickets = () => {
        // Navigate to ticket page with pre-filled data if selected
        router.push({
            path: 'ticket',
            query: {
                from: source.value ? source.value.value : undefined, // pass ID
                to: destination.value ? destination.value.value : undefined // pass ID
            }
        });
    };

    return {
      typingText,
      source,
      destination,
      busNumber,
      stopsOptions,
      filterStops,
      showItems,
      bounceImage,
      swapLocations,
      searchTickets,
      // Data refs (static)
      center: { lat: 18.621407276412643, lng: 73.91214447495325 },
      heroImages: ["src/assets/popular/lotus.jpg"],
      destinationItems: [
        { image: "src/assets/popular/indiagate.jpg", name: "INDIA GATE" },
        { image: "src/assets/popular/lotus.jpg", name: "LOTUS TEMPLE" },
        { image: "src/assets/popular/qutub.jpg", name: "QUTUB MINAR" },
        { image: "src/assets/popular/redfort.jpeg", name: "RED FORT" },
      ]
    };
  }
});
</script>

<style scoped>
.hero-image {
  position: relative;
  width: 100%;
  height: 100%;
  height: 400px;
  overflow: hidden;
}
.image {
  position: absolute;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
}
.search-container {
  position: absolute;
  left: 50%;
  transform: translate(-50%, -50%);
  display: flex;
  gap: 20px;
  border-radius: 10px;
  flex-wrap: wrap;
  width: 100%;
  max-width: 800px;
  padding: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.search-btn {
  background-color: #78b3ce;
  color: white;
}
.destination-item {
  text-align: center;
}

.destination-item img {
  width: 100%;
  height: 350px;
  object-fit: cover;
  border-radius: 10px;
}

.name {
  margin-top: 10px;
  font-size: 16px;
  font-weight: bold;
}

/* Fade Down Animation */
.fade-down {
  opacity: 1;
  transform: translateY(0);
}

/* Fade Up Animation */
.fade-up {
  opacity: 1;
  transform: translateY(0);
}

/* Make sure the divs start off-screen to create the fade effect */
.fade-down {
  animation: fadeDown 1s ease-out forwards;
}

.fade-up {
  animation: fadeUp 1s ease-out forwards;
}

@keyframes fadeDown {
  0% {
    opacity: 0;
    transform: translateY(-50px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeUp {
  0% {
    opacity: 0;
    transform: translateY(50px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}
.footer-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  padding: 30px;
  background-color: #f96e2a;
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
  background-color: #f95e2a;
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

/* Responsive adjustments */
@media (max-width: 768px) {
  .search-container {
    flex-direction: column;
    align-items: center;
  }

  .destination-item img {
    width: 100%;
  }

  .name {
    font-size: 14px;
  }
}

@media (max-width: 480px) {
  .search-container {
    gap: 10px;
  }

  .destination-item img {
    width: 100%;
  }

  .name {
    font-size: 12px;
  }
}
/* Styling for the typing animation */
.typing-animation {
  text-align: center;
  font-size: 30px;
  font-weight: bold;
  margin-top: 60px;
  color: #074a69;
}
</style>
