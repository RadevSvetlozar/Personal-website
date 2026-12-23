<template>
  <section id="education" class="py-8 py-md-15 bg-dark-card rounded-xl px-4 px-md-6 my-10">
    <h2 class="text-h4 text-md-h3 font-weight-black mb-6 mb-md-10 text-center">Професионалният ми път</h2>

    <!-- Използваме dynamic density спрямо екрана: на телефон става компактен -->
    <v-timeline :density="$vuetify.display.mobile ? 'compact' : 'default'" side="end" align="start">

      <!-- Събитие 1 -->
      <v-timeline-item dot-color="orange" size="small">
        <!-- Този слот се показва САМО на десктоп -->
        <template v-if="!$vuetify.display.mobile" v-slot:opposite>
          <span class="text-grey font-weight-bold">Днес</span>
        </template>

        <div class="mb-4">
          <!-- На телефон показваме годината тук, за да не се чупи дизайна -->
          <div v-if="$vuetify.display.mobile" class="text-grey font-weight-bold text-body-2 mb-1">Днес</div>
          <h3 class="text-h6 font-weight-bold text-orange">Full-Stack Freelance & Energy Automation</h3>
          <p class="text-body-2 text-grey">Разработване на частни бизнес проекти на WordPress и поддръжка на софтуер за енергийния сектор.</p>
        </div>
      </v-timeline-item>

      <!-- Събитие 2 -->
      <v-timeline-item dot-color="cyan" size="small">
        <template v-if="!$vuetify.display.mobile" v-slot:opposite>
          <span class="text-grey font-weight-bold">2022 - Настояще</span>
        </template>

        <div class="mb-4">
          <div v-if="$vuetify.display.mobile" class="text-grey font-weight-bold text-body-2 mb-1">2022 - Настояще</div>
          <h3 class="text-h6 font-weight-bold text-cyan">Front-End Developer (VueJS)</h3>
          <p class="text-body-2 text-grey">Професионално зает във фирма, изграждащ високопроизводителни уеб приложения с Vue екосистемата.</p>
        </div>
      </v-timeline-item>

      <!-- Събитие 3 -->
      <v-timeline-item dot-color="lime" size="small">
        <template v-if="!$vuetify.display.mobile" v-slot:opposite>
          <span class="text-grey font-weight-bold">2019</span>
        </template>

        <div class="mb-4">
          <div v-if="$vuetify.display.mobile" class="text-grey font-weight-bold text-body-2 mb-1">2019</div>
          <h3 class="text-h6 font-weight-bold text-lime">Магистър Електроинженер</h3>
          <p class="text-body-2 text-grey">Завършено висше инженерно образование, даващо ми основата за IoT и енергийните системи за автоматизация.</p>
        </div>
      </v-timeline-item>

    </v-timeline>
  </section>
</template>

<style scoped>
.bg-dark-card {
  background-color: #161b22;
  border: 1px solid #30363d;
}
</style>
