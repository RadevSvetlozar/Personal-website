<script setup>
import profileImg from "../assets/profile.jpg";
</script>

<template>
  <v-container fluid class="px-4 py-10 main-wrapper">
    <section id="main" class="mx-auto" style="max-width: 1200px;">

      <v-row align="center" justify="space-between">

        <v-col cols="12" md="7" class="text-left pb-10 pb-md-0">
          <v-chip color="#00ff88" variant="outlined" class="mb-4 font-weight-bold text-wrap-safe">
            Професионален Уеб Разработчик / Web Developer
          </v-chip>

          <h1 class="text-h3 text-md-h2 font-weight-black mb-4 leading-tight text-white">
            Изграждане на модерни <span class="text-neon">Уеб Приложения</span> & Дигитални Решения
          </h1>

          <p class="text-grey text-body-1 mb-8 max-w-600">
            Здравейте, аз съм Светлозар Радев — уеб разработчик. Създавам модерни уеб приложения с <strong>Vue.js</strong>, бизнес сайтове на <strong>WordPress</strong> и платформи за <strong>енергиен мониторинг</strong>.
          </p>

          <div class="buttons-container">
            <v-btn size="large" color="#00ff88" class="text-black font-weight-bold text-capitalize px-6" href="#projects">
              Виж Проектите
            </v-btn>
            <v-btn size="large" variant="outlined" class="text-capitalize px-6 text-white" href="https://github.com/RadevSvetlozar">
              GitHub
            </v-btn>
          </div>
        </v-col>

        <v-col cols="12" md="4" class="d-flex justify-center position-relative">
          <div class="tech-stack-visual">
            <v-avatar size="200" class="border-neon shadow-lg">
              <v-img :src="profileImg" />
            </v-avatar>

            <v-icon class="floating-icon icon-vue" color="#42b883" size="44">mdi-vuejs</v-icon>
            <v-icon class="floating-icon icon-wp" color="#21759b" size="44">mdi-wordpress</v-icon>
            <v-icon class="floating-icon icon-energy" color="#ffb703" size="44">mdi-code-json</v-icon>
          </div>
        </v-col>

      </v-row>
    </section>
  </v-container>
</template>

<style scoped>
/* Желязна софтуерна защита против преливане на екрана */
.main-wrapper {
  max-width: 100% !important;
  overflow-x: hidden !important;
  box-sizing: border-box !important;
}

.text-neon { color: #00ff88; }
.leading-tight { line-height: 1.2; }
.max-w-600 { max-width: 600px; }

.border-neon {
  border: 4px solid #00ff88;
}

/* Безопасно подреждане на бутоните на телефон (на нов ред, ако няма място) */
.buttons-container {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  width: 100%;
}

@media (max-width: 600px) {
  .buttons-container .v-btn {
    width: 100%; /* На много малък телефон бутоните стават един под друг на цял ред за по-удобно кликане */
  }
}

/* Корекция на визуалния контейнер, за да не чупи екрана */
.tech-stack-visual {
  position: relative;
  padding: 30px;
  max-width: 100%;
}

.floating-icon {
  position: absolute;
  animation: float 4s ease-in-out infinite;
  background: #161b22;
  padding: 8px;
  border-radius: 50%;
  border: 1px solid #30363d;
  box-sizing: content-box;
}

/* Безопасни позиционирания (вече не излизат в "минусови" зони извън екрана) */
.icon-vue { top: 0px; left: 0px; animation-delay: 0s; }
.icon-wp { bottom: 0px; right: 0px; animation-delay: 1.3s; }
.icon-energy { top: 40%; right: 0px; animation-delay: 2.5s; }

/* Безопасен пренос на дълъг текст в чипа */
.text-wrap-safe {
  white-space: normal !important;
  height: auto !important;
  padding: 6px 12px !important;
}

@keyframes float {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-12px); }
  100% { transform: translateY(0px); }
}
</style>
