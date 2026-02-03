<template>
  <q-page padding>
    <div class="row justify-center">
      <q-card
        class="q-pa-lg"
        style="max-width: 500px; width: 100%; border-radius: 15px"
      >
        <q-card-section
          class="bg-primary text-white"
          style="border-radius: 15px 15px 0 0"
        >
          <div class="text-h6 text-center">Payment Gateway</div>
          <div class="text-subtitle2 text-center q-mt-sm">
            Secure your booking
          </div>
        </q-card-section>

        <q-card-section>
          <div class="text-subtitle1 q-mb-sm"><strong>Booking Summary</strong></div>
          <div class="row q-col-gutter-sm">
             <div class="col-6 text-grey-7">From:</div>
             <div class="col-6 text-right">{{ bookingDetails.from }}</div>
             <div class="col-6 text-grey-7">To:</div>
             <div class="col-6 text-right">{{ bookingDetails.to }}</div>
             <div class="col-6 text-grey-7">Date:</div>
             <div class="col-6 text-right">{{ bookingDetails.date }}</div>
             <div class="col-6 text-grey-7">Passengers:</div>
             <div class="col-6 text-right">{{ bookingDetails.passengers }}</div>
             <div class="col-12"><q-separator class="q-my-sm" /></div>
             <div class="col-6 text-weight-bold">Total Amount:</div>
             <div class="col-6 text-right text-weight-bold text-primary">₹{{ bookingDetails.amount }}</div>
          </div>
        </q-card-section>

        <!-- Payment Options -->
        <q-tabs
          v-model="activeTab"
          class="q-mt-md q-mb-lg text-center"
          active-color="primary"
          indicator-color="secondary"
        >
          <q-tab name="card" label="Card Payment" />
          <q-tab name="upi" label="UPI Payment" />
        </q-tabs>

        <!-- Card Payment Section -->
        <q-tab-panel name="card">
          <q-card-section>
            <q-input
              v-model="cardNumber"
              filled
              label="Card Number"
              mask="#### #### #### ####"
              hint="Enter a 16-digit card number"
              max-length="19"
              clearable
              dense
            />
            <q-input
              v-model="cardHolderName"
              filled
              label="Card Holder Name"
              class="q-mt-md"
              hint="As printed on the card"
              clearable
              dense
            />
            <div class="row q-col-gutter-md q-mt-md">
              <div class="col-6">
                <q-input
                  v-model="expiryDate"
                  filled
                  label="Expiry Date"
                  mask="##/##"
                  hint="MM/YY"
                  clearable
                  dense
                />
              </div>
              <div class="col-6">
                <q-input
                  v-model="cvv"
                  filled
                  label="CVV"
                  type="password"
                  mask="###"
                  max-length="3"
                  clearable
                  dense
                />
              </div>
            </div>
            <q-btn
              :label="`Pay ₹${bookingDetails.amount}`"
              color="secondary"
              class="q-mt-lg full-width"
              style="border-radius: 8px; color: blue"
              @click="processPayment('card')"
            />
          </q-card-section>
        </q-tab-panel>

        <!-- UPI Payment Section -->
        <q-tab-panel name="upi">
          <q-card-section>
            <q-input
              v-model="upiId"
              filled
              label="UPI ID"
              hint="Enter your UPI ID (e.g., user@upi)"
              class="q-mb-md"
              dense
              clearable
            />
            <div class="text-subtitle1 text-center q-mb-md">
              Or select a UPI app:
            </div>
            <div class="row justify-around">
              <q-btn flat class="q-pa-none" @click="selectUPI('PhonePe')">
                <img
                  src="https://www.pngitem.com/pimgs/m/3-38170_phonepe-logo-png-phone-pe-transparent-png.png"
                  alt="PhonePe"
                  class="upi-logo"
                />
              </q-btn>
              <q-btn flat class="q-pa-none" @click="selectUPI('Google Pay')">
                <img
                  src="https://www.cdnlogo.com/logos/g/93/google.svg"
                  alt="Google Pay"
                  class="upi-logo"
                />
              </q-btn>
              <q-btn flat class="q-pa-none" @click="selectUPI('Paytm')">
                <img
                  src="https://thepatriot.in/wp-content/uploads/2024/02/Paytm.jpg"
                  alt="Paytm"
                  class="upi-logo"
                />
              </q-btn>
            </div>
            <q-btn
              :label="`Pay ₹${bookingDetails.amount}`"
              color="secondary"
              class="q-mt-lg full-width"
              style="border-radius: 8px"
              @click="processPayment('upi')"
            />
          </q-card-section>
        </q-tab-panel>

        <!-- Payment Status and QR Code -->
        <q-card-section v-if="paymentStatus" class="text-center q-mt-md">
          <q-icon
            :name="paymentStatus === 'success' ? 'check_circle' : 'error'"
            :color="paymentStatus === 'success' ? 'green' : 'red'"
            size="50px"
          />
          <div class="text-h6 q-mt-sm">
            {{
              paymentStatus === "success"
                ? "Payment Successful!"
                : "Payment Failed!"
            }}
          </div>
          <div
            v-if="paymentStatus === 'success'"
            class="text-subtitle1 q-mt-sm"
          >
            Thank you for your payment.
            <div class="q-mt-lg">
                <div class="text-subtitle2 q-mb-sm">Show this QR to Conductor</div>
                <qrcode-vue :value="qrValue" :size="200" level="H" />
            </div>
          </div>
          <div v-else class="text-subtitle1 q-mt-sm">
            Please try again later.
          </div>
        </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<script>
