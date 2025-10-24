<template>
  <div class="page">
    <HeaderComponent />
    <BreadCrumb/>
    <CourseBanner />
    <CourseLayout/>
    <CourseDetails/>
    <FooterComponent />
  </div>
</template>

<script setup>
import HeaderComponent from './components/TheHeader.vue'
import BreadCrumb from './components/BreadCrumb.vue'
import CourseBanner from './components/CourseBanner.vue'
import CourseLayout from './components/CourseLayout.vue'
import CourseDetails from './components/CourseDetails.vue'
import FooterComponent from './components/TheFooter.vue';



</script>

<style scoped>
.page {
  font-family: Arial, sans-serif;
  color: #333;
  margin: 0;
  padding: 0;
}
</style>
