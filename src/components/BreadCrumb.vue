<template>
  <div class="breadcrumb">
    <a href="#">Home</a> › 
    <a href="#">Chemistry</a> › 
    <a href="#">Form Three</a> › 
    <span>{{ courseTitle }}</span>
  </div>
</template>

<script setup>
const courseTitle = 'Volumetric Analysis';
</script>

<style scoped>
.breadcrumb {
  padding: 12px 24px;
  background: #f7f7f7;
  font-size: 0.9rem;
  color: #555;
}
.breadcrumb a {
  color: #0e4b6b;
  text-decoration: none;
}
.breadcrumb span {
  color: #333;
}
</style>
