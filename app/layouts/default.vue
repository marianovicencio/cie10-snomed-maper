<script setup lang="ts">
const slots = useSlots()

const navLinks = [
  { label: 'Mapper', icon: 'i-lucide-arrow-right-left', to: '/' },
  { label: 'Historial', icon: 'i-lucide-history', to: '/history' },
  { label: 'Configuración', icon: 'i-lucide-settings', to: '/settings' }
]
</script>

<template>
  <UDashboardGroup>
    <UDashboardSidebar>
      <template #header>
        <NuxtLink to="/" class="flex items-center gap-2 px-1 py-1 text-primary font-semibold text-sm">
          <UIcon name="i-lucide-activity" class="w-5 h-5 shrink-0" />
          <span>ICD-10 / SNOMED CT</span>
        </NuxtLink>
      </template>

      <UNavigationMenu
        :items="navLinks"
        orientation="vertical"
        highlight
        :ui="{ root: 'w-full' }"
      />
    </UDashboardSidebar>

    <UDashboardPanel>
      <UDashboardNavbar title="ICD-10 → SNOMED CT">
        <template #right>
          <UColorModeButton />
        </template>
      </UDashboardNavbar>

      <UDashboardToolbar v-if="slots['toolbar']">
        <slot name="toolbar" />
      </UDashboardToolbar>

      <slot />
    </UDashboardPanel>
  </UDashboardGroup>
</template>
