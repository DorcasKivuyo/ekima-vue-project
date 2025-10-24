<template>
  --- <section class="course-details">
...
<p>{{ course.description }}</p>
 <button class="finish-btn" @click="finishCourse">Finish Course</button>
</section>
<div v-if="isFinished" class="finish-message">
    <h1>Thank You!</h1>
    <p>Welcome again.</p>
 </div>
</template>

<script setup>
import { ref } from 'vue'; // You need to import ref

// NEW STATE: Tracks whether the course is finished (initially false)
 const isFinished = ref(false); 

// NEW FUNCTION: Toggles the state to show the success message
 const finishCourse = () => {
    isFinished.value = true;
 };

// END OF ADDED FUNCTION
const course = {
  title: 'Volumetric Analysis',
  level: 'Form Three - Chemistry',
  description: 'Learn the principles and techniques of volumetric (titri-metric) analysis, common in chemistry labs.'
};
</script>

<style scoped>
.course-details {
  max-width: 800px;
  margin: 0 auto;
  padding: 24px 16px;
}
.course-details h2 {
  font-size: 2.4rem;
  margin-bottom: 0.5rem;
}
.course-details p {
  margin-bottom: 1rem;
  line-height: 1.6;
}
.start-btn {
  background-color: #0e4b6b;
  color: white;
  padding: 0.8rem 1.6rem;
  border: none;
  cursor: pointer;
  border-radius: 4px;
}
/* ADD THESE STYLES TO YOUR <style scoped> BLOCK */
.start-btn {
  /* ... existing styles ... */
  transition: background-color 0.3s ease; /* Ensure smooth transition */
}
.start-btn:hover {
    background-color: #1a6f95; /* A slightly darker blue on hover */
}
</style>
