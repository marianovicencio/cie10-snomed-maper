<template>
  <NuxtLayout name="default">
    <template #toolbar>
      <div class="flex items-center gap-2">
        <UBadge color="primary" variant="subtle" label="Beta" />
        <span class="text-sm text-muted">Mapeo ICD-10 → SNOMED CT</span>
      </div>
    </template>

    <div class="p-4 md:p-6 space-y-6 max-w-3xl mx-auto">
      <UCard>
        <template #header>
          <h2 class="text-base font-semibold">Buscar código ICD-10</h2>
        </template>

        <div class="flex gap-3">
          <UInput
            placeholder="Ej: J18.9, A09, M79.3…"
            icon="i-lucide-search"
            class="flex-1"
          />
          <UButton
            label="Buscar"
            icon="i-lucide-arrow-right-left"
            color="primary"
          />
        </div>
      </UCard>

      <UCard>
        <template #header>
          <h2 class="text-base font-semibold">Resultados SNOMED CT</h2>
        </template>

        <div class="flex flex-col items-center gap-3 py-8 text-center text-muted">
          <UIcon name="i-lucide-search" class="w-8 h-8" />
          <p class="text-sm">Ingresa un código ICD-10 para ver las equivalencias en SNOMED CT.</p>
        </div>
      </UCard>
    </div>
  </NuxtLayout>
</template>
