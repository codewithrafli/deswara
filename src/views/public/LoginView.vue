<script setup>
import { reactive, ref } from 'vue'
import { RouterLink, useRoute, useRouter } from 'vue-router'

import AppLogo from '@/components/AppLogo.vue'
import AppAlert from '@/components/ui/AppAlert.vue'
import AppButton from '@/components/ui/AppButton.vue'
import AppIcon from '@/components/ui/AppIcon.vue'
import AppInput from '@/components/ui/AppInput.vue'
import { errorMessage, fieldErrors } from '@/lib/api'
import { useAuthStore } from '@/stores/auth'

const auth = useAuthStore()
const route = useRoute()
const router = useRouter()

const form = reactive({ phone: '', password: '', remember: true })
const errors = ref({})
const message = ref('')
const submitting = ref(false)

// Akun demo hasil seeder untuk juri/peninjau. Kata sandi semua: "password".
// Ditampilkan secara bawaan; sembunyikan dengan VITE_DEMO_LOGIN=false saat build.
const showDemo = import.meta.env.VITE_DEMO_LOGIN !== 'false'
const demoAccounts = [
  ['Operator Desa', '081100000001'],
  ['Kepala Desa', '081100000002'],
  ['Ketua RW 03', '081100000300'],
  ['Ketua RT 01/RW 03', '081100000301'],
  ['Warga RT 01/RW 03', '081200030101'],
  ['Warga belum diverifikasi', '081200030109'],
]

// Sekali klik: isi kredensial lalu langsung masuk.
function useDemoAccount(phone) {
  form.phone = phone
  form.password = 'password'
  submit()
}

async function submit() {
  submitting.value = true
  errors.value = {}
  message.value = ''
  try {
    await auth.login(form)
    const redirect = typeof route.query.redirect === 'string' ? route.query.redirect : null
    router.replace(redirect?.startsWith('/') ? redirect : { name: 'dashboard' })
  } catch (error) {
    errors.value = fieldErrors(error)
    if (!Object.keys(errors.value).length) message.value = errorMessage(error)
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <div class="flex flex-col gap-6">
    <form
      class="flex flex-col gap-8 rounded-3xl bg-white p-6 ring-1 ring-desa-grey/60 sm:p-8"
      novalidate
      @submit.prevent="submit"
    >
      <header class="flex flex-col items-center gap-6 sm:gap-8">
        <RouterLink :to="{ name: 'home' }" aria-label="Deswara, ke beranda">
          <AppLogo />
        </RouterLink>
        <div class="flex flex-col gap-2 text-center">
          <h1 class="text-2xl leading-[30px] font-semibold">Halo🙌🏻, Selamat Datang!</h1>
          <p class="leading-5 font-medium text-desa-secondary">
            Masuk dengan nomor HP yang Anda daftarkan
          </p>
        </div>
      </header>

      <AppAlert v-if="message">{{ message }}</AppAlert>

      <section class="flex flex-col gap-6 sm:gap-8">
        <AppInput
          v-model="form.phone"
          label="Nomor HP"
          icon="call"
          type="tel"
          inputmode="numeric"
          autocomplete="tel"
          placeholder="081234567890"
          :error="errors.phone"
          required
        />
        <AppInput
          v-model="form.password"
          label="Kata Sandi"
          icon="key"
          type="password"
          autocomplete="current-password"
          placeholder="Ketik kata sandi Anda"
          :error="errors.password"
          required
        />
        <label class="flex items-center gap-3 leading-5 font-medium text-desa-secondary">
          <input
            v-model="form.remember"
            type="checkbox"
            class="size-5 rounded accent-desa-dark-green"
          />
          Ingat saya di perangkat ini
        </label>
      </section>

      <div class="flex flex-col gap-4">
        <AppButton type="submit" block :loading="submitting">Masuk</AppButton>
        <p class="text-center text-sm leading-5 text-desa-secondary">
          Lupa kata sandi? Hubungi ketua RT atau operator desa untuk mengatur ulang.
        </p>
      </div>
    </form>

    <p class="text-center leading-5 text-desa-secondary">
      Belum punya akun?
      <RouterLink
        :to="{ name: 'register' }"
        class="font-semibold text-desa-dark-green hover:underline"
        >Daftar sebagai warga</RouterLink
      >
    </p>

    <section
      v-if="showDemo"
      class="flex flex-col gap-4 rounded-3xl bg-desa-foreshadow p-5 text-sm ring-1 ring-desa-dark-green/10 sm:p-6"
    >
      <div class="flex items-start gap-3">
        <span
          class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-desa-dark-green text-white"
        >
          <AppIcon name="magic-star" />
        </span>
        <div class="flex flex-col gap-0.5">
          <p class="font-semibold text-desa-dark-green">Akun demo untuk juri</p>
          <p class="leading-5 text-desa-secondary">
            Klik salah satu untuk langsung masuk — kata sandi terisi otomatis.
          </p>
        </div>
      </div>
      <ul class="grid gap-2.5 sm:grid-cols-2">
        <li v-for="[label, phone] in demoAccounts" :key="phone">
          <button
            type="button"
            class="group flex w-full items-center gap-3 rounded-2xl bg-white px-3.5 py-3 text-left ring-1 ring-desa-grey/50 transition-all duration-300 hover:ring-[1.5px] hover:ring-desa-dark-green focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-desa-dark-green disabled:opacity-60"
            :disabled="submitting"
            @click="useDemoAccount(phone)"
          >
            <span
              class="flex size-9 shrink-0 items-center justify-center rounded-lg bg-desa-foreshadow text-desa-dark-green"
            >
              <AppIcon name="user-square" />
            </span>
            <span class="flex min-w-0 flex-col gap-0.5">
              <span class="truncate font-semibold text-desa-black">{{ label }}</span>
              <span class="text-desa-secondary">{{ phone }}</span>
            </span>
            <AppIcon
              name="arrow-square-right"
              class="ml-auto text-desa-grey transition-colors group-hover:text-desa-dark-green"
            />
          </button>
        </li>
      </ul>
    </section>
  </div>
</template>
