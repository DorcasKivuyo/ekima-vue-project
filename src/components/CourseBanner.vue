<template>
    <section class="hero">
        <h1>Volumetric Analysis</h1>
        <p>Form Three -Chemistry</p>
        <button @click="scrollToVideo">Start Course</button>
    </section>
    </template>
    <script setup>
const scrollToVideo = () => {
    // We target the iframe that has the ID "fyorIthEisA?si=p7t_giXc-l-h9Sq4" (from CourseLayout.vue)
    const videoElement = document.getElementById('fyorIthEisA?si=p7t_giXc-l-h9Sq4');
    
    if (videoElement) {
        // Scroll smoothly to the position of the video element
        videoElement.scrollIntoView({
            behavior: 'smooth',
            // 'start' aligns the top edge of the element with the top of the viewport
            block: 'start'
        });
    }
};
</script>

    <style scoped>
.hero{
text-align: center;
padding: 4rem 1rem;
background-color: #f4f4f4;
}
.hero h1{
    font-size: 2rem;
    margin-bottom: 0.5rem;
}

.hero button {
    margin-top: 1rem;
    background-color: #222;
    color: white;
    border: none;
    padding: 0.7rem 1.5rem;
    cursor: pointer;
}
</style>