<script setup lang="ts">
useSeoMeta({
  title: 'ICD-10 → SNOMED CT Mapper',
  description: 'Mapeo interpretable de códigos de diagnóstico ICD-10 a SNOMED CT.'
})
useHead({
  htmlAttrs: { lang: 'es' },
  link: [{ rel: 'icon', href: '/favicon.ico' }]
})
</script>

<template>
  <UApp>
    <NuxtPage />
  </UApp>
</template>
