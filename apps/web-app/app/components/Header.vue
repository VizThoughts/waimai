<template>
  <header class="z-40 h-16 sticky flex items-center justify-between border-b border-default bg-default px-4 sm:px-6 gap-3">
    <div class="flex items-center gap-3 min-w-0">
      <UButton
        icon="lucide:menu"
        color="neutral"
        variant="outline"
        size="lg"
        class="visible lg:hidden"
        @click="isNavbarOpened = true"
      />
      <NuxtLink to="/" class="flex items-center gap-2 shrink-0" aria-label="Waimai home">
        <span class="grid place-items-center size-9 rounded-xl bg-orange-500 text-white text-xl font-black">外</span>
        <span class="leading-tight">
          <span class="block text-xl font-extrabold tracking-tight text-highlighted">waimai<span class="text-orange-500">.</span></span>
          <span class="hidden sm:block text-[10px] uppercase tracking-[0.18em] text-muted">Good food. Delivered.</span>
        </span>
      </NuxtLink>
      <div class="hidden md:flex items-center gap-1.5 text-sm text-muted ml-3">
        <UIcon name="i-lucide-map-pin" class="size-4 text-orange-500" />
        <span>Auckland, NZ</span>
      </div>
      <div class="relative ml-1 sm:ml-4">
        <UModal v-if="products.length" v-model:open="isModalOpened">
          <UButton
            :label="$dict('web-app.search.placeholder')"
            icon="lucide:search"
            color="neutral"
            variant="outline"
            size="lg"
            class="motion-preset-slide-down"
          />
          <template #content>
            <UCommandPalette
              v-model="value"
              :groups="groups"
              :placeholder="$dict('web-app.search.placeholder')"
              class="h-80"
            />
          </template>
        </UModal>
      </div>
    </div>
    <div class="flex items-center shrink-0 gap-3">
      <span class="hidden sm:block text-xs font-medium text-muted">NZD $</span>
      <CartButton />
    </div>
  </header>
</template>

<script setup lang="ts">
const { isNavbarOpened } = useApp()
const optionsStore = useOptionsStore()
const menuStore = useMenuStore()
const isModalOpened = ref(false)
const products = computed(() => menuStore.getProductsForSearch())
const groups = computed(() => [
  {
    id: 'products',
    items: products.value.map((product) => ({
      label: optionsStore.getLocaleValue(product.title),
      suffix: optionsStore.getLocaleValue(product.category.title),
      onSelect: () => {
        isModalOpened.value = false
        navigateTo(`/${product.category.slug}/${product.slug}`)
      },
    })),
  },
])
const value = ref({})
</script>
