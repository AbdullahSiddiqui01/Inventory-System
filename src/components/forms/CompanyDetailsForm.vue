<template>
  <div class="min-h-screen flex flex-col items-center py-10 px-2 sm:px-4">
    <!-- Form Card -->
    <div
      class="w-full max-w-full sm:max-w-3xl md:max-w-5xl lg:max-w-6xl bg-white rounded-2xl shadow-md p-4 sm:p-6 md:p-8 border border-gray-200"
    >
      <!-- Heading with Icon -->
      <div class="flex flex-col sm:flex-row items-start sm:items-center space-y-2 sm:space-y-0 sm:space-x-3 mb-4">
      <svg
  xmlns="http://www.w3.org/2000/svg"
  fill="none"
  viewBox="0 0 24 24"
  stroke-width="1.5"
  stroke="currentColor"
  class="w-7 h-7 text-[#467DA2] mt-1 flex-shrink-0"
>
  <path stroke-linecap="round" stroke-linejoin="round" d="M3 21h18M4.5 3h15v18h-15V3zm4.5 4.5h6v3h-6v-3z" />
</svg>
        <div class="flex flex-col sm:flex-row items-start sm:items-center gap-4 w-full px-0 sm:px-0">
          <div class="flex-1 min-w-0">
           <h3 style="color: #467DA2;" class="text-xl sm:text-2xl font-semibold">
  Company Details
</h3>
            <p class="text-gray-500 mt-1 text-sm sm:text-base">
              Adding your company's details is a mandatory step in registering your company.
            </p>
          </div>
        </div>
      </div>

      <!-- Divider -->
      <div class="w-full border-b-4 border-black mt-2 sm:mt-4 mb-4 sm:mb-6"></div>

      <!-- Form -->
      <form @submit.prevent="handleSubmit" class="space-y-6 md:space-y-0 md:grid md:grid-cols-2 md:gap-8">
        <!-- LEFT SIDE -->
        <div class="space-y-4">
          <!-- Registered Company Name -->
          <div class="flex flex-col md:flex-row md:items-center w-full mt-6 md:mt-8">
            <label class="w-full md:w-1/3 text-gray-700 font-medium mb-1 md:mb-0 md:text-right">
              Registered Company Name <span class="text-red-500">*</span>
            </label>
            <div class="w-full md:w-2/3 md:ml-4 flex flex-col">
              <input
                v-model="form.companyName"
                type="text"
                placeholder="F5 InfoTech"
                class="w-full border-2 border-green-500 text-green-700 rounded-md px-3 py-2 focus:ring-2 focus:ring-green-500 focus:outline-none"
                required
              />
              <p class="text-xs text-gray-500 mt-1">
                The name entered here will be used as the company’s registered name on all official documents.
              </p>
            </div>
          </div>

          <!-- Website -->
          <div class="flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-3 mt-6 w-full">
            <label class="w-full sm:w-1/3 text-left sm:text-right font-medium text-gray-700">
              Website URL
            </label>
            <input
              v-model="form.website"
              type="text"
              placeholder="E.g. www.f5infotech.com"
              class="w-full sm:flex-1 border border-black text-black rounded-md px-3 py-2 focus:ring-2 focus:ring-black focus:outline-none"
            />
          </div>

          <!-- Your Name -->
          <div class="flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-4 mt-6 w-full">
            <label class="w-full sm:w-1/3 text-left sm:text-right font-medium text-gray-700 mb-1 sm:mb-0">
              Your Name <span class="text-red-500">*</span>
            </label>
            <input
              v-model="form.name"
              type="text"
              placeholder="Enter your name"
              class="w-full sm:w-2/3 border border-black text-black rounded-md px-3 py-2 focus:ring-2 focus:ring-black focus:outline-none"
              required
            />
          </div>

          <!-- Email -->
          <div class="flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-4 mt-6 w-full">
            <label class="w-full sm:w-1/3 text-left sm:text-right font-medium text-gray-700 mb-1 sm:mb-0">
              Your Email <span class="text-red-500">*</span>
            </label>
            <div class="w-full sm:w-2/3 flex flex-col">
              <input
                v-model="form.email"
                type="email"
                placeholder="Enter your email"
                class="w-full border border-black text-black rounded-md px-3 py-2 focus:ring-2 focus:ring-black focus:outline-none"
                required
              />
              <p class="text-xs text-gray-500 mt-1">
                The email entered here will be used for all official communication and verification purposes.
              </p>
            </div>
          </div>

          <!-- Mobile Number -->
          <div class="flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-4 mt-6 w-full">
            <label class="w-full sm:w-1/3 text-left sm:text-right font-medium text-gray-700 mb-1 sm:mb-0">
              Your Mobile No. <span class="text-red-500">*</span>
            </label>
            <div class="w-full sm:w-2/3 flex flex-col">
              <input
                v-model="form.mobile"
                type="text"
                placeholder="Enter your mobile number"
                class="w-full border border-black text-black rounded-md px-3 py-2 focus:ring-2 focus:ring-black focus:outline-none"
                required
              />
              <p class="text-xs text-gray-500 mt-1">
                The above mobile number will be treated as the company's admin number and will be used for the registration process.
              </p>
            </div>
          </div>

          <!-- Billing Address -->
          <div class="flex flex-col sm:flex-row sm:items-start gap-2 sm:gap-4 mt-6 w-full">
            <label class="w-full sm:w-1/3 text-left sm:text-right font-medium text-gray-700 mb-1 sm:mb-0 mt-1 sm:mt-2">
              Billing Address
            </label>
            <textarea
              v-model="form.billingAddress"
              placeholder="Enter full billing address"
              rows="4"
              class="w-full sm:w-2/3 border border-black text-black rounded-md px-3 py-2 focus:ring-2 focus:ring-black focus:outline-none resize-none"
            ></textarea>
          </div>
        </div>

        <!-- RIGHT SIDE -->
        <div class="space-y-4">
          <!-- PAN -->
          <div class="flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-3 mt-6 w-full">
            <label class="w-full sm:w-1/3 text-left sm:text-right font-medium text-gray-700 mb-1 sm:mb-0">
              PAN No.<span class="text-red-500">*</span>
            </label>
            <div class="flex flex-col sm:flex-row w-full sm:w-2/3 items-start sm:items-center gap-2">
              <input
                v-model="form.pan"
                type="text"
                placeholder="Enter PAN no."
                class="w-full sm:flex-1 border border-black text-black rounded-md px-3 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none"
                required
              />
              <img
                src="https://upload.wikimedia.org/wikipedia/commons/8/87/PDF_file_icon.svg"
                alt="PDF icon"
                class="w-10 h-10 cursor-pointer hover:scale-105 transition-transform"
              />
            </div>
          </div>
