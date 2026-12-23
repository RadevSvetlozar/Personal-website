<script setup>
import barber from "../assets/barber.png"; // => or relative path
import shopping from "../assets/shopping-list-app.png"; // => or relative path
import malini from "../assets/malini.png";
import zdravets from "../assets/zdravets.webp";

const featuredProjects = [
  {
    name: "Malini",
    url: "https://svetlozarr1.sg-host.com/",
    image: malini,
    description: "An online shop for fresh raspberries, raspberry jam, syrups and raspberry tea.",
  },
  {
    name: "ДГ „Здравец“ – Попово",
    url: "http://svetlozarr14.sg-host.com/",
    image: zdravets,
    description: "A kindergarten website where families can explore both locations, browse activities and catch up on news and events.",
  },
];

const websites = [
  { name: "PlantSpot BG", url: "https://plantspotbg.com/", icon: "mdi-sprout" },
  { name: "CitySpot BG", url: "https://cityspotbg.com/", icon: "mdi-city" },
];
const openLink = (link) => {
  window.open(link, '_blank');
}
</script>

<template>
  <v-card id="projects" elevation="15" rounded="14" class="main mt-3 mb-3">
    <v-icon
      class="icon"
      style="left: 40%; bottom: 40%; transform: rotate(0.05turn)"
      >mdi-folder-file-outline</v-icon
    >
    <v-row class="d-flex justify-center">
      <v-col cols="auto"> <h1 class="pt-5">Projects</h1></v-col>
    </v-row>

    <v-row class="justify-center px-4 py-6">
      <v-col v-for="project in featuredProjects" :key="project.url" cols="12" md="5">
        <v-card
          :href="project.url"
          target="_blank"
          rel="noopener noreferrer"
          color="#F2E3D8"
          elevation="8"
          class="mx-md-10 h-100"
        >
          <v-img :src="project.image" :aspect-ratio="16 / 9" cover alt="" />
          <v-card-title class="d-flex align-center justify-space-between text-wrap">
            <h3>{{ project.name }}</h3>
            <v-icon size="small">mdi-open-in-new</v-icon>
          </v-card-title>
          <v-card-text>{{ project.description }}</v-card-text>
        </v-card>
      </v-col>
      <v-col v-for="site in websites" :key="site.url" cols="12" md="5">
        <v-card
          :href="site.url"
          target="_blank"
          rel="noopener noreferrer"
          color="#F2E3D8"
          elevation="8"
          class="mx-md-10 pa-3"
          :prepend-icon="site.icon"
          append-icon="mdi-open-in-new"
          :subtitle="site.url"
        >
          <template #title><h3>{{ site.name }}</h3></template>
        </v-card>
      </v-col>
    </v-row>
    <v-row class="d-flex justify-center align-center">
      <v-col cols="5">
        <v-card
          elevation="24"
          color="#F2E3D8"
          class="ma-10 d-flex align-center"
          height="250px"
        >
          <div>
            <v-card-title>
              <h3>Домашен майстор /Homemaker/</h3>
            </v-card-title>
            <v-card-subtite class="pa-2"
              >The platform helps everyone find their home handyman by type of
              activity and location</v-card-subtite
            >
          </div>
        </v-card>
      </v-col>
      <v-divider
        :thickness="2"
        class="mt-5 border-opacity-100"
        color="#8c705a"
        vertical
      ></v-divider>
      <v-col cols="5">
        <v-card elevation="24" class="ma-10" height="auto">
          <v-img
            cover
            src="https://bootstrapmade.com/content/templatefiles/Impact/Impact-bootstrap-website-template-md.webp"
          />
        </v-card>
      </v-col>
    </v-row>
    <v-row class="mt-10 d-flex justify-center align-center">
      <v-col cols="5">
        <v-card elevation="24" class="ma-10" height="auto">
          <v-img cover :src="barber" />
        </v-card>
      </v-col>
      <v-divider
        :thickness="2"
        class="mt-5 border-opacity-100"
        color="#8c705a"
        vertical
      ></v-divider>

      <v-col cols="5">
        <v-card
          elevation="24"
          color="#F2E3D8"
          class="ma-10 d-flex align-center"
          height="250px"
        >
          <div>
            <v-card-title>
              <h3>Miro Boev - BarberShop</h3>
            </v-card-title>
            <v-card-subtite class="pa-2"
              >Barbershop website with booking</v-card-subtite
            >
          </div>
        </v-card>
      </v-col>
    </v-row>
    <v-row class="mt-10 d-flex justify-center align-center">
      <v-col cols="5">
        <v-card
          elevation="24"
          color="#F2E3D8"
          class="ma-10 d-flex align-center"
          height="250px"
        >
          <div>
            <v-card-title>
              <h3>Shopping list app</h3>
            </v-card-title>
            <v-card-subtite class="pa-2"
              >Progressive web app in which a person can add to a list the
              products needed for purchase</v-card-subtite
            >
          </div>
        </v-card>
      </v-col>
      <v-divider
        :thickness="2"
        class="mt-5 border-opacity-100"
        color="#8c705a"
        vertical
      ></v-divider>
      <v-col cols="5">
        <v-card @click="openLink('https://svetlozarr.sg-host.com/')" elevation="24" class="ma-10" height="100%">
          <v-img cover :src="shopping" />
        </v-card>
      </v-col>
    </v-row>
  </v-card>
</template>

<style scoped>
h1,
h3 {
  font-family: "New Amsterdam", sans-serif;
  font-weight: 400;
  font-style: normal;
}

.icon {
  font-size: 400px;
  transform: rotate(-0.01turn);
  position: absolute;

  color: silver;
  opacity: 0.6;
}
</style>
