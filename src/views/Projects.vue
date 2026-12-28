<script setup>
import { ref, computed } from "vue";
import barber from "../assets/ursabarbershop.png";
import raklata from "../assets/raklatanababa.png";
import cityspot from "../assets/svetlozar-radev-cityspot.webp";

import dearly from "../assets/dearly.webp";
import elena from "../assets/elena-dobreva.svg";
import plantspot from "../assets/plantspot.webp";
import malini from "../assets/malini.png";
import zdravets from "../assets/zdravets.webp";

// Активният таб в момента
const activeTab = ref("all");

// Табове/Категории за филтриране
const categories = [
  { title: "Всички", value: "all" },
  { title: "Vue.js / Front-End", value: "vue" },
  { title: "Уебсайтове и магазини", value: "web" },
  { title: "Енергетика / Автоматизация", value: "energy" },
];

// МАСИВ С ПРОЕКТИ
const projects = ref([
  {
    title: "Система за Управление и Мониторинг на Енергийни Обекти",
    description:
      "Специализиран уеб софтуер за проследяване на енергийни параметри в реално време, оптимизация на мрежата и автоматизация на процесите.",
    image: null,
    icon: "mdi-monitor-dashboard",
    iconColor: "#ffb703",
    category: "energy",
    badge: "Industrial Tech",
    badgeColor: "#ffb703",
    tags: ["Vue 3", "C# / .NET Core", "SCADA Integration"],
  },
  {
    title: "Dearly – ръчно изработени кожени дневници",
    description: "В онлайн ателието на Dearly посетителите създават свой дневник от естествена кожа, като избират принт, формат A5 или A6, ластик и висулка.",
    image: dearly,
    link: "https://svetlozarr16.sg-host.com/",
    btnText: "Преглед на сайта →",
    category: "web",
    badge: "Продуктов конфигуратор",
    badgeColor: "#701e35",
    tags: ["Astro", "JavaScript", "UI/UX"],
  },
  {
    title: "Елена Добрева – акварел и илюстрация",
    description: "Интерактивен скицник, който разказва историята на художничката глава по глава. В галерията всяка творба може да се разгледа отблизо.",
    image: elena,
    link: "http://svetlozarr15.sg-host.com/",
    btnText: "Преглед на сайта →",
    category: "web",
    badge: "Артистично портфолио",
    badgeColor: "#e5896b",
    tags: ["SVG", "Tailwind CSS", "JavaScript"],
  },
  {
    title: "PlantSpot BG",
    description: "Приложение за грижа за растенията, което съчетава измервания от сензори с AI анализ на нуждите на конкретния вид.",
    image: plantspot,
    link: "https://plantspotbg.com/",
    btnText: "Преглед на сайта →",
    category: "vue",
    badge: "IoT",
    badgeColor: "#42b883",
    tags: ["Vue 3", "Node.js", "ESP32", "OpenAI API"],
  },
  {
    title: "Malini",
    description: "Онлайн магазин за пресни малини, сиропи, сладка и плодов чай с каталог по категории и поръчка през сайта.",
    image: malini,
    link: "https://svetlozarr1.sg-host.com/",
    btnText: "Преглед на магазина →",
    category: "web",
    badge: "Онлайн магазин",
    badgeColor: "#21759b",
    tags: ["WordPress", "WooCommerce"],
  },
  {
    title: "ДГ „Здравец“ – Попово",
    description: "Сайт за родителите с информация за двете сгради на детската градина, заниманията на децата и предстоящите събития.",
    image: zdravets,
    link: "http://svetlozarr14.sg-host.com/",
    btnText: "Преглед на сайта →",
    category: "web",
    badge: "Образование",
    badgeColor: "#21759b",
    tags: ["Новини", "Галерия"],
  },
  {
    title: "Ursa - BarberShop",
    description:
      "Бизнес уебсайт с вградена система за онлайн резервации на часове и персонализиран дизайн.",
    image: barber,
    icon: null,
    link: "https://ursabarbershop.com/",
    btnText: "Преглед на сайта →",
    category: "web",
    badge: "Custom WordPress",
    badgeColor: "#21759b",
    tags: ["WordPress", "UI/UX", "Booking System"],
  },
  {
    title: "Раклата на баба",
    description:
      "Сайт за ръчна бродерия и персонализирани подаръци. Посетителите могат да търсят изделия в каталога, да четат за българските шевици в блога и да поръчат по телефон или чат.",
    image: raklata,
    icon: null,
    link: "https://www.raklatanababa.com/",
    btnText: "Преглед на сайта →",
    category: "web",
    badge: "Astro",
    badgeColor: "#673ab7",
    tags: ["Astro", "UI/UX", "SEO"],
  },
  {
    title: "CitySpot BG",
    description: "Интерактивна карта на свободните паркоместа, която следва GPS позицията на потребителя в реално време.",
    image: cityspot,
    icon: null,
    link: "https://cityspotbg.com/",
    btnText: "Преглед на приложението →",
    category: "vue",
    badge: "Vue.js PWA",
    badgeColor: "#42b883",
    tags: ["Vue 3", "TypeScript", "Leaflet", "Firebase"],
  },
]);

// Автоматично филтриране на проектите спрямо избрания таб
const filteredProjects = computed(() => {
  if (activeTab.value === "all") return projects.value;
  return projects.value.filter(
    (project) => project.category === activeTab.value
  );
});
</script>

