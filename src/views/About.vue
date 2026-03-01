<template>
  <div class="mx-auto max-w-screen-xl px-4">
    <h1 class="text-4xl">This is the about page</h1>
    <div>
      <VAlert type="info" class="mt-4" closable>This alert is from a treeshakable library!</VAlert>
    </div>

    <!-- Custom Colors Test -->
    <h2 class="mt-8 text-2xl font-bold">Custom Library Colors</h2>
    <div class="mt-4 grid grid-cols-2 gap-4 md:grid-cols-4">
      <div class="rounded-lg bg-midnight p-4 text-white">
        <p class="font-semibold">Midnight</p>
        <p class="text-sm opacity-75">#1e293b</p>
      </div>
      <div class="rounded-lg bg-ocean p-4 text-white">
        <p class="font-semibold">Ocean</p>
        <p class="text-sm opacity-75">#0ea5e9</p>
      </div>
      <div class="rounded-lg bg-coral p-4 text-white">
        <p class="font-semibold">Coral</p>
        <p class="text-sm opacity-75">#f43f5e</p>
      </div>
      <div class="rounded-lg bg-sunset p-4 text-white">
        <p class="font-semibold">Sunset</p>
        <p class="text-sm opacity-75">#f97316</p>
      </div>
      <div class="rounded-lg bg-lavender p-4 text-white">
        <p class="font-semibold">Lavender</p>
        <p class="text-sm opacity-75">#a78bfa</p>
      </div>
      <div class="rounded-lg bg-mint p-4 text-white">
        <p class="font-semibold">Mint</p>
        <p class="text-sm opacity-75">#34d399</p>
      </div>
      <div class="rounded-lg bg-honey p-4 text-midnight">
        <p class="font-semibold">Honey</p>
        <p class="text-sm opacity-75">#fbbf24</p>
      </div>
      <div class="rounded-lg bg-pewter p-4 text-white">
        <p class="font-semibold">Pewter</p>
        <p class="text-sm opacity-75">#64748b</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { VAlert } from '@kouts/vite-treeshakable-library'

defineOptions({
  name: 'About',
})
</script>
