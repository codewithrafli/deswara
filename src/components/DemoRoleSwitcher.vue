<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

import AppIcon from '@/components/ui/AppIcon.vue'
import { useAuthStore } from '@/stores/auth'

// Sandbox juri: ganti peran instan dengan akun demo (sandi "password"), tanpa logout.
// Tampil bila mode demo aktif (VITE_DEMO_LOGIN != 'false') dan sudah masuk.
const show = import.meta.env.VITE_DEMO_LOGIN !== 'false'
const auth = useAuthStore()
const router = useRouter()

const open = ref(false)
const busy = ref('')

const roles = [
  ['Operator Desa', '081100000001'],
  ['Kepala Desa', '081100000002'],
  ['Ketua RW 03', '081100000300'],
  ['Ketua RT 01/RW 03', '081100000301'],
  ['Warga RT 01/RW 03', '081200030101'],
  ['Warga belum diverifikasi', '081200030109'],
]

async function switchTo(phone) {
  if (busy.value) return
  busy.value = phone
  try {
    await auth.login({ phone, password: 'password', remember: true })
    open.value = false
    router.replace({ name: 'dashboard' })
  } catch {
    // tetap di peran sekarang bila gagal
  } finally {
    busy.value = ''
  }
}
</script>

<template>
  <div
    v-if="show && auth.isLoggedIn"
    class="fixed right-4 bottom-24 z-50 flex flex-col items-end gap-2 lg:bottom-4"
  >
    <div
      v-if="open"
      class="w-64 overflow-hidden rounded-2xl border border-desa-grey bg-white shadow-xl"
    >
      <p class="border-b border-desa-grey px-4 py-3 text-xs font-semibold text-desa-secondary">
        Ganti peran (sandbox juri)
      </p>
      <ul class="flex flex-col p-1">
        <li v-for="[label, phone] in roles" :key="phone">
          <button
            type="button"
            :disabled="!!busy"
            class="flex w-full items-center gap-2 rounded-xl px-3 py-2 text-left text-sm font-medium transition-colors hover:bg-desa-foreshadow disabled:opacity-60"
            @click="switchTo(phone)"
          >
            <AppIcon name="profile-2user" class="size-4! shrink-0 text-desa-dark-green" />
            <span class="min-w-0 flex-1 truncate">{{ label }}</span>
            <span v-if="busy === phone" class="shrink-0 text-xs text-desa-secondary">…</span>
          </button>
        </li>
      </ul>
    </div>

    <button
      type="button"
      :aria-expanded="open"
      class="flex items-center gap-2 rounded-full bg-desa-dark-green px-4 py-3 font-medium text-white shadow-lg transition-all duration-300 hover:bg-[#2a5030] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-desa-dark-green"
      @click="open = !open"
    >
      <AppIcon name="profile-2user" class="size-5!" />
      <span class="text-sm">Ganti peran</span>
    </button>
  </div>
</template>
