<template>
  <div class="form-group upload-group">
    <!-- Label -->
    <label :for="id" class="form-label">
      {{ label }}
      <span v-if="required" class="required">*</span>
    </label>

    <div :class="['upload-row', { 'has-input': type === 'text-and-upload' }]">
      <!-- Optional text field (like PAN No, CIN No, etc.) -->
      <input
        v-if="type === 'text-and-upload'"
        type="text"
        :id="id"
        :placeholder="placeholder"
        :value="text"
        @input="$emit('update:text', $event.target.value)"
        class="text-input"
      />

      <!-- For Management Authorization (Download Sample Link) -->
      <div v-if="type === 'management-auth'" class="download-box">
        <a href="#" class="download-link">Download Sample</a>
      </div>

      <!-- Upload Section -->
      <div :class="['upload-box', { 'full-width': type !== 'text-and-upload' }]">
        <div v-if="type === 'text-and-upload' || type === 'management-auth'" class="file-info">
          <span class="pdf-icon">📄</span>
          <small class="file-type-text">{{ fileTypeHint || fileNote }}</small>
        </div>

        <!-- Upload Button -->
        <label class="upload-label" :for="fileId">
          <span class="upload-btn">{{ uploadButtonText }}</span>
        </label>
        <input
          type="file"
          :id="fileId"
          @change="handleFileUpload"
          class="file-input-hidden"
        />
      </div>
    </div>

    <!-- Notes -->
    <small v-if="note" class="bottom-note">{{ note }}</small>
    <small v-if="fileNote && type !== 'text-and-upload'" class="bottom-note file-note">
      {{ fileNote }}
    </small>
  </div>
</template>

<script setup>
import { defineProps, defineEmits, computed } from "vue";

const props = defineProps({
  label: String,
  text: [String, Number],
  file: File,
  placeholder: String,
  note: String,
  fileNote: String,
  fileTypeHint: String,
  required: Boolean,
  type: {
    type: String,
    default: "text-and-upload", // Options: 'text-and-upload', 'single-upload', 'management-auth'
  },
});

const emit = defineEmits(["update:text", "update:file"]);

const id = computed(() => `upload-text-${props.label.replace(/\s/g, "-").toLowerCase()}`);
const fileId = computed(() => `upload-file-${props.label.replace(/\s/g, "-").toLowerCase()}`);

const uploadButtonText = computed(() => {
  return props.file ? "File Selected" : "Upload";
});

const handleFileUpload = (event) => {
  const file = event.target.files[0];
  emit("update:file", file);
  event.target.value = "";
};
</script>

<style scoped>
/* ======= Layout ======= */
.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 24px;
  position: relative;
}

.form-label {
  font-weight: 600;
  color: #333;
  font-size: 0.9rem;
  margin-bottom: 6px;
}

.required {
  color: red;
}

.upload-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

/* ======= Text Field ======= */
.text-input {
  flex-grow: 1;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.95rem;
  transition: border-color 0.2s;
}

.text-input:focus {
  border-color: #0078d7;
  outline: none;
}

/* ======= Upload Box ======= */
.upload-box {
  display: flex;
  align-items: center;
  gap: 6px;
}

.full-width {
  width: 100%;
  justify-content: flex-end;
}

.file-info {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 0.75rem;
  color: #666;
}

.pdf-icon {
  color: red;
  font-size: 1rem;
  line-height: 1;
}

.file-type-text {
  font-size: 0.7rem;
  color: #777;
  white-space: nowrap;
}

/* ======= Upload Button ======= */
.upload-btn {
  background-color: #fff;
  color: #0078d7;
  border: 1px solid #0078d7;
  border-radius: 4px;
  padding: 6px 14px;
  font-size: 0.85rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.upload-btn:hover {
  background-color: #0078d7;
  color: #fff;
}

.file-input-hidden {
  display: none;
}

/* ======= Download Sample ======= */
.download-box {
  flex-grow: 1;
  text-align: left;
}

.download-link {
  color: #0078d7;
  font-size: 0.85rem;
  text-decoration: underline;
  cursor: pointer;
}

/* ======= Notes ======= */
.bottom-note {
  font-size: 0.75rem;
  color: #777;
  margin-top: 4px;
}

.file-note {
  margin-top: 2px;
  color: #555;
}

/* ======= Responsive ======= */
@media (max-width: 768px) {
  .upload-row {
    flex-direction: column;
    align-items: flex-start;
  }
  .full-width {
    justify-content: flex-start;
    width: 100%;
  }
  .text-input {
    width: 100%;
  }
}
</style>
