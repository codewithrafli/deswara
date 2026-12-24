<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

import AppAlert from '@/components/ui/AppAlert.vue'
import AppButton from '@/components/ui/AppButton.vue'
import AppIcon from '@/components/ui/AppIcon.vue'
import KawungPattern from '@/components/ui/KawungPattern.vue'
import { errorMessage } from '@/lib/api'
import { useAuthStore } from '@/stores/auth'

const auth = useAuthStore()
const router = useRouter()
const checking = ref(false)
const message = ref('')

async function check() {
  checking.value = true
  message.value = ''
  try {
    await auth.fetchUser()
    if (auth.isActive) router.replace({ name: 'dashboard' })
    else message.value = 'Akun Anda masih menunggu verifikasi.'
  } catch (error) {
    message.value = errorMessage(error)
  } finally {
    checking.value = false
  }
}
</script>

<template>
  <div class="mx-auto max-w-[560px] overflow-hidden rounded-3xl border border-desa-grey bg-white">
    <!-- Hero menenangkan: motif batik kawung, lencana status, dan ringkasan proses. -->
    <div class="gradient-vertical relative overflow-hidden p-6 sm:p-8">
      <KawungPattern />
      <div class="relative flex flex-col gap-5">
        <div class="flex items-center gap-4">
          <span class="flex size-[72px] items-center justify-center rounded-2xl bg-white/15">
            <AppIcon name="timer" class="size-9! text-white" />
          </span>
          <span
            class="rounded-full bg-desa-yellow px-3 py-1.5 text-xs font-semibold text-white uppercase"
            >{{ auth.user.status_label }}</span
          >
        </div>
        <div class="flex flex-col gap-3">
          <h1 class="text-2xl font-semibold text-white">Akun Anda sedang diverifikasi</h1>
          <p class="leading-relaxed text-white/85">
            Ketua {{ auth.user.rt?.label }}/{{ auth.user.rw?.label }} akan memastikan Anda tinggal di
            wilayah tersebut. Setelah diverifikasi, Anda bisa mengajukan surat pengantar dan membuat
            laporan.
          </p>
        </div>
      </div>
    </div>

    <div class="flex flex-col gap-6 p-6 sm:p-8">
      <p class="leading-relaxed text-desa-secondary">
        Ingin lebih cepat? Sampaikan langsung ke ketua RT bahwa Anda sudah mendaftar di Deswara.
      </p>

      <AppAlert v-if="message" variant="info">{{ message }}</AppAlert>

      <AppButton variant="secondary" class="w-full sm:w-fit" :loading="checking" @click="check">
        Periksa status lagi
      </AppButton>
    </div>
  </div>
</template>
