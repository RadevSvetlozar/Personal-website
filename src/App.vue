<script setup>
import Header from "./components/Header.vue";
import Footer from "./components/Footer.vue";
import Main from "./views/Main.vue";
import Education from "./views/Education.vue";
import Quantities from "./views/Qualities.vue";
import Projects from "./views/Projects.vue";
import Certificates from "./views/Certificates.vue";
</script>

<template>
  <v-app theme="dark"> <!-- Пускаме вградения Dark Mode на Vuetify -->
    <div class="site-wrapper">
      <Header />
      <Main />
      <Projects />
      <Education />
      <Quantities />
      <Certificates />
      <Footer />
    </div>
  </v-app>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap');

html {
  scroll-behavior: smooth;
}

body, .v-application {
  font-family: 'Plus Jakarta Sans', sans-serif !important;
  background-color: #0B0F17 !important; /* Дълбоко технологично черно */
}

.site-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}
</style>
