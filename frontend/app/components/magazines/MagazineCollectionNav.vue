<template>
  <nav class="mag-actions mag-collection-nav" aria-label="Acervo de revistas">
    <NuxtLink
      class="mag-button"
      to="/magazines/publications"
      :aria-current="route.path === '/magazines/publications' ? 'page' : undefined"
    >
      Publicações
    </NuxtLink>
    <NuxtLink
      class="mag-button"
      to="/magazines?view=archive"
      :aria-current="route.path === '/magazines' ? 'page' : undefined"
    >
      Todos os números
    </NuxtLink>
  </nav>
</template>
<script setup lang="ts">
const route = useRoute()
</script>
<style scoped src="../../assets/css/magazines.css"></style>
