<template>
  <div class="registration-page min-h-screen bg-gray-100 flex flex-col">
    <!-- Header -->
    <AppHeader />

    <!-- Main Content -->
    <div class="flex-1 max-w-6xl w-full mx-auto my-10 px-4 sm:px-6 lg:px-8">
      <!-- Progress Tracker -->
      <ProgressTracker :currentStep="currentStep" @stepClick="goToStep" />

      <!-- Step 1: Company Details -->
      <div
        v-if="currentStep === 1"
        id="company-details"
        class="form-card bg-white rounded-xl shadow-md p-6 sm:p-10 mb-8"
      >
        <CompanyDetailsForm v-model:data="formData" />
      </div>

      <!-- Step 2: Add Users -->
      <div
        v-if="currentStep === 2"
        id="add-users"
        class="form-card bg-white rounded-xl shadow-md p-6 sm:p-10 mb-8"
      >
        <Adduser v-model:data="formData" />
      </div>

      <!-- Step 3: Submit for Approval -->
      <div
        v-if="currentStep === 3"
        id="submit-approval"
        class="form-card bg-white rounded-xl shadow-md p-6 sm:p-10 mb-8 text-center"
      >
        <h3 class="text-xl sm:text-2xl font-semibold text-gray-800 mb-2">Submit for Approval</h3>
        <p class="text-gray-500 mb-6">Review and submit your company setup for approval.</p>
        <button
          class="bg-green-600 text-white px-6 py-2 rounded-md hover:bg-green-700 transition"
          @click="finalSubmit"
        >
          Submit
        </button>
      </div>
    </div>
<footer
  style="background-color: #467DA2;"
  class="text-gray-200 mt-auto py-6 w-full"
>
  <div
    class="max-w-6xl mx-auto flex flex-col sm:flex-row justify-between items-center px-4 sm:px-6 lg:px-8 w-full"
  >
    <div
      class="flex flex-wrap gap-4 sm:gap-6 w-full sm:w-auto mb-4 sm:mb-0"
    >
      <a href="#" class="hover:text-white text-sm">About Us</a>
      <a href="#" class="hover:text-white text-sm">Privacy Policy</a>
      <a href="#" class="hover:text-white text-sm">Terms of Use</a>
      <a href="#" class="hover:text-white text-sm">Contact</a>
    </div>

    <div class="flex gap-4 justify-end w-full sm:w-auto">
      <a href="#" class="hover:text-white">
        <img
          src="https://cdn-icons-png.flaticon.com/512/145/145807.png"
          alt="LinkedIn"
          class="w-5 h-5"
        />
      </a>
      <a href="#" class="hover:text-white">
        <img
          src="https://cdn-icons-png.flaticon.com/512/2111/2111463.png"
          alt="Instagram"
          class="w-5 h-5"
        />
      </a>
      <a href="#" class="hover:text-white">
        <img
          src="https://cdn-icons-png.flaticon.com/512/1384/1384060.png"
          alt="YouTube"
          class="w-5 h-5"
        />
      </a>
      <a href="#" class="hover:text-white">
        <img
          src="https://cdn-icons-png.flaticon.com/512/145/145802.png"
          alt="Facebook"
          class="w-5 h-5"
        />
      </a>
    </div>
  </div>
</footer>
  </div>
</template>

<script setup>
import { ref } from "vue";
import AppHeader from "../../components/layout/AppHeader.vue";
import ProgressTracker from "../../components/layout/ProgressTracker.vue";
import CompanyDetailsForm from "../../components/forms/CompanyDetailsForm.vue";
import Adduser from "../layout/Adduser.vue";

const currentStep = ref(1);

const formData = ref({
  companyName: "",
  pan: "",
  tan: "",
  cin: "",
  gst: "",
  name: "",
  email: "",
  mobile: "",
  website: "",
  address: "",
});

// Step navigation
const goToStep = (step) => {
  currentStep.value = step;
  const section = document.getElementById(
    step === 1 ? "company-details" : step === 2 ? "add-users" : "submit-approval"
  );
  section?.scrollIntoView({ behavior: "smooth" });
};

// Final submission
const finalSubmit = () => {
  alert("✅ Company registration submitted for approval!");
};
</script>

<style scoped>
/* Tailwind handles responsiveness and styling */
</style>
