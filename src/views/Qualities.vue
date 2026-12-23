<script setup>
// Основен технологичен стек (с прогрес барове)
const techSkills = [
  { name: "Vue.js 3 / Nuxt 3", icon: "mdi-vuejs", color: "#42b883", value: 95 },
  { name: "JavaScript (ES6+) / Node.js", icon: "mdi-language-javascript", color: "#f7df1e", value: 90 },
  { name: "WordPress (Custom Development)", icon: "mdi-wordpress", color: "#21759b", value: 85 },
  { name: "ASP.NET Core / C#", icon: "mdi-language-csharp", color: "#178600", value: 80 },
  { name: "HTML5 & CSS3 (Tailwind / Vuetify)", icon: "mdi-language-html5", color: "#e34c26", value: 95 },
];

// Разширен списък с технологии, инструменти и библиотеки
const additionalTech = [
  { name: "MS SQL Server", icon: "mdi-database" },
  { name: "Entity Framework Core", icon: "mdi-layers-outline" },
  { name: "Local Storage / IndexedDB", icon: "mdi-database-marker" },
  { name: "Pinia / Vuex", icon: "mdi-fruit-pineapple" },
  { name: "Vue Router", icon: "mdi-routes" },
  { name: "GraphQL / Axios", icon: "mdi-graphql" },
  { name: "REST APIs / JSON / HTTP", icon: "mdi-code-json" },
  { name: "PWA (Progressive Web Apps)", icon: "mdi-cellphone-link" },
  { name: "Microsoft WPF", icon: "mdi-microsoft-windows" },
  { name: "WooCommerce / E-commerce", icon: "mdi-cart-outline" },
  { name: "Web Performance & SEO", icon: "mdi-speedometer" },
  { name: "GitHub / Git / GitKraken", icon: "mdi-github" },
  { name: "Vite / Webpack", icon: "mdi-lightning-bolt" },
  { name: "NPM / Yarn", icon: "mdi-package-variant-profile" },
  { name: "Apache Web Server", icon: "mdi-server" },
  { name: "Windows / Linux Systems", icon: "mdi-microsoft" }
];

const businessQualities = [
  { title: "Решаване на проблеми", desc: "Инженерен подход към комплексни софтуерни и хардуерни казуси.", icon: "mdi-alert-decagram-outline" },
  { title: "Бизнес мислене", desc: "Разбиране на клиентските нужди и превръщането им в работещ сайт.", icon: "mdi-lightbulb-on-outline" },
  { title: "Лоялност и Коректност", desc: "Ясна комуникация, спазване на срокове и дългосрочно партновъртсво.", icon: "mdi-handshake-outline" },
];
</script>

<template>
  <section id="quantities" class="py-15">
    <v-row class="mb-10 justify-center">
      <v-col cols="12" class="text-center">
        <h2 class="text-h3 font-weight-black mb-2 animate-fade-in">Умения & Качества</h2>
        <p class="text-grey text-body-1 animate-fade-in-delayed">Комбинация от силни технически умения и професионален подход.</p>
      </v-col>
    </v-row>

    <v-row class="gap-y-6">
      <!-- ТЕХНОЛОГИИ (Анимирана Карта) -->
      <v-col cols="12" md="6">
        <v-card color="#161b22" class="pa-6 border border-neutral-800 rounded-xl h-100 d-flex flex-column justify-space-between custom-card tech-card">
          <div>
            <h3 class="text-h5 font-weight-bold mb-6 text-white d-flex align-center">
              <v-icon color="#00ff88" class="mr-2 pulse-icon">mdi-code-tags</v-icon> Технологичен стек
            </h3>

            <!-- Прогрес барове с анимация на зареждане -->
            <div v-for="skill in techSkills" :key="skill.name" class="mb-5 skill-item">
              <div class="d-flex align-center justify-between mb-2">
                <span class="d-flex align-center font-weight-medium text-white transition-slide">
                  <v-icon :icon="skill.icon" :color="skill.color" class="mr-2 icon-hover" size="24"></v-icon>
                  {{ skill.name }}
                </span>
              </div>
              <div class="progress-wrapper">
                <v-progress-linear color="#00ff88" height="6" :model-value="skill.value" rounded class="opacity-80 animated-progress"></v-progress-linear>
              </div>
            </div>
          </div>

          <!-- Секция за допълнителен инструментариум -->
          <div class="mt-6 pt-6 border-t border-neutral-800">
            <h4 class="text-body-1 font-weight-bold text-grey-lighten-1 mb-4">Инструменти & Екосистема</h4>
            <div class="d-flex flex-wrap gap-2">
              <v-chip
                v-for="tech in additionalTech"
                :key="tech.name"
                variant="tonal"
                color="#00ff88"
                size="small"
                class="font-weight-medium chip-animate"
              >
                <v-icon :icon="tech.icon" start size="16"></v-icon>
                {{ tech.name }}
              </v-chip>
            </div>
          </div>
        </v-card>
      </v-col>

      <!-- КАЧЕСТВА (Анимирана Карта) -->
      <v-col cols="12" md="6">
        <v-card color="#161b22" class="pa-6 border border-neutral-800 rounded-xl h-100 custom-card quality-card">
          <h3 class="text-h5 font-weight-bold mb-6 text-white d-flex align-center">
            <v-icon color="#ffb703" class="mr-2 pulse-icon">mdi-star-face</v-icon> Професионални качества
          </h3>

          <v-list color="transparent" class="pa-0">
            <v-list-item v-for="quality in businessQualities" :key="quality.title" class="px-0 mb-4 align-start quality-item">
              <template v-slot:prepend>
                <v-icon :icon="quality.icon" color="#ffb703" size="28" class="mt-1 mr-3 quality-icon"></v-icon>
              </template>
              <div>
                <h4 class="text-h6 font-weight-bold text-white mb-1 transition-slide">{{ quality.title }}</h4>
                <p class="text-body-2 text-grey-darken-1">{{ quality.desc }}</p>
              </div>
            </v-list-item>
          </v-list>
        </v-card>
      </v-col>
    </v-row>
  </section>
