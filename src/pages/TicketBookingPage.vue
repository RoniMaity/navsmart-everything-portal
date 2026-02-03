<template>
  <q-page class="scrollable-page">
    <div class="q-pa-md">
      <!-- Booking Card -->
      <q-card
        class="q-ma-md"
        style="max-width: 80%; margin: auto; border-radius: 10px"
      >
        <q-card-section style="background-color: whitesmoke">
          <p
            style="
              text-align: center;
              background-color: orange;
              height: 70px;
              font-size: 20px;
              color: white;
              padding-top: 10px;
              font-family: Cambria, Cochin, Georgia, Times, 'Times New Roman',
                serif;
              border-radius: 10px 10px 0 0;
            "
          >
            BOOKING TICKET
          </p>
          <div class="q-my-md q-gutter-md row no-wrap justify-center">
            <q-select
              v-model="fromBusStop"
              :options="stopsOptions"
              filled
              label="From"
              option-label="label"
              placeholder="From Bus-Stop"
              :error="!fromBusStop"
              :error-message="'Please select a starting point'"
              style="width: 100%; max-width: 250px"
              map-options
            />
            <q-btn round flat icon="directions_bus" class="q-mx-sm" />
            <q-select
              v-model="toBusStop"
              :options="stopsOptions"
              filled
              label="To"
              option-label="label"
              placeholder="To Bus-Stop"
              :error="!toBusStop"
              :error-message="'Please select a destination'"
              style="width: 100%; max-width: 250px"
              map-options
            />
          </div>
        </q-card-section>
        <q-card-section style="background-color: whitesmoke">
          <q-input
            v-model="journeyDate"
            name="journeyDate"
            filled
            label="Journey Date"
            type="date"
            style="width: 100%"
            :error="journeyDate === ''"
            :error-message="'Please select a journey date'"
          />

          <!-- Number of Passengers -->
          <div style="background-color: whitesmoke; margin-top: 20px">
            No of Passenger
          </div>
          <div class="row q-mt-md items-center">
            <div class="col text-center">
              <div class="row justify-center items-center">
                <!-- Minus Button -->
                <q-btn
                  icon="remove"
                  color="primary"
                  flat
                  round
                  @click="decreasePassengers"
                  :disable="noofpassengers <= 1"
                  style="background-color: whitesmoke"
                />

                <!-- Passenger Count -->
                <div class="q-mx-md text-h6">{{ noofpassengers }}</div>

                <!-- Plus Button -->
                <q-btn
                  icon="add"
                  color="primary"
                  flat
                  round
                  @click="increasePassengers"
                />
              </div>
            </div>
          </div>
        </q-card-section>

        <!-- Total Fare Calculation -->
        <q-separator />
        <q-card-section style="background-color: whitesmoke">
          <div>
            <p><strong>Total Fare:</strong> ₹{{ totalFare }}</p>
          </div>
        </q-card-section>

        <!-- Checkout Button -->
        <q-card-actions align="center" style="background-color: whitesmoke">
          <q-btn
            label="Pay Now"
            color="primary"
            @click="payNow"
            :disabled="!canSubmit"
            style="
              width: 150px;
              font-size: 16px;
              background-color: #00796b;
              border-radius: 5px;
            "
            outlined
            dense
          />
        </q-card-actions>
      </q-card>
    </div>
  </q-page>
</template>
<script>
import { ref, onMounted, computed } from "vue";
import axios from "axios";
import { useQuasar } from "quasar";
import { useRouter, useRoute } from "vue-router";

export default {
  name: "BusTicketBooking",
  setup() {
    const $q = useQuasar();
    const router = useRouter();
    const route = useRoute();
    const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000/api';

    const fromBusStop = ref(null);
    const toBusStop = ref(null);
    const journeyDate = ref("");
    const noofpassengers = ref(1);
    const stopsOptions = ref([]);
    const allStops = ref([]);

    const loadStops = async () => {
      try {
        const response = await axios.get(`${API_URL}/stops`); // Public endpoint
        allStops.value = response.data;
        stopsOptions.value = allStops.value.map(stop => ({
            label: stop.name,
            value: stop.id
        }));

        // Pre-select from query params if available
        const queryFrom = route.query.from;
        const queryTo = route.query.to;
        
        if (queryFrom) {
            const found = stopsOptions.value.find(o => o.value === queryFrom);
            if (found) fromBusStop.value = found;
        }
        if (queryTo) {
            const found = stopsOptions.value.find(o => o.value === queryTo);
            if (found) toBusStop.value = found;
        }

      } catch (error) {
        console.error("Error loading stops:", error);
        $q.notify({ type: 'negative', message: 'Failed to load bus stops' });
      }
    };

    onMounted(() => {
        loadStops();
    });

    const increasePassengers = () => {
      noofpassengers.value++;
    };

    const decreasePassengers = () => {
      if (noofpassengers.value > 1) {
        noofpassengers.value--;
      }
    };

    // Fare calculation logic (simplified for now: Base 10 + 5 per stop difference if route logic existed, else flat 20)
    // For a real system, we'd need to find a route connecting these two stops and calculate distance.
    const farePerPerson = computed(() => {
        return 20; // Flat rate for MVP
    });

    const totalFare = computed(() => {
      return noofpassengers.value * farePerPerson.value;
    });

    const canSubmit = computed(() => {
      return (
        fromBusStop.value &&
        toBusStop.value &&
        fromBusStop.value !== toBusStop.value &&
        journeyDate.value !== "" &&
        noofpassengers.value > 0
      );
    });

    const payNow = () => {
      if (canSubmit.value) {
        // Pass data to payment gateway (could be via store or query params, using query params for simplicity)
        router.push({
            path: '/ticket/paymentgateway',
            query: {
                from: fromBusStop.value.label,
                to: toBusStop.value.label, // Send Labels for display
                date: journeyDate.value,
                passengers: noofpassengers.value,
                amount: totalFare.value
            }
        });
      } else {
        $q.notify({ type: 'warning', message: 'Please fill all fields correctly.' });
      }
    };

    return {
        fromBusStop,
        toBusStop,
        journeyDate,
        noofpassengers,
        stopsOptions,
        totalFare,
        canSubmit,
        increasePassengers,
        decreasePassengers,
        payNow
    };
  }
};
</script>

<style scoped>
.q-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}

.scrollable-page {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-height: 100vh;
}

.q-card {
  box-shadow: 0px 4px 6px rgba(0, 0, 0, 0.1);
  border-radius: 10px;
}

.q-footer {
  padding-left: 15px;
  padding-right: 15px;
}

.q-toolbar {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.q-btn {
  transition: background-color 0.3s ease;
}

.q-btn:hover {
  background-color: #004d40;
}
</style>
