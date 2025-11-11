<template>
  <div class="min-h-screen bg-white flex flex-col items-center py-10 px-2 sm:px-4">
  
    <!-- Main Container -->
    <div class="w-full max-w-5xl bg-white rounded-2xl shadow-md border border-gray-200 p-4 sm:p-6 md:p-8 flex flex-col justify-between">

      <!-- Title & Avatar -->
      <div class="flex flex-col sm:flex-row items-start sm:items-center gap-3 mb-4">
        <img
          src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png"
          alt="avatar"
          class="w-10 h-10 rounded-full border border-[#374D65]"
        />
        <h2 class="text-2xl sm:text-3xl font-semibold text-[#374D65] truncate">Add Users</h2>
      </div>

      <!-- Description -->
      <p class="text-gray-600 text-left text-sm sm:text-base mb-6 px-2 sm:px-6 md:px-10">
        Define users as
        <span class="font-semibold text-[#374D65]">Buyers</span>,
        <span class="font-semibold text-[#374D65]">Sellers</span>,
        <span class="font-semibold text-[#374D65]">Billers</span>, and
        <span class="font-semibold text-[#374D65]">Viewers</span> to manage your company.
      </p>

      <!-- Divider -->
      <div class="border-t-4 border-[#374D65] w-full mb-8"></div>

      <!-- Roles Section -->
      <div class="flex flex-wrap justify-center items-center gap-4 md:gap-6 my-8 px-2 sm:px-10">
        <div v-for="role in roles" :key="role.label"
             :class="`flex flex-col items-center p-2 sm:p-3 w-24 sm:w-28 md:w-32 h-24 sm:h-28 md:h-32 rounded-xl transition cursor-pointer ${role.active ? 'border-2 border-blue-600 shadow-md bg-blue-50' : 'hover:scale-105'} `">
          <img :src="role.src"
               :alt="role.label"
               :class="`w-12 sm:w-16 md:w-20 h-12 sm:h-16 md:h-20 rounded-full border ${role.active ? 'border-blue-600' : 'border-[#374D65]'} `"/>
          <p :class="`text-xs sm:text-sm md:text-base mt-1 sm:mt-2 font-medium text-center ${role.active ? 'text-blue-700 font-semibold' : 'text-[#374D65]'}`">
            {{ role.label }}
          </p>
        </div>
      </div>

      <!-- Empty State -->
      <div class="text-center mt-4 px-2 sm:px-0">
        <p class="text-[#374D65] font-semibold text-base sm:text-lg md:text-xl">No users added.</p>
        <p class="text-gray-500 text-xs sm:text-sm md:text-base mt-1">Start by adding a new user.</p>
      </div>

      <!-- Add User Button -->
      <div class="flex justify-center mt-6 sm:mt-8 px-2 sm:px-0">
        <button @click="showModal = true"
                class="flex items-center gap-2 border border-blue-600 text-blue-600 bg-white px-3 sm:px-6 py-2 sm:py-3 rounded-full font-medium shadow-sm hover:bg-blue-600 hover:text-white transition duration-200 text-sm sm:text-base md:text-base">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-4 sm:w-5 h-4 sm:h-5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15"/>
          </svg>
          Add a User
        </button>
      </div>

      <!-- Display Added Users -->
      <div v-if="users.length" class="mt-6 sm:mt-8 space-y-4 px-2 sm:px-0">
        <h3 class="text-base sm:text-lg md:text-xl font-semibold text-[#374D65] mb-2">Added Users</h3>
        <div v-for="(user, index) in users" :key="index"
             class="border border-gray-300 rounded-xl p-3 sm:p-4 md:p-6 bg-white shadow-sm w-full">
          <p class="text-xs sm:text-sm md:text-base"><strong>Full Name:</strong> {{ user.name }}</p>
          <p class="text-xs sm:text-sm md:text-base"><strong>Mobile:</strong> {{ user.mobile }}</p>
          <p class="text-xs sm:text-sm md:text-base"><strong>Email:</strong> {{ user.email }}</p>
          <p class="text-xs sm:text-sm md:text-base"><strong>Role:</strong> {{ user.role }}</p>
          <p class="text-xs sm:text-sm md:text-base"><strong>Profile:</strong> {{ user.profile.join(', ') }}</p>
          <p class="text-gray-500 text-[10px] sm:text-xs md:text-sm mt-1">Select the appropriate roles for this user to manage access and permissions.</p>
        </div>
      </div>
    </div>

    <!-- Modal -->
    <transition name="fade">
      <div v-if="showModal" class="fixed inset-0 bg-black/40 backdrop-blur-sm flex items-center justify-center z-50 px-2 sm:px-6"
           @click.self="closeModal">
        <div class="bg-white rounded-2xl shadow-xl w-full max-w-md sm:max-w-3xl mx-auto p-4 sm:p-6 md:p-8 relative">

          <!-- Close -->
          <button @click="closeModal" class="absolute top-3 sm:top-4 right-3 sm:right-4 text-gray-400 hover:text-gray-700 text-xl sm:text-2xl font-bold">&times;</button>

          <!-- Header -->
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 sm:gap-4 mb-4 sm:mb-6">
            <h3 class="text-lg sm:text-xl md:text-2xl font-semibold text-[#374D65] truncate">Add New User</h3>
            <p class="text-gray-600 text-xs sm:text-sm md:text-base flex-1">Fill out the details below to add a new user to your company account.</p>
          </div>

          <!-- Divider -->
          <div class="w-full border-t border-gray-300 mb-4 sm:mb-6"></div>

          <!-- Form -->
          <form @submit.prevent="handleSubmit" class="space-y-4 sm:space-y-6">

            <!-- Full Name & Mobile -->
            <div class="flex flex-col sm:flex-row gap-2 sm:gap-4">
              <div class="flex flex-col sm:flex-row items-start sm:items-center flex-1 gap-1 sm:gap-2">
                <label class="text-gray-700 font-medium w-full sm:w-32 text-xs sm:text-sm md:text-base">Full Name <span class="text-red-500">*</span></label>
                <input v-model="newUser.name" type="text" placeholder="Enter Full Name" required class="flex-1 p-2 sm:p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none text-xs sm:text-sm md:text-base"/>
              </div>
              <div class="flex flex-col sm:flex-row items-start sm:items-center flex-1 gap-1 sm:gap-2">
                <label class="text-gray-700 font-medium w-full sm:w-32 text-xs sm:text-sm md:text-base">Mobile <span class="text-red-500">*</span></label>
                <input v-model="newUser.mobile" type="tel" placeholder="Enter Mobile Number" required class="flex-1 p-2 sm:p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none text-xs sm:text-sm md:text-base"/>
              </div>
            </div>

            <!-- Email & Role -->
            <div class="flex flex-col sm:flex-row gap-2 sm:gap-4">
              <div class="flex flex-col sm:flex-row items-start sm:items-center flex-1 gap-1 sm:gap-2">
                <label class="text-gray-700 font-medium w-full sm:w-32 text-xs sm:text-sm md:text-base">Email <span class="text-red-500">*</span></label>
                <input v-model="newUser.email" type="email" placeholder="Enter Email ID" required class="flex-1 p-2 sm:p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none text-xs sm:text-sm md:text-base"/>
              </div>
              <div class="flex flex-col sm:flex-row items-start sm:items-center flex-1 gap-1 sm:gap-2">
                <label class="text-gray-700 font-medium w-full sm:w-32 text-xs sm:text-sm md:text-base">Designation <span class="text-red-500">*</span></label>
                <input v-model="newUser.role" type="text" placeholder="Buyer / Seller / Biller / Viewer" required class="flex-1 p-2 sm:p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none text-xs sm:text-sm md:text-base"/>
              </div>
            </div>

            <!-- Profile -->
            <div class="flex flex-col sm:flex-row sm:items-start gap-2">
              <span class="text-gray-700 font-medium w-full sm:w-32 text-xs sm:text-sm md:text-base">Profile <span class="text-red-500">*</span></span>
              <div class="flex flex-wrap gap-2 sm:gap-4 flex-1">
                <label class="flex items-center gap-1 sm:gap-2 text-xs sm:text-sm md:text-base" v-for="profile in profiles" :key="profile">
                  <input type="checkbox" v-model="newUser.profile" :value="profile" class="h-4 w-4 sm:h-5 sm:w-5 text-blue-500 border-gray-300 rounded"/>
                  {{ profile }}
                </label>
              </div>
            </div>

           <div class="flex flex-col sm:flex-row items-center justify-center mt-8 sm:mt-10 gap-2 sm:gap-3">
  <button
    type="submit"
    class="w-full sm:w-auto px-4 sm:px-6 py-2 sm:py-3 border border-[#467DA2] text-[#467DA2] bg-white rounded-lg hover:bg-[#F0F5F8] transition text-sm sm:text-base md:text-base font-medium"
  >
    Save User
  </button>