<div class="flex flex-col sm:flex-row sm:items-start gap-2 sm:gap-3 mt-6 w-full">
  <!-- Label -->
  <label class="w-full sm:w-1/3 text-left sm:text-right font-medium text-gray-700 mb-1 sm:mb-0">
    TAN No.<span class="text-red-500">*</span>
  </label>

  <!-- Input + Button + Description -->
  <div class="flex flex-col w-full sm:w-2/3 gap-1">
    <div class="flex flex-col sm:flex-row gap-2 sm:gap-3 w-full">
      <input
        v-model="form.tan"
        type="text"
        placeholder="Enter TAN no."
        class="w-full border border-black text-black rounded-md px-3 py-2 text-base focus:ring-2 focus:ring-black focus:outline-none"
      />
      <button
        class="w-full sm:w-auto border border-blue-600 text-blue-600 bg-white px-4 py-2 rounded-full text-sm font-medium hover:bg-blue-50 transition"
      >
        Upload
      </button>
    </div>

    <!-- Description directly under input -->
    <p class="text-xs sm:text-sm text-gray-600 mt-1">
      TAN: Tax Deduction Account Number of the company
    </p>
  </div>
</div>


 

          <!-- CIN -->
          <div class="flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-3 mt-6 w-full">
            <label class="w-full sm:w-1/3 text-left sm:text-right font-medium text-gray-700 mb-1 sm:mb-0">
              CIN No.<span class="text-red-500">*</span>
            </label>
            <div class="flex flex-col sm:flex-row w-full sm:w-2/3 items-start sm:items-center gap-2">
              <input
                v-model="form.cin"
                type="text"
                placeholder="Enter CIN no."
                class="w-full sm:flex-1 border border-black text-black rounded-md px-3 py-2 focus:ring-2 focus:ring-black focus:outline-none"
                required
              />
              <button class="w-full sm:w-auto border border-blue-600 text-blue-600 bg-white px-4 py-1 rounded-full text-sm font-medium hover:bg-blue-50 transition">
                Upload
              </button>
            </div>
          </div>

          <!-- GST -->
          <div class="flex flex-col md:flex-row md:items-center gap-3 mt-6 w-full">
            <label class="w-full md:w-1/3 text-left md:text-right font-medium text-gray-700 mt-1 md:mt-0">
              GST No.<span class="text-red-500 ml-1">*</span>
            </label>
            <div class="flex flex-col sm:flex-row w-full md:w-2/3 items-start sm:items-center gap-2 mt-2 md:mt-0">
              <input
                v-model="form.gst"
                type="text"
                placeholder="Enter GST no."
                class="w-full sm:flex-1 border border-black text-black rounded-md px-3 py-2 focus:ring-2 focus:ring-black focus:outline-none"
                required
              />
              <button class="w-full sm:w-auto border border-blue-600 text-blue-600 bg-white px-4 py-2 rounded-full text-sm font-medium hover:bg-blue-50 transition">
                Upload
              </button>
            </div>
          </div>

          <!-- Cancelled Cheque -->
          <div class="flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-3 mt-6 w-full">
            <label class="w-full sm:w-1/3 font-medium text-gray-700 mb-1 sm:mb-0">Cancelled Cheque <span class="text-red-500">*</span></label>
            <button class="w-full sm:w-auto border border-blue-600 text-blue-600 bg-white px-4 py-1 rounded-full text-sm font-medium hover:bg-blue-50 transition">
              Upload
            </button>
          </div>
