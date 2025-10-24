<template>
  <section class="course-details">
    <h2>{{ course.title }}</h2>
    <p><strong>Level:</strong> {{ course.level }}</p>
    <p>{{ course.description }}</p>
    <button class="start-btn">Start Course</button>
  </section>
</template>

<script setup>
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
</style>
