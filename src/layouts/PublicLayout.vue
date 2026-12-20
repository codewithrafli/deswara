<script setup>
import { RouterLink, RouterView } from 'vue-router'

import AppLogo from '@/components/AppLogo.vue'
import { useAuthStore } from '@/stores/auth'

const auth = useAuthStore()

// Jangkar ke bagian beranda — dipakai di header & footer. Memakai { name: 'home', hash }
// supaya tetap berfungsi walau pengunjung sedang di halaman lain.
const sectionLinks = [
  { hash: '#cara', label: 'Cara kerja' },
  { hash: '#fitur', label: 'Fitur' },
  { hash: '#faq', label: 'Tanya jawab' },
]

// Halaman publik mandiri (punya route sendiri).
const pageLinks = [
  { name: 'services', label: 'Katalog Layanan' },
  { name: 'ticket-check', label: 'Cek Tiket' },
]

const linkPrimary =
  'inline-flex h-11 items-center rounded-2xl bg-desa-dark-green px-4 text-sm font-medium text-white shadow-[0_8px_20px_-10px_rgba(4,47,43,0.6)] transition-all duration-300 hover:-translate-y-0.5 hover:bg-[#2a5030] sm:h-12 sm:px-5'
const linkGhost =
  'inline-flex h-11 items-center rounded-2xl border border-desa-grey px-4 text-sm font-medium text-desa-dark-green transition-all duration-300 hover:border-desa-dark-green sm:h-12 sm:px-5'
</script>

<template>
  <div class="flex min-h-dvh flex-col">
    <header
      class="sticky top-0 z-30 border-b border-slate-100 bg-white/85 shadow-[0_6px_24px_-14px_rgba(15,23,42,0.25)] backdrop-blur"
    >
      <div class="mx-auto flex h-[72px] max-w-6xl items-center justify-between gap-3 px-4 sm:h-20">
        <RouterLink :to="{ name: 'home' }" aria-label="Deswara, ke beranda">
          <AppLogo />
        </RouterLink>

        <nav class="hidden items-center gap-1 lg:flex" aria-label="Navigasi halaman">
          <RouterLink
            v-for="link in sectionLinks"
            :key="link.hash"
            :to="{ name: 'home', hash: link.hash }"
            class="inline-flex h-10 items-center rounded-xl px-3 text-sm font-medium text-desa-secondary transition-colors duration-300 hover:bg-desa-foreshadow hover:text-desa-dark-green"
            >{{ link.label }}</RouterLink
          >
          <RouterLink
            v-for="link in pageLinks"
            :key="link.name"
            :to="{ name: link.name }"
            class="inline-flex h-10 items-center rounded-xl px-3 text-sm font-medium text-desa-secondary transition-colors duration-300 hover:bg-desa-foreshadow hover:text-desa-dark-green"
            active-class="bg-desa-foreshadow! text-desa-dark-green!"
            >{{ link.label }}</RouterLink
          >
        </nav>

        <div class="flex items-center gap-2">
          <RouterLink v-if="auth.isLoggedIn" :to="{ name: 'dashboard' }" :class="linkPrimary"
            >Buka aplikasi</RouterLink
          >
          <template v-else>
            <RouterLink :to="{ name: 'login' }" :class="linkGhost">Masuk</RouterLink>
            <RouterLink :to="{ name: 'register' }" :class="linkPrimary">Daftar</RouterLink>
          </template>
        </div>
      </div>
    </header>

    <main class="flex-1">
      <RouterView />
    </main>

    <footer class="border-t border-desa-foreshadow bg-white">
      <div class="mx-auto max-w-6xl px-4 py-12">
        <div class="grid gap-10 sm:grid-cols-2 lg:grid-cols-4">
          <div class="flex flex-col gap-3">
            <AppLogo />
            <p class="max-w-xs text-sm leading-relaxed text-desa-secondary">
              Platform layanan warga tingkat desa — urus surat, lapor masalah, dan baca pengumuman
              langsung dari browser HP.
            </p>
          </div>

          <nav class="flex flex-col gap-3" aria-label="Jelajahi">
            <p class="text-sm font-semibold text-desa-dark-green">Jelajahi</p>
            <RouterLink
              v-for="link in sectionLinks"
              :key="link.hash"
              :to="{ name: 'home', hash: link.hash }"
              class="text-sm text-desa-secondary transition-colors hover:text-desa-dark-green"
              >{{ link.label }}</RouterLink
            >
          </nav>

          <nav class="flex flex-col gap-3" aria-label="Layanan publik">
            <p class="text-sm font-semibold text-desa-dark-green">Layanan</p>
            <RouterLink
              v-for="link in pageLinks"
              :key="link.name"
              :to="{ name: link.name }"
              class="text-sm text-desa-secondary transition-colors hover:text-desa-dark-green"
              >{{ link.label }}</RouterLink
            >
          </nav>

          <nav class="flex flex-col gap-3" aria-label="Akun">
            <p class="text-sm font-semibold text-desa-dark-green">Akun</p>
            <template v-if="auth.isLoggedIn">
              <RouterLink
                :to="{ name: 'dashboard' }"
                class="text-sm text-desa-secondary transition-colors hover:text-desa-dark-green"
                >Buka aplikasi</RouterLink
              >
            </template>
            <template v-else>
              <RouterLink
                :to="{ name: 'login' }"
                class="text-sm text-desa-secondary transition-colors hover:text-desa-dark-green"
                >Masuk</RouterLink
              >
              <RouterLink
                :to="{ name: 'register' }"
                class="text-sm text-desa-secondary transition-colors hover:text-desa-dark-green"
                >Daftar sebagai warga</RouterLink
              >
            </template>
          </nav>
        </div>

        <div
          class="mt-10 flex flex-col items-center justify-between gap-2 border-t border-desa-foreshadow pt-6 text-sm text-desa-secondary sm:flex-row"
        >
          <p>© {{ new Date().getFullYear() }} Deswara</p>
          <p>Dibuat untuk warga desa Indonesia.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