</template>

<style scoped>
.gap-2 {
  gap: 8px;
}

/* 1. Базови ефекти за картите при посочване (Hover Effects) */
.custom-card {
  transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1), border-color 0.4s ease, box-shadow 0.4s ease;
}
.tech-card:hover {
  transform: translateY(-6px);
  border-color: #00ff88 !important;
  box-shadow: 0 10px 30px rgba(0, 255, 136, 0.08) !important;
}
.quality-card:hover {
  transform: translateY(-6px);
  border-color: #ffb703 !important;
  box-shadow: 0 10px 30px rgba(255, 183, 3, 0.08) !important;
}

/* 2. Пулсиращи иконки на заглавията */
.pulse-icon {
  animation: pulse 2s infinite ease-in-out;
}
@keyframes pulse {
  0% { transform: scale(1); opacity: 0.9; }
  50% { transform: scale(1.1); opacity: 1; }
  100% { transform: scale(1); opacity: 0.9; }
}

/* 3. Анимация за плавно навлизане на заглавията (Fade In) */
.animate-fade-in {
  animation: fadeIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
.animate-fade-in-delayed {
  opacity: 0;
  animation: fadeIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.2s forwards;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

/* 4. Анимация на прогрес баровете (запълване при зареждане) */
.progress-wrapper {
  overflow: hidden;
  border-radius: 6px;
}
.animated-progress :deep(.v-progress-linear__determinate) {
  animation: expandWidth 1.2s cubic-bezier(0.5, 0, 0.1, 1) forwards;
  transform-origin: left center;
}
@keyframes expandWidth {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}

/* 5. Интеракция на редовете при ховър (микро-преместване) */
.skill-item, .quality-item {
  cursor: default;
}
.skill-item:hover .transition-slide,
.quality-item:hover .transition-slide {
  transform: translateX(4px);
  color: #00ff88 !important;
}
.transition-slide {
  transition: transform 0.3s ease, color 0.3s ease;
}

/* Завъртане на иконката на умението при посочване */
.skill-item:hover .icon-hover {
  transform: rotate(15deg) scale(1.1);
}
.icon-hover {
  transition: transform 0.3s ease;
}

/* Леко подскачане на иконата за качество при ховър */
.quality-item:hover .quality-icon {
  animation: bounce 0.5s ease infinite alternate;
}
@keyframes bounce {
  from { transform: translateY(0); }
  to { transform: translateY(-3px); }
}

/* 6. Стилни Hover анимации на таговете (Chips) */
.chip-animate {
  transition: all 0.3s ease !important;
}
.chip-animate:hover {
  background-color: #00ff88 !important;
  color: #121212 !important;
  transform: scale(1.05);
}
</style>
