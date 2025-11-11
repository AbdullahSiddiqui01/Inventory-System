<template>
  <div class="text-center mb-12 px-4 sm:px-8">
    <h2 class="text-[#374D65] font-bold mb-8 text-lg sm:text-2xl">
      Setup Your Company's Inventory Management / Buying System in 3 Steps
    </h2>

    <div class="flex flex-col sm:flex-row items-center max-w-4xl mx-auto relative">
      <template v-for="(step, index) in steps" :key="index">
        <!-- Step Circle & Label -->
        <div class="flex flex-col items-center relative z-10 flex-shrink-0">
         <div
  @click="$emit('stepClick', index + 1)"
  :class="[
    'w-14 h-14 flex items-center justify-center rounded-full border-2 cursor-pointer transition-all duration-300',
    (index + 1) === currentStep
      // 1. CURRENT STEP (Active)
      ? 'bg-[#467DA2] border-[#467DA2] text-white shadow-lg hover:bg-[#3B6B8A]' 
      // 2. COMPLETED STEP (Past)
      : (index + 1) < currentStep
      ? 'bg-[#467DA2] border-[#467DA2] text-white opacity-75' 
      // 3. FUTURE STEP (Inactive)
      : 'bg-gray-100 border-gray-300 text-gray-600'
  ]"
>
  <component :is="step.icon" class="w-6 h-6"></component>
</div>
          <p class="text-sm mt-2 text-center font-medium">{{ step.name }}</p>
        </div>

        <!-- Horizontal connector line (desktop only, centered with circles) -->
        <div
          v-if="index < steps.length - 1"
          class="hidden sm:flex flex-1 relative"
        >
          <!-- Base gray line -->
          <div class="h-1 w-full bg-gray-300 rounded-full absolute top-1/2 left-0 -translate-y-1/2"></div>
          <!-- Progress overlay line -->
         <div
  class="h-1 bg-[#467DA2] rounded-full absolute top-1/2 left-0 -translate-y-1/2 transition-all duration-500"
  :style="{ width: currentStep > index + 1 ? '100%' : '0%' }"
></div>
</div>

        <!-- Vertical connector line for mobile -->
        <div
          v-if="index < steps.length - 1"
          class="flex sm:hidden w-1 h-12 mx-auto mt-2 rounded-full transition-colors duration-300"
          :class="(index + 1) < currentStep ? 'bg-green-500' : 'bg-gray-300'"
        ></div>
      </template>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from "vue";
import { BuildingOffice2Icon, UserGroupIcon, DocumentCheckIcon } from "@heroicons/vue/24/outline";

defineProps({
  currentStep: Number,
});

const steps = [
  { name: "Company Details", icon: BuildingOffice2Icon },
  { name: "Add Users", icon: UserGroupIcon },
  { name: "Submit for Approval", icon: DocumentCheckIcon },
];
</script>

<style scoped>
/* Smooth transition for overlay lines */
div[style] {
  transition: width 0.5s ease-in-out;
}
</style>