</div>
<p class="text-gray-500 text-xs sm:text-sm md:text-base text-center sm:text-left">
    After saving, the user will be added to the system and can access the assigned roles.
  </p>

          </form>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref } from "vue";
import AppHeader from "../../components/layout/AppHeader.vue";

const showModal = ref(false);
const users = ref([]);
const newUser = ref({ name: "", mobile: "", email: "", role: "", profile: [] });

const roles = [
  { label: "Admin", src: "https://cdn-icons-png.flaticon.com/512/219/219969.png", active: false },
  { label: "Manager", src: "https://cdn-icons-png.flaticon.com/512/2922/2922510.png", active: true },
  { label: "Employee", src: "https://cdn-icons-png.flaticon.com/512/4140/4140048.png", active: false }
];

const profiles = ["Buyer", "Seller", "Biller", "Viewer"];

const closeModal = () => showModal.value = false;

const handleSubmit = () => {
  if (!newUser.value.profile.length) {
    alert("Please select at least one profile.");
    return;
  }
  users.value.push({ ...newUser.value });
  alert(`✅ User "${newUser.value.name}" added successfully!`);
  newUser.value = { name: "", mobile: "", email: "", role: "", profile: [] };
  showModal.value = false;
};
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active { transition: opacity 0.3s; }
.fade-enter-from,
.fade-leave-to { opacity: 0; }
</style>