<!-- Company Registration Certificate -->
<div class="flex flex-col sm:flex-row sm:items-start gap-4 mt-6 w-full">
  <!-- Label Section -->
  <div class="w-full sm:w-1/3">
    <div class="flex items-center whitespace-nowrap">
      <span class="font-medium text-gray-700">
        Company Registration Certificate
      </span>
      <span class="text-red-500 ml-1">*</span>
    </div>
    <span class="text-sm text-gray-500 block mt-1">
      (Only PDF format is allowed)
    </span>
  </div>

  <!-- Upload Button -->
  <div class="w-full sm:w-2/3 flex justify-start sm:justify-end mt-2 sm:mt-0">
    <button
      class="border border-blue-600 text-blue-600 bg-white px-6 py-2 rounded-full text-sm font-medium hover:bg-blue-50 transition"
    >
      Upload
    </button>
  </div>
</div>


          <!-- Management Authorization -->
          <div class="flex flex-col md:flex-row md:items-center gap-4 mt-10 w-full">
            <div class="w-full md:w-1/2 text-left md:text-right">
              <label class="font-medium text-gray-700 block">Management Authorization<span class="text-red-500">*</span></label>
              <a href="#" class="text-blue-600 text-sm hover:underline break-words mt-1 block">Download Sample</a>
            </div>
            <div class="flex flex-col sm:flex-row items-center gap-3 w-full md:w-1/2 mt-2 md:mt-0 justify-start">
              <img src="https://upload.wikimedia.org/wikipedia/commons/8/87/PDF_file_icon.svg" alt="PDF icon" class="w-12 h-12 flex-shrink-0"/>
              <button type="button" class="w-full sm:w-auto border border-blue-600 text-blue-600 bg-white px-4 py-2 rounded-full text-sm font-medium hover:bg-blue-50 transition">
                Upload
              </button>
            </div>
          </div>
        </div>
      </form>

      <!-- Buttons Section -->
      <div class="flex flex-col sm:flex-row items-center justify-center mt-12 w-full px-0 space-y-2 sm:space-y-0 sm:space-x-3">
  <!-- Back Button -->
<button
  type="button"
  style="border-color: #467DA2; color: #467DA2;"
  class="w-full sm:w-auto px-6 py-2 border bg-white rounded-md font-medium transition hover:bg-[#F0F5F8]"
>
  Back
</button>

  <!-- Next Button -->
 <button
  type="submit"
  @click="handleSubmit"
  style="background-color: #467DA2;"
  class="w-full sm:w-auto px-6 py-2 text-white rounded-md font-medium flex items-center justify-center gap-2 transition hover:bg-[#3B6B8A]"
>
  <span>Next</span>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    class="w-4 h-4"
    fill="none"
    viewBox="0 0 24 24"
    stroke="currentColor"
  >
    <path
      stroke-linecap="round"
      stroke-linejoin="round"
      stroke-width="2"
      d="M9 5l7 7-7 7"
    />
  </svg>
</button>
</div>

<p class="text-gray-600 text-sm font-medium text-center mt-4 px-2 sm:px-0">
  Check the entered information before proceeding in the next part of the form
</p>
</div>
  </div>
</template>

<script setup>
import { reactive } from "vue";

const form = reactive({
  companyName: "",
  website: "",
  name: "",
  email: "",
  mobile: "",
  billingAddress: "",
  pan: "",
  tan: "",
  cin: "",
  gst: "",
});

const handleSubmit = () => {
  alert("Form submitted successfully!");
};
</script>