import { useRoute } from 'vue-router';
import { ref, computed } from 'vue';
import QrcodeVue from 'qrcode.vue';

export default {
  name: "PaymentGateway",
  components: {
    QrcodeVue,
  },
  setup() {
    const route = useRoute();
    
    // Read booking details from query parameters
    const bookingDetails = computed(() => ({
        from: route.query.from || 'Unknown',
        to: route.query.to || 'Unknown',
        date: route.query.date || 'N/A',
        passengers: route.query.passengers || 1,
        amount: route.query.amount || 0
    }));

    const activeTab = ref("card");
    const cardNumber = ref("");
    const cardHolderName = ref("");
    const expiryDate = ref("");
    const cvv = ref("");
    const upiId = ref("");
    const selectedUPI = ref(null);
    const paymentStatus = ref(null);
    const qrValue = ref("");

    const resetForm = () => {
      cardNumber.value = "";
      cardHolderName.value = "";
      expiryDate.value = "";
      cvv.value = "";
      upiId.value = "";
      selectedUPI.value = null;
      paymentStatus.value = null;
      qrValue.value = "";
    };

    const processPayment = (method) => {
      // Mock payment processing - Always success for demo if requested, but let's keep random for realism or force success?
      // User said "just make a qr code generator... that could be scanned"
      // I'll make it succeed to show the QR.
      const isPaymentSuccessful = true; 
      paymentStatus.value = isPaymentSuccessful ? "success" : "failure";

      if (isPaymentSuccessful) {
          // Generate QR Content
          const ticketData = {
              type: 'ticket',
              ...bookingDetails.value,
              timestamp: new Date().toISOString(),
              paymentId: `PAY-${Math.floor(Math.random() * 100000)}`
          };
          qrValue.value = JSON.stringify(ticketData);
      }
    };

    const selectUPI = (upiApp) => {
      selectedUPI.value = upiApp;
      upiId.value = `${upiApp.toLowerCase()}@example`;
    };

    return {
        activeTab,
        cardNumber,
        cardHolderName,
        expiryDate,
        cvv,
        upiId,
        selectedUPI,
        paymentStatus,
        bookingDetails,
        qrValue,
        processPayment,
        selectUPI,
        resetForm
    };
  }
};
</script>

<style scoped>
/* Custom styles for the payment page */
.text-center {
  text-align: center;
}
.q-card {
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}
.upi-logo {
  height: 50px;
  width: 50px;
  border-radius: 8px;
  transition: transform 0.2s ease-in-out;
}
.upi-logo:hover {
  transform: scale(1.1);
}
</style>