<template>
  <section id="projects" class="py-8 py-md-15">
    <v-container>
      <h2 class="text-h4 text-md-h3 font-weight-black mb-6 text-center">
        Избрани Проекти
      </h2>

      <!-- Филтриращи Табове -->
      <div class="category-chips mb-8">
        <v-chip
          v-for="cat in categories"
          :key="cat.value"
          @click="activeTab = cat.value"
          :color="activeTab === cat.value ? '#00ff88' : undefined"
          :variant="activeTab === cat.value ? 'flat' : 'outlined'"
          class="font-weight-medium"
        >
          {{ cat.title }}
        </v-chip>
      </div>
      <!-- <v-tabs
        v-model="activeTab"
        bg-color="transparent"
        color="#00ff88"
        show-arrows
        :align-tabs="$vuetify.display.mobile ? 'start' : 'center'"
        class="mb-8"
      >
        <v-tab
          v-for="cat in categories"
          :key="cat.value"
          :value="cat.value"
          class="text-capitalize font-weight-bold mobile-tab"
        >
          {{ cat.title }}
        </v-tab>
      </v-tabs> -->

      <!-- Динамична решетка с проекти -->
      <v-row>
        <v-col
          v-for="project in filteredProjects"
          :key="project.title"
          cols="12"
          :md="project.category === 'energy' ? '12' : '6'"
          class="d-flex"
        >
          <v-card
            color="#161b22"
            class="w-100 rounded-xl d-flex flex-column justify-space-between border border-neutral-800"
            flat
          >
            <!-- Специален изглед за Енергетика (Голяма карта) -->
            <v-row
              v-if="project.category === 'energy'"
              class="ma-0 pa-5 pa-sm-6 flex-column-reverse flex-md-row"
            >
              <v-col cols="12" md="7" class="pa-0">
                <v-chip
                  :color="project.badgeColor"
                  size="small"
                  class="mb-2 font-weight-bold"
                  >{{ project.badge }}</v-chip
                >
                <h3 class="text-h5 text-md-h4 font-weight-bold mb-3 text-white">
                  {{ project.title }}
                </h3>
                <p class="text-grey mb-4 text-body-2 text-md-body-1">
                  {{ project.description }}
                </p>

                <div class="d-flex flex-wrap gap-2 mb-4">
                  <v-chip
                    v-for="tag in project.tags"
                    :key="tag"
                    size="small"
                    variant="tonal"
                    >{{ tag }}</v-chip
                  >
                </div>

                <v-btn
                  v-if="project.link"
                  rel="noopener noreferrer"
                  :href="project.link"
                  target="_blank"
                  variant="flat"
                  color="#00ff88"
                  class="text-black font-weight-bold text-capitalize w-100 w-sm-auto"
                >
                  {{ project.btnText }}
                </v-btn>
              </v-col>

              <v-col
                cols="12"
                md="5"
                class="d-flex justify-center align-center pa-0 mb-4 mb-md-0"
              >
                <!-- Заменихме динамичния мобилен размер с чист CSS клас за сигурност -->
                <v-icon
                  :color="project.iconColor"
                  class="opacity-80 energy-icon"
                  >{{ project.icon }}</v-icon
                >
              </v-col>
            </v-row>

            <!-- Стандартен Grid изглед (за WordPress и Vue.js проекти) -->
            <template v-else>
              <div class="flex-grow-1">
                <v-img
                  v-if="project.image"
                  height="200"
                  cover
                  :src="project.image"
                />
                <div
                  v-else-if="project.icon"
                  class="d-flex justify-center align-center bg-neutral-900 py-8 border-b border-neutral-800"
                  style="height: 200px; background: #0e1217"
                >
                  <v-icon
                    size="80"
                    :color="project.iconColor"
                    class="opacity-60"
                    >{{ project.icon }}</v-icon
                  >
                </div>

                <div class="pa-5">
                  <v-chip
                    :color="project.badgeColor"
                    size="small"
                    class="mb-2 font-weight-bold"
                    >{{ project.badge }}</v-chip
                  >
                  <h3 class="text-h5 font-weight-bold mb-2 text-white">
                    {{ project.title }}
                  </h3>
                  <p class="text-grey text-body-2 mb-4">
                    {{ project.description }}
                  </p>

                  <div class="d-flex flex-wrap gap-1">
                    <v-chip
                      v-for="tag in project.tags"
                      :key="tag"
                      size="x-small"
                      variant="tonal"
                      class="opacity-70"
                      >{{ tag }}</v-chip
                    >
                  </div>
                </div>
              </div>

              <div class="px-5 pb-5 pt-0">
                <v-btn
                  v-if="project.link"
                  rel="noopener noreferrer"
                  :href="project.link"
                  target="_blank"
                  variant="text"
                  color="#00ff88"
                  class="px-0 text-capitalize font-weight-bold"
                >
                  {{ project.btnText }}
                </v-btn>
              </div>
            </template>
          </v-card>
        </v-col>
      </v-row>
    </v-container>
  </section>
</template>

<style scoped>
.gap-1 {
  gap: 4px;
}
.gap-2 {
  gap: 8px;
}

/* Сигурен responsive размер за иконата, без да разчитаме на JS */
.energy-icon {
  font-size: 80px;
}
@media (min-width: 960px) {
  .energy-icon {
    font-size: 130px;
  }
}

:deep(.v-slide-group__content) {
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}
.mobile-tab {
  min-width: auto !important;
  padding: 0 12px !important;
}

@media (max-width: 600px) {
  .mobile-tab {
    min-width: 0 !important;
    padding: 0 8px !important;
  }
}
.category-chips {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
}

@media (max-width: 600px) {
  .category-chips {
    justify-content: center;
  }
}
</style>
