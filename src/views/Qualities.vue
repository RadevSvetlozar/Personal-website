<script setup>
const skills = [
  {
    title: "AI интеграции",
    icon: "mdi-brain",
    description: "В PlantSpot свързвам данните от сензорите с информация за вида растение. Ограничавам търсенето до университетски и ботанически източници и проверявам дали моделът цитира действително намерени страници.",
    tools: ["OpenAI Responses API", "Web Search", "Structured Outputs", "JSON Schema"],
  },
  {
    title: "Оценка на AI модели",
    icon: "mdi-clipboard-check-outline",
    description: "Сравнявам отговорите на два модела при еднакви измервания и източници. Проверявам изводите за всеки показател поотделно и отбелязвам несигурните резултати за преглед.",
    tools: ["LLM evals", "Prompt engineering", "SQLite"],
  },
  {
    title: "Уеб и мобилни приложения",
    icon: "mdi-cellphone-marker",
    description: "В CitySpot обновявам позицията върху картата при движение. Когато приложението е на заден план, спирам GPS заявките, за да пестя батерия.",
    tools: ["Vue 3", "TypeScript", "Leaflet", "Capacitor", "Firebase", "PWA"],
  },
  {
    title: "Сензори и автоматизация",
    icon: "mdi-chip",
    description: "Свързвам устройства с уеб приложения за наблюдение в реално време. В PlantSpot проследявам влажността и температурата на почвата, а в енергетиката работя с данни от SCADA системи.",
    tools: ["ESP32", "IoT", "Node.js", "REST API", "C# / .NET", "SCADA"],
  },
  {
    title: "Електронна търговия",
    icon: "mdi-cart-outline",
    description: "В Malini клиентите поръчват онлайн. За „Раклата на баба“ създадох каталог с търсачка и възможност за поръчка по телефон или чат. В Ursa BarberShop клиентите могат да резервират час онлайн.",
    tools: ["WordPress", "WooCommerce", "Astro", "HTML5", "CSS3", "SEO"],
  },
  {
    title: "Тестване и публикуване",
    icon: "mdi-source-branch",
    description: "В CitySpot тествам как приложението обработва закъснели GPS данни. За това портфолио настроих автоматична компилация при преглед на промени и публикуване след успешна компилация в основния клон.",
    tools: ["Vitest", "Playwright", "Git", "GitHub Actions", "Vite", "CI/CD"],
  },
];
</script>

<template>
  <section id="quantities" class="py-10 py-md-15">
    <h2 class="text-h4 text-md-h3 font-weight-black text-center mb-8">
      Умения и технологии
    </h2>
    <v-row>
      <v-col v-for="skill in skills" :key="skill.title" cols="12" md="6">
        <v-card color="#161b22" flat class="h-100 rounded-xl pa-5 pa-md-7 d-flex flex-column">
          <h3 class="text-h6 text-md-h5 font-weight-bold d-flex align-center mb-3">
            <v-icon :icon="skill.icon" color="#00ff88" class="mr-3" />
            {{ skill.title }}
          </h3>
          <p class="text-body-1 text-grey-lighten-1 mb-5">{{ skill.description }}</p>
          <div class="tools d-flex flex-wrap mt-auto">
            <v-chip v-for="tool in skill.tools" :key="tool" size="small" color="#00ff88" variant="tonal">
              {{ tool }}
            </v-chip>
          </div>
        </v-card>
      </v-col>
    </v-row>
    <p class="text-center text-body-2 text-grey-lighten-1 mt-8">
      Работя също с Nuxt, Vuetify, Pinia, Tailwind CSS, ASP.NET Core, Entity Framework Core и SQL Server.
    </p>
  </section>
</template>

<style scoped>
.tools {
  gap: 8px;
}
</style>
