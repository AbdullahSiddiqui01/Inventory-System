<template>
  
</template>

<script setup>
import { defineEmits } from 'vue';

defineEmits(['back', 'next']);
</script>

<style scoped>
.form-navigation {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: 30px;
}

.nav-button {
  padding: 10px 30px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  font-size: 1em;
  transition: background-color 0.2s, border-color 0.2s;
}

.back-button {
  background-color: white;
  color: #555; /* Subtle color matching the image */
  border: 1px solid #ccc;
}

.next-button {
  background-color: #007bff;
  color: white;
  border: 1px solid #007bff;
}

.next-button:hover {
  background-color: #0069d9;
}

.arrow {
    margin-left: 5px;
}
</style>