<template>
  <h1 class="text-3xl font-bold underline">
    Hello world!
  </h1>
  <v-app>
    <v-main>
      <v-container class="text-center">
        <v-btn color="primary">Hello Vuetify in Nuxt 3!</v-btn>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
const { $supabase } = useNuxtApp()
  const todos = ref([])

  async function getTodos() {
  }

  onMounted(() => {
    getTodos()
  })

</script>



