<template>
  <div class="accordion-item">
    
    <div class="accordion-header" @click="toggleOpen">
      <h4 class="note-title">{{ title }}</h4>
      
      <span class="accordion-icon">{{ isOpen ? '−' : '+' }}</span>
    </div>

    <div class="accordion-content" v-if="isOpen">
      <slot></slot>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// 1. Define Props: The title will be passed in from the parent component.
const props = defineProps({
  title: {
    type: String,
    required: true,
  },
});

// 2. Define State: This is the reactive variable that tracks the open/close status.
const isOpen = ref(false);

// 3. Define Method: This function runs when the header is clicked.
const toggleOpen = () => {
  isOpen.value = !isOpen.value; // Flips the boolean state (true becomes false, and vice-versa)
};
</script>

<style scoped>
.accordion-item {
  border: 1px solid #ddd;
  margin-bottom: 10px;
  border-radius: 4px;
  overflow: hidden; /* Keeps the content tidy */
}

.accordion-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 15px;
  background-color: #f8f8f8;
  cursor: pointer;
  user-select: none; /* Prevents text selection on click */
}

.note-title {
  margin: 0;
  font-size: 1rem;
  font-weight: 600;
  color: #333;
}

.accordion-icon {
  font-size: 1.5rem;
  font-weight: bold;
  line-height: 1; /* Aligns the icon nicely */
}

.accordion-content {
  padding: 15px;
  background-color: white;
  border-top: 1px solid #eee;
}

/* Optional: Style the content inside the slot (your notes) */
.accordion-content p {
    margin: 0 0 10px 0;
    line-height: 1.6;
    color: #444;
}
</style>