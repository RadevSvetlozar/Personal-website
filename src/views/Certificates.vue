<script setup>
import { reactive } from "vue";

const certificates = reactive([
  { text: "Programming Basics with C#", date: "October 2019", icon: "mdi-language-csharp", color: "#178600" },
  { text: "C# Fundamentals", date: "January 2020", icon: "mdi-language-csharp", color: "#178600" },
  { text: "Databases Basics - MS SQL Server", date: "May 2020", icon: "mdi-database", color: "#007acc" },
  { text: "C# Advanced", date: "May 2020", icon: "mdi-language-csharp", color: "#178600" },
  { text: "Entity Framework Core", date: "June 2020", icon: "mdi-layers-outline", color: "#512bd4" },
  { text: "C# OOP", date: "June 2020", icon: "mdi-language-csharp", color: "#178600" },
  { text: "C# Web Basics", date: "September 2020", icon: "mdi-web", color: "#178600" },
  { text: "ASP.NET Core", date: "October 2020", icon: "mdi-microsoft-visualstudio", color: "#512bd4" },
  { text: "JS Advanced", date: "January 2021", icon: "mdi-language-javascript", color: "#f7df1e" },
]);

const courses = ["WPF Essentials", "VueJS", "Angular", "ExpressJS", "HTML & CSS"];
</script>

<template>
  <section id="certificates" class="py-15">
    <h2 class="text-h3 font-weight-black mb-10 text-center">Сертификати & Курсове</h2>

    <v-row>
      <v-col cols="12" md="8">
        <v-row>
          <v-col v-for="(cert, i) in certificates" :key="i" cols="12" sm="6">
            <v-card color="#161b22" class="pa-4 border border-neutral-800 rounded-lg cert-card transition-all" elevation="2">
              <div class="d-flex align-center">
                <v-avatar color="#0b0f17" rounded="lg" size="48" class="mr-4">
                  <v-icon :icon="cert.icon" :color="cert.color" size="28"></v-icon>
                </v-avatar>
                <div>
                  <h4 class="text-body-1 font-weight-bold text-white leading-tight mb-1">{{ cert.text }}</h4>
                  <span class="text-caption text-grey">{{ cert.date }}</span>
                </div>
              </div>
            </v-card>
          </v-col>
        </v-row>
      </v-col>

      <v-col cols="12" md="4">
        <v-card color="#161b22" class="pa-6 border border-neutral-800 rounded-xl sticky-panel">
          <h3 class="text-h5 font-weight-bold mb-4 text-neon">Допълнителни технологии</h3>
          <p class="text-grey text-body-2 mb-6">Технологии и фреймуърци, през които съм преминал чрез специализирани курсове:</p>

          <div class="d-flex flex-wrap gap-2">
            <v-chip v-for="course in courses" :key="course" color="#00ff88" variant="tonal" class="font-weight-medium">
              {{ course }}
            </v-chip>
          </div>
        </v-card>
      </v-col>
    </v-row>
  </section>
</template>

<style scoped>
.text-neon { color: #00ff88; }
.gap-2 { gap: 8px; }

/* Ефект при посочване на сертификат */
.cert-card:hover {
  transform: translateY(-4px);
  border-color: #00ff88 !important;
  box-shadow: 0 4px 20px rgba(0, 255, 136, 0.1) !important;
}

.transition-all {
  transition: all 0.3s ease-in-out;
}

@media (min-width: 960px) {
  .sticky-panel {
    position: sticky;
    top: 100px;
  }
}
</style>
