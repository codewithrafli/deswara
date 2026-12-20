<script setup>
import { RouterLink, RouterView } from 'vue-router'

import AppLogo from '@/components/AppLogo.vue'
import AppIcon from '@/components/ui/AppIcon.vue'
import KawungPattern from '@/components/ui/KawungPattern.vue'
import wargaImage from '@/assets/images/warga.png'

const highlights = [
  { icon: 'document-text', text: 'Pengantar surat RT → RW → desa tanpa bolak-balik' },
  { icon: 'note', text: 'Laporan warga sampai ke pengurus yang tepat' },
  { icon: 'notification', text: 'Pengumuman resmi untuk wilayah Anda' },
]
</script>

<template>
  <!-- Split-screen: formulir mengisi separuh kiri, panel brand full-bleed di separuh kanan (desktop). -->
  <main class="flex min-h-dvh">
    <div
      class="flex flex-1 flex-col items-center justify-center px-4 py-8 sm:px-6 lg:px-10 lg:py-12"
    >
      <div class="w-full max-w-[480px]">
        <RouterView />
      </div>
    </div>

    <section
      class="gradient-vertical relative hidden shrink-0 flex-col justify-between overflow-hidden p-12 lg:flex lg:w-[48%] xl:w-1/2 xl:p-16"
      aria-hidden="true"
    >
      <KawungPattern />
      <span
        class="pointer-events-none absolute -top-20 -right-20 size-72 rounded-full bg-white/10"
        aria-hidden="true"
      />
      <span
        class="pointer-events-none absolute bottom-12 -left-12 size-44 rounded-full bg-desa-lime/10"
        aria-hidden="true"
      />

      <RouterLink :to="{ name: 'home' }" class="relative w-fit" tabindex="-1">
        <AppLogo light />
      </RouterLink>

      <div class="relative flex max-w-xl flex-col gap-6">
        <p class="text-sm font-medium text-desa-lime">— Layanan Warga Tingkat Desa</p>
        <h2 class="text-4xl leading-tight font-semibold text-white xl:text-[46px]">
          Warga bicara, Deswara mencatat, desa bertindak.
        </h2>
        <img :src="wargaImage" alt="" class="h-14 w-fit object-contain" />
        <ul class="flex flex-col gap-3">
          <li
            v-for="item in highlights"
            :key="item.text"
            class="flex items-center gap-3 rounded-2xl bg-white/10 p-4 text-white ring-1 ring-white/15 backdrop-blur-sm"
          >
            <span
              class="flex size-11 shrink-0 items-center justify-center rounded-xl bg-white"
            >
              <AppIcon :name="item.icon" class="text-desa-dark-green" />
            </span>
            <span class="leading-5 font-medium">{{ item.text }}</span>
          </li>
        </ul>
      </div>

      <p class="relative text-sm text-white/70">Cukup buka browser, tanpa instal aplikasi.</p>
    </section>
  </main>
</template>
