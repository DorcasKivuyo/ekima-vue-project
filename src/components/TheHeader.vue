<template>
  <header class="navbar">
    <h2>Ekima Africa</h2>
    <nav>
      <a href="#">Home</a>
      <a href="#">Courses</a>
      <a href="#">About</a>
    </nav>
  </header>
</template>

<style scoped>
/* NOTE: We are moving the styles out of App.vue and into this component */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #222;
  color: white;
  padding: 1rem 2rem;
}

.navbar a {
  color: white;
  text-decoration: none;
  margin-left: 1rem;
}

.navbar h2 {
    /* Optional: Remove default margin for clean alignment */
    margin: 0;
}
</style>