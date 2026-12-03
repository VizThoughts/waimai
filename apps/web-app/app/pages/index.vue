<template>
  <MaintenanceMessage v-if="channelStore.isOnMaintenance" />

  <section class="relative isolate overflow-hidden rounded-3xl bg-[#fff2e8] px-6 py-10 sm:px-10 sm:py-14 mb-10">
    <div class="absolute -right-10 -top-16 size-64 rounded-full bg-orange-200/60 blur-2xl" />
    <div class="absolute -bottom-24 right-28 size-56 rounded-full bg-amber-200/60 blur-2xl" />
    <div class="relative max-w-2xl">
      <div class="inline-flex items-center gap-2 rounded-full bg-white/80 px-3 py-1.5 text-xs font-semibold text-orange-700 shadow-sm">
        <UIcon name="i-lucide-map-pin" class="size-3.5" />
        AUCKLAND, NEW ZEALAND
      </div>
      <h1 class="mt-5 text-4xl sm:text-6xl font-black tracking-tight leading-[1.04] text-stone-900">
        Your next great meal is <span class="text-orange-600">closer than you think.</span>
      </h1>
      <p class="mt-4 max-w-xl text-base sm:text-lg leading-relaxed text-stone-700">
        Discover local favourites, explore new flavours and get the food you love delivered.
      </p>
      <div class="mt-7 flex flex-wrap items-center gap-3">
        <a href="#browse-food" class="inline-flex items-center gap-2 rounded-full bg-orange-600 px-6 py-3 text-sm font-bold text-white shadow-lg shadow-orange-600/20 transition hover:bg-orange-700">
          Explore food
          <UIcon name="i-lucide-arrow-down" class="size-4" />
        </a>
        <span class="text-sm font-medium text-stone-600">好味道 · 送到家</span>
      </div>
    </div>
    <div class="pointer-events-none absolute right-7 bottom-3 hidden sm:block text-[118px] leading-none opacity-20">🥡</div>
  </section>

  <div id="browse-food" class="mb-6 flex flex-wrap items-end justify-between gap-3">
    <div>
      <p class="text-xs font-bold uppercase tracking-[0.18em] text-orange-600">Find your favourite</p>
      <h2 class="mt-1 text-2xl sm:text-3xl font-extrabold tracking-tight text-highlighted">What are you craving?</h2>
      <p class="mt-1 text-sm text-muted">Browse dishes and local food options around Auckland.</p>
    </div>
    <span class="rounded-full border border-default bg-elevated/50 px-3 py-1.5 text-xs font-semibold text-muted">Prices in NZD</span>
  </div>

  <div class="md:mt-2" />

  <CategoryBlock
    v-for="(category, index) in menuStore.categories"
    :key="category.id"
    :category="category"
    :is-first="index === 0"
  />

  <div v-if="!menuStore.categories.length" class="rounded-2xl border border-dashed border-default px-6 py-12 text-center">
    <div class="text-4xl">🍜</div>
    <h3 class="mt-3 text-lg font-bold text-highlighted">Fresh picks are on their way</h3>
    <p class="mt-1 text-sm text-muted">We’re preparing the first Waimai restaurant menus for Auckland.</p>
  </div>

  <div class="mt-12 rounded-2xl border border-default bg-elevated/30 p-6 sm:p-8">
    <p class="text-xs font-bold uppercase tracking-[0.18em] text-orange-600">外卖 · Waimai</p>
    <h2 class="mt-2 text-xl sm:text-2xl font-extrabold text-highlighted">Good food. Delivered.</h2>
    <p class="mt-2 max-w-2xl text-sm leading-relaxed text-muted">
      A local food discovery and ordering experience, starting in Auckland. Find neighbourhood favourites and support the places that make our city delicious.
    </p>
  </div>
</template>

<script setup lang="ts">
const optionsStore = useOptionsStore()
const channelStore = useChannelStore()
const menuStore = useMenuStore()

useHead({
  title: 'Waimai | Good food. Delivered. Auckland',
  meta: [
    {
      name: 'description',
      content: 'Discover local restaurants and order your favourite food in Auckland, New Zealand. Waimai — Good food. Delivered.',
    },
  ],
})
</script>
