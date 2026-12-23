<script setup>
import { ref, computed } from "vue";
import { useGoTo } from "vuetify";

const goTo = useGoTo();
const drawer = ref(false);

const options = computed(() => ({
  duration: 400,
  easing: "easeInOutCubic",
  offset: -20,
}));

const menuItems = [
  { title: "Начало", target: "#main" },
  { title: "Проекти", target: "#projects" },
  { title: "Пътят ми", target: "#education" },
  { title: "Умения", target: "#quantities" },
  { title: "Сертификати", target: "#certificates" },
];
</script>

<template>
  <!-- Модерен фиксиран или плаващ хедър -->
  <v-toolbar flat color="transparent" class="px-4 py-2 border-b border-neutral-800" height="80">
    <div class="text-h5 font-weight-black text-neon">
      <span class="text-white">Svetlozar Radev.</span>com
    </div>

    <v-spacer></v-spacer>

    <!-- Desktop Меню -->
    <div class="d-none d-md-flex align-center gap-4">
      <v-btn
        v-for="item in menuItems"
        :key="item.title"
        variant="text"
        class="text-capitalize font-weight-medium text-body-1"
        @click="goTo(item.target, options)"
      >
        {{ item.title }}
      </v-btn>
      <v-btn
        prepend-icon="mdi-github"
        variant="outlined"
        color="#00ff88"
        href="https://github.com/RadevSvetlozar"
        target="_blank"
        class="text-capitalize"
      >
        Github
      </v-btn>
    </div>

    <!-- Mobile Бутон -->
    <v-btn icon class="d-md-none" @click="drawer = !drawer">
      <v-icon>mdi-menu</v-icon>
    </v-btn>
  </v-toolbar>

  <!-- Mobile Drawer -->
  <v-navigation-drawer v-model="drawer" temporary location="right" color="#0B0F17">
    <v-list class="pa-4">
      <v-list-item
        v-for="item in menuItems"
        :key="item.title"
        @click="goTo(item.target, options); drawer = false"
        class="my-2"
      >
        <v-list-item-title class="text-h6">{{ item.title }}</v-list-item-title>
      </v-list-item>
    </v-list>
  </v-navigation-drawer>
</template>

<style scoped>
.text-neon {
  color: #00ff88; /* Акцентно Енергийно Зелено */
}
.gap-4 {
  gap: 16px;
}
</style>
