<script setup>
import { ref } from 'vue'
import { RouterLink } from 'vue-router'

import AppIcon from '@/components/ui/AppIcon.vue'
import KawungPattern from '@/components/ui/KawungPattern.vue'
import { useAuthStore } from '@/stores/auth'

const auth = useAuthStore()

const chips = ['RT · RW · Desa', 'Real-time', 'Tanpa instal']

// Alur berjenjang — dipakai sebagai stepper interaktif.
const steps = [
  {
    icon: 'document-text',
    role: 'Warga',
    title: 'Ajukan',
    body: 'Pilih layanan, isi formulir, lampirkan berkas.',
    status: 'Diajukan warga',
  },
  {
    icon: 'tick-circle',
    role: 'Ketua RT',
    title: 'Verifikasi',
    body: 'RT memastikan data dan kewargaan.',
    status: 'Diverifikasi RT',
  },
  {
    icon: 'profile-2user',
    role: 'Ketua RW',
    title: 'Setujui',
    body: 'RW menyetujui pada jenjang kedua.',
    status: 'Disetujui RW',
  },
  {
    icon: 'crown',
    role: 'Desa',
    title: 'Terbit',
    body: 'Desa menerbitkan surat siap diunduh.',
    status: 'Diterbitkan desa',
  },
]
const activeStep = ref(1)

const roles = [
  { icon: 'user-square', role: 'Warga', body: 'Ajukan surat & kirim laporan.' },
  { icon: 'profile-2user', role: 'RT & RW', body: 'Verifikasi lalu setujui.' },
  { icon: 'crown', role: 'Desa', body: 'Terbitkan surat resmi.' },
]

const faqs = [
  {
    q: 'Apakah harus memasang aplikasi?',
    a: 'Tidak. Cukup buka di browser HP, dan bisa dipasang ke layar utama bila mau.',
  },
  {
    q: 'Bagaimana memantau surat saya?',
    a: 'Setiap pengajuan dapat kode tiket. Masukkan di menu Cek Tiket untuk melihat posisinya — tanpa login.',
  },
  {
    q: 'Siapa yang memverifikasi data saya?',
    a: 'Ketua RT domisili Anda, sebelum surat naik ke RW dan desa.',
  },
  {
    q: 'Bisakah keaslian surat diperiksa?',
    a: 'Bisa. Surat terbit membawa kode QR yang dapat dipindai siapa pun.',
  },
  { q: 'Apakah layanan ini berbayar?', a: 'Tidak. Deswara gratis untuk warga.' },
]
const openFaq = ref(0)
const toggleFaq = (i) => (openFaq.value = openFaq.value === i ? -1 : i)

const btnPrimary =
  'inline-flex h-[52px] items-center justify-center gap-2 rounded-2xl bg-desa-dark-green px-6 font-medium text-white shadow-[0_12px_28px_-12px_rgba(4,47,43,0.6)] transition-all duration-300 hover:-translate-y-0.5 hover:bg-[#2a5030] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-desa-dark-green'
const btnSecondary =
  'inline-flex h-[52px] items-center justify-center gap-2 rounded-2xl border border-slate-200 bg-white px-6 font-medium text-desa-black transition-all duration-300 hover:-translate-y-0.5 hover:border-slate-300 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-desa-dark-green'
const btnLightPrimary =
  'inline-flex h-[52px] items-center justify-between gap-3 rounded-2xl bg-white px-5 font-medium text-desa-dark-green transition-all duration-300 hover:-translate-y-0.5'
const btnLightOutline =
  'inline-flex h-[52px] items-center justify-center rounded-2xl px-5 font-medium text-white ring-1 ring-white/40 transition-all duration-300 hover:bg-white/10'
</script>

<template>
  <div class="flex flex-col">
    <!-- ======================= HERO ======================= -->
    <section
      class="relative overflow-hidden border-b border-slate-100 bg-gradient-to-b from-slate-50 to-white"
    >
      <!-- Motif kawung memudar ke arah navbar & tepi agar tidak menabrak header -->
      <div
        class="pointer-events-none absolute inset-0 [-webkit-mask-image:radial-gradient(125%_85%_at_72%_24%,#000_35%,transparent_72%)] [mask-image:radial-gradient(125%_85%_at_72%_24%,#000_35%,transparent_72%)]"
      >
        <KawungPattern color-class="text-desa-dark-green/[0.05]" />
      </div>
      <!-- Cahaya lembut untuk kedalaman -->
      <div
        class="pointer-events-none absolute top-0 right-0 size-[520px] translate-x-1/4 -translate-y-1/4 rounded-full bg-desa-lime/30 blur-[120px]"
      />

      <div
        class="relative mx-auto grid max-w-6xl gap-12 px-4 pt-20 pb-16 lg:grid-cols-2 lg:items-center lg:pt-28 lg:pb-24"
      >
        <div class="flex max-w-xl flex-col gap-6">
          <p
            class="inline-flex w-fit items-center gap-2 rounded-full border border-slate-200 bg-white px-3 py-1.5 text-sm font-medium text-desa-dark-green"
          >
            <span class="size-1.5 rounded-full bg-desa-soft-green" />
            Layanan warga tingkat desa
          </p>
          <h1
            class="font-display text-4xl leading-[1.08] font-semibold text-desa-black sm:text-5xl lg:text-[54px]"
          >
            Satu pintu untuk semua
            <span class="text-desa-dark-green">urusan desa.</span>
          </h1>
          <p class="text-lg leading-relaxed text-slate-500">
            Urus surat, lapor masalah lingkungan, dan baca pengumuman — cukup dari browser HP.
          </p>

          <div class="flex flex-col gap-3 sm:flex-row">
            <RouterLink v-if="auth.isLoggedIn" :to="{ name: 'dashboard' }" :class="btnPrimary">
              Buka aplikasi
              <AppIcon name="arrow-square-right" />
            </RouterLink>
            <template v-else>
              <RouterLink :to="{ name: 'register' }" :class="btnPrimary">
                Mulai gratis
                <AppIcon name="arrow-square-right" />
              </RouterLink>
              <RouterLink :to="{ name: 'ticket-check' }" :class="btnSecondary">
                <AppIcon name="receipt-search" class="size-5!" />
                Cek tiket
              </RouterLink>
            </template>
          </div>

          <ul class="flex flex-wrap gap-x-5 gap-y-2 pt-1">
            <li
              v-for="chip in chips"
              :key="chip"
              class="inline-flex items-center gap-1.5 text-sm text-slate-500"
            >
              <AppIcon name="tick-circle" class="size-4! text-desa-soft-green" />
              {{ chip }}
            </li>
          </ul>
        </div>

        <!-- Pratinjau aplikasi -->
        <div class="relative mx-auto w-full max-w-md lg:mx-0 lg:ml-auto">
          <!-- Panel aksen gradient di belakang kartu (versi lama yang lebih berkarakter) -->
          <div
            class="gradient-vertical pointer-events-none absolute -top-5 -right-3 hidden h-full w-full rotate-3 rounded-[28px] opacity-90 sm:block"
            aria-hidden="true"
          />
          <div
            class="relative rounded-[28px] border border-slate-200 bg-white p-5 shadow-2xl shadow-desa-dark-green/20 sm:p-6"
          >
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <span class="flex size-10 items-center justify-center rounded-2xl bg-slate-100">
                  <AppIcon name="document-text" class="size-5! text-desa-dark-green" />
                </span>
                <div class="flex flex-col">
                  <span class="text-sm font-semibold leading-tight">Surat Keterangan Domisili</span>
                  <span class="text-xs text-slate-400">Tiket #DSW-4821</span>
                </div>
              </div>
              <span
                class="rounded-full bg-desa-foreshadow px-2.5 py-1 text-xs font-medium text-desa-dark-green"
              >
                Diproses
              </span>
            </div>

            <ol class="mt-6 flex flex-col">
              <li v-for="(s, i) in steps" :key="s.status" class="flex gap-3">
                <div class="flex flex-col items-center">
                  <span
                    :class="[
                      'flex size-7 shrink-0 items-center justify-center rounded-full transition-colors',
                      i <= activeStep
                        ? 'bg-desa-dark-green text-white'
                        : 'bg-slate-100 text-slate-300',
                    ]"
                  >
                    <AppIcon v-if="i < activeStep" name="tick-circle" class="size-4!" />
                    <span
                      v-else-if="i === activeStep"
                      class="size-2 rounded-full bg-white animate-attention"
                    />
                    <span v-else class="size-2 rounded-full bg-slate-300" />
                  </span>
                  <span
                    v-if="i < steps.length - 1"
                    :class="[
                      'my-1 w-px flex-1 transition-colors',
                      i < activeStep ? 'bg-desa-soft-green' : 'bg-slate-200',
                    ]"
                  />
                </div>
                <div class="flex flex-1 items-center justify-between pb-5">
                  <span
                    :class="[
                      'text-sm',
                      i <= activeStep ? 'font-medium text-desa-black' : 'text-slate-400',
                    ]"
                    >{{ s.status }}</span
                  >
                  <span v-if="i === activeStep" class="text-xs text-slate-400">Sekarang</span>
                </div>
              </li>
            </ol>
          </div>

          <div
            class="absolute -bottom-4 -left-3 hidden items-center gap-2 rounded-2xl border border-slate-200 bg-white px-3 py-2 shadow-xl sm:flex"
          >
            <span class="flex size-8 items-center justify-center rounded-full bg-desa-foreshadow">
              <AppIcon name="notification" class="size-4! text-desa-dark-green" />
            </span>
            <span class="text-xs font-medium">Surat siap diunduh</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================= CARA KERJA (timeline interaktif mengalir) ======================= -->
    <section id="cara" class="scroll-mt-24 bg-slate-50">
      <div class="mx-auto grid max-w-6xl gap-12 px-4 py-20 lg:grid-cols-2 lg:items-center">
        <div class="flex flex-col gap-8">
          <div class="flex flex-col gap-2">
            <p class="text-sm font-medium text-desa-dark-green">Cara kerja</p>
            <h2 class="font-display text-3xl font-semibold leading-tight sm:text-4xl">
              Ikuti perjalanan surat Anda
            </h2>
            <p class="max-w-md text-slate-500">Klik tiap jenjang untuk melihat tahapnya.</p>
          </div>

          <ol class="flex flex-col">
            <li v-for="(s, i) in steps" :key="s.title">
              <button
                type="button"
                :aria-pressed="activeStep === i"
                class="flex w-full items-start gap-4 text-left"
                @click="activeStep = i"
              >
                <span class="flex flex-col items-center self-stretch">
                  <span
                    :class="[
                      'flex size-10 shrink-0 items-center justify-center rounded-full text-sm font-semibold transition-all duration-300',
                      i === activeStep
                        ? 'bg-desa-dark-green text-white ring-4 ring-desa-foreshadow'
                        : i < activeStep
                          ? 'bg-desa-soft-green text-white'
                          : 'border border-slate-200 bg-white text-slate-400',
                    ]"
                  >
                    <AppIcon v-if="i < activeStep" name="tick-circle" class="size-5!" />
                    <template v-else>{{ i + 1 }}</template>
                  </span>
                  <span
                    v-if="i < steps.length - 1"
                    :class="[
                      'my-1 w-0.5 flex-1 rounded-full transition-colors duration-300',
                      i < activeStep ? 'bg-desa-soft-green' : 'bg-slate-200',
                    ]"
                  />
                </span>
                <span class="flex flex-col gap-0.5 pb-7">
                  <span class="text-xs font-medium text-slate-400">{{ s.role }}</span>
                  <span
                    :class="[
                      'text-lg font-semibold transition-colors',
                      i === activeStep ? 'text-desa-dark-green' : 'text-desa-black',
                    ]"
                    >{{ s.title }}</span
                  >
                  <span
                    v-show="i === activeStep"
                    class="max-w-sm text-sm leading-5 text-slate-500"
                    >{{ s.body }}</span
                  >
                </span>
              </button>
            </li>
          </ol>
        </div>

        <!-- Preview kontekstual -->
        <div
          class="relative overflow-hidden rounded-3xl bg-white p-8 shadow-sm ring-1 ring-slate-200/60"
        >
          <KawungPattern color-class="text-desa-dark-green/[0.05]" />
          <div :key="activeStep" class="relative flex flex-col gap-5">
            <span class="flex size-16 items-center justify-center rounded-3xl bg-desa-foreshadow">
              <AppIcon :name="steps[activeStep].icon" class="size-8! text-desa-dark-green" />
            </span>
            <div class="flex flex-col gap-2">
              <span
                class="inline-flex w-fit rounded-full bg-slate-100 px-2.5 py-1 text-xs font-medium text-slate-500"
                >Jenjang {{ activeStep + 1 }} · {{ steps[activeStep].role }}</span
              >
              <h3 class="font-display text-2xl font-semibold">{{ steps[activeStep].title }}</h3>
            </div>
            <p class="max-w-sm text-slate-500">{{ steps[activeStep].body }}</p>
            <div class="mt-1 flex items-center gap-1.5">
              <span
                v-for="n in steps.length"
                :key="n"
                :class="[
                  'h-1.5 rounded-full transition-all duration-300',
                  n - 1 === activeStep
                    ? 'w-8 bg-desa-dark-green'
                    : n - 1 < activeStep
                      ? 'w-4 bg-desa-soft-green'
                      : 'w-4 bg-slate-200',
                ]"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================= FITUR (baris zig-zag + mini mockup) ======================= -->
    <section id="fitur" class="scroll-mt-24 border-y border-slate-100 bg-white">
      <div class="mx-auto flex max-w-6xl flex-col gap-16 px-4 py-20 lg:gap-24">
        <div class="flex max-w-xl flex-col gap-2">
          <p class="text-sm font-medium text-desa-dark-green">Fitur</p>
          <h2 class="font-display text-3xl font-semibold leading-tight sm:text-4xl">
            Dibuat untuk memudahkan warga
          </h2>
        </div>

        <!-- 1 · Surat pengantar -->
        <div class="grid items-center gap-8 lg:grid-cols-2 lg:gap-16">
          <div class="order-1 rounded-3xl bg-desa-foreshadow p-8 sm:p-10">
            <div class="rounded-2xl bg-white p-5 shadow-sm">
              <div class="flex items-center gap-3">
                <span
                  class="flex size-10 items-center justify-center rounded-xl bg-desa-foreshadow"
                >
                  <AppIcon name="document-text" class="size-5! text-desa-dark-green" />
                </span>
                <div class="flex flex-col">
                  <span class="text-sm font-semibold">Surat Keterangan Usaha</span>
                  <span class="text-xs text-slate-400">Tiket #DSW-5120</span>
                </div>
              </div>
              <div class="mt-5 flex items-center">
                <template v-for="(t, i) in ['RT', 'RW', 'Desa']" :key="t">
                  <span class="flex flex-col items-center gap-1">
                    <span
                      :class="[
                        'flex size-7 items-center justify-center rounded-full text-[10px] font-semibold',
                        i < 2 ? 'bg-desa-dark-green text-white' : 'bg-slate-100 text-slate-400',
                      ]"
                    >
                      <AppIcon v-if="i < 2" name="tick-circle" class="size-4!" />
                      <template v-else>•</template>
                    </span>
                    <span class="text-[10px] text-slate-400">{{ t }}</span>
                  </span>
                  <span
                    v-if="i < 2"
                    class="mx-1 mb-4 h-0.5 flex-1 rounded-full bg-desa-soft-green"
                  />
                </template>
              </div>
            </div>
          </div>
          <div class="order-2 flex flex-col gap-4">
            <span class="flex size-12 items-center justify-center rounded-2xl bg-desa-foreshadow">
              <AppIcon name="document-text" class="text-desa-dark-green" />
            </span>
            <h3 class="font-display text-2xl font-semibold sm:text-3xl">
              Surat pengantar berjenjang
            </h3>
            <p class="max-w-md text-slate-500">
              Ajukan pengantar RT → RW → desa dari HP, dan pantau posisinya lewat kode tiket.
            </p>
          </div>
        </div>

        <!-- 2 · Lapor lingkungan -->
        <div class="grid items-center gap-8 lg:grid-cols-2 lg:gap-16">
          <div class="order-1 flex flex-col gap-4 lg:order-2">
            <span class="flex size-12 items-center justify-center rounded-2xl bg-amber-100">
              <AppIcon name="note" class="text-amber-600" />
            </span>
            <h3 class="font-display text-2xl font-semibold sm:text-3xl">
              Lapor masalah lingkungan
            </h3>
            <p class="max-w-md text-slate-500">
              Lampu mati, jalan rusak, atau sampah menumpuk — laporkan lengkap dengan foto dan
              lokasi.
            </p>
          </div>
          <div class="order-2 rounded-3xl bg-amber-50 p-8 sm:p-10 lg:order-1">
            <div class="rounded-2xl bg-white p-4 shadow-sm">
              <div class="flex aspect-[16/9] items-center justify-center rounded-xl bg-slate-100">
                <AppIcon name="gallery" class="size-8! text-slate-300" />
              </div>
              <p class="mt-3 font-semibold">Lampu jalan mati di gang 2</p>
              <div class="mt-2 flex flex-wrap items-center gap-2 text-xs">
                <span
                  class="inline-flex items-center gap-1 rounded-full bg-slate-100 px-2 py-1 text-slate-500"
                >
                  <AppIcon name="location" class="size-3.5!" /> RT 03 / RW 02
                </span>
                <span class="rounded-full bg-amber-100 px-2 py-1 font-medium text-amber-700"
                  >Diterima</span
                >
              </div>
            </div>
          </div>
        </div>

        <!-- 3 · Pengumuman -->
        <div class="grid items-center gap-8 lg:grid-cols-2 lg:gap-16">
          <div class="order-1 rounded-3xl bg-sky-50 p-8 sm:p-10">
            <div class="flex flex-col gap-3">
              <div class="flex items-center gap-3 rounded-2xl bg-white p-4 shadow-sm">
                <span class="flex size-9 items-center justify-center rounded-xl bg-sky-100">
                  <AppIcon name="notification" class="size-5! text-sky-600" />
                </span>
                <div class="flex flex-col">
                  <span class="text-sm font-medium">Kerja bakti Minggu pagi</span>
                  <span class="text-xs text-slate-400">Desa · 2 jam lalu</span>
                </div>
              </div>
              <div class="flex items-center gap-3 rounded-2xl bg-white/70 p-4">
                <span class="flex size-9 items-center justify-center rounded-xl bg-sky-100">
                  <AppIcon name="notification" class="size-5! text-sky-600" />
                </span>
                <div class="flex flex-col">
                  <span class="text-sm font-medium text-slate-500">Jadwal Posyandu balita</span>
                  <span class="text-xs text-slate-400">RW 02 · kemarin</span>
                </div>
              </div>
            </div>
          </div>
          <div class="order-2 flex flex-col gap-4">
            <span class="flex size-12 items-center justify-center rounded-2xl bg-sky-100">
              <AppIcon name="notification" class="text-sky-600" />
            </span>
            <h3 class="font-display text-2xl font-semibold sm:text-3xl">
              Pengumuman tepat wilayah
            </h3>
            <p class="max-w-md text-slate-500">
              Informasi dari desa, RW, dan RT yang ditujukan langsung ke wilayah tempat Anda
              tinggal.
            </p>
          </div>
        </div>

        <!-- 4 · Verifikasi QR -->
        <div class="grid items-center gap-8 lg:grid-cols-2 lg:gap-16">
          <div class="order-1 flex flex-col gap-4 lg:order-2">
            <span class="flex size-12 items-center justify-center rounded-2xl bg-desa-foreshadow">
              <AppIcon name="tick-circle" class="text-desa-dark-green" />
            </span>
            <h3 class="font-display text-2xl font-semibold sm:text-3xl">Keaslian surat terjamin</h3>
            <p class="max-w-md text-slate-500">
              Setiap surat terbit membawa kode QR, jadi siapa pun bisa memastikan keasliannya.
            </p>
          </div>
          <div class="order-2 flex justify-center rounded-3xl bg-slate-100 p-8 sm:p-10 lg:order-1">
            <div class="flex flex-col items-center gap-3 rounded-2xl bg-white p-5 shadow-sm">
              <div class="relative size-32 rounded-xl bg-white p-3">
                <div
                  class="absolute inset-3 rounded bg-[radial-gradient(#0f172a_32%,transparent_34%)] opacity-90 [background-size:11px_11px]"
                />
                <span
                  class="absolute top-3 left-3 size-7 rounded-md border-[5px] border-slate-900 bg-white"
                />
                <span
                  class="absolute top-3 right-3 size-7 rounded-md border-[5px] border-slate-900 bg-white"
                />
                <span
                  class="absolute bottom-3 left-3 size-7 rounded-md border-[5px] border-slate-900 bg-white"
                />
              </div>
              <span
                class="inline-flex items-center gap-1.5 rounded-full bg-desa-foreshadow px-3 py-1 text-xs font-medium text-desa-dark-green"
              >
                <AppIcon name="tick-circle" class="size-4!" /> Surat terverifikasi
              </span>
            </div>
          </div>
        </div>

        <!-- 5 · Tanpa instal -->
        <div class="grid items-center gap-8 lg:grid-cols-2 lg:gap-16">
          <div class="order-1 flex justify-center rounded-3xl bg-slate-50 p-8 sm:p-10">
            <div
              class="w-44 rounded-[2rem] border-[6px] border-slate-900/90 bg-white p-2 shadow-xl"
            >
              <div
                class="flex h-56 flex-col items-center justify-center gap-2 rounded-[1.4rem] bg-desa-foreshadow p-4 text-center"
              >
                <span
                  class="flex size-12 items-center justify-center rounded-2xl bg-white shadow-sm"
                >
                  <AppIcon name="document-download" class="size-6! text-desa-dark-green" />
                </span>
                <p class="text-xs font-semibold text-desa-black">Tambah Deswara ke Layar Utama</p>
                <span
                  class="rounded-full bg-desa-dark-green px-3 py-1 text-[10px] font-medium text-white"
                  >Pasang</span
                >
              </div>
            </div>
          </div>
          <div class="order-2 flex flex-col gap-4">
            <span class="flex size-12 items-center justify-center rounded-2xl bg-desa-foreshadow">
              <AppIcon name="document-download" class="text-desa-dark-green" />
            </span>
            <h3 class="font-display text-2xl font-semibold sm:text-3xl">
              Tanpa instal, bisa dipasang
            </h3>
            <p class="max-w-md text-slate-500">
              Berjalan penuh di browser HP dan bisa dipasang sebagai aplikasi di layar utama.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================= PERAN ======================= -->
    <section id="kendali" class="scroll-mt-24 bg-slate-50">
      <div class="mx-auto flex max-w-6xl flex-col gap-8 px-4 py-16">
        <div class="flex flex-col gap-2">
          <p class="text-sm font-medium text-desa-dark-green">Transparan</p>
          <h2 class="font-display text-3xl font-semibold leading-tight sm:text-4xl">
            Tiap peran, tiap langkah tercatat
          </h2>
        </div>
        <div class="grid gap-3 sm:grid-cols-3">
          <div
            v-for="r in roles"
            :key="r.role"
            class="flex items-center gap-4 rounded-2xl border border-slate-200 bg-white p-5"
          >
            <span
              class="flex size-12 shrink-0 items-center justify-center rounded-2xl bg-slate-100"
            >
              <AppIcon :name="r.icon" class="text-desa-dark-green" />
            </span>
            <div class="flex flex-col">
              <span class="font-semibold">{{ r.role }}</span>
              <span class="text-sm text-slate-500">{{ r.body }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================= TANYA JAWAB ======================= -->
    <section id="faq" class="scroll-mt-24 border-y border-slate-100 bg-white">
      <div class="mx-auto flex max-w-3xl flex-col gap-8 px-4 py-16">
        <div class="flex flex-col gap-2 text-center">
          <p class="text-sm font-medium text-desa-dark-green">Tanya jawab</p>
          <h2 class="font-display text-3xl font-semibold leading-tight sm:text-4xl">
            Masih penasaran?
          </h2>
        </div>

        <ul class="flex flex-col gap-3">
          <li
            v-for="(item, i) in faqs"
            :key="item.q"
            class="overflow-hidden rounded-2xl border border-slate-200 bg-white"
          >
            <button
              type="button"
              class="flex w-full items-center justify-between gap-4 p-5 text-left font-medium transition-colors hover:bg-slate-50"
              :aria-expanded="openFaq === i"
              @click="toggleFaq(i)"
            >
              <span>{{ item.q }}</span>
              <AppIcon
                name="arrow-down"
                :class="[
                  'size-5! shrink-0 text-desa-dark-green transition-transform duration-300',
                  openFaq === i ? 'rotate-180' : '',
                ]"
              />
            </button>
            <div v-show="openFaq === i" class="px-5 pb-5 text-sm leading-relaxed text-slate-500">
              {{ item.a }}
            </div>
          </li>
        </ul>
      </div>
    </section>

    <!-- ======================= CTA ======================= -->
    <section v-if="!auth.isLoggedIn" class="bg-slate-50 px-4 py-16">
      <div
        class="gradient-horizontal relative mx-auto flex max-w-6xl flex-col gap-5 overflow-hidden rounded-3xl p-8 ring-1 ring-black/5 sm:flex-row sm:items-center sm:justify-between sm:p-12"
      >
        <KawungPattern />
        <div class="relative flex flex-col gap-1.5">
          <h2 class="font-display text-3xl font-semibold text-white">
            Siap mengurus keperluan desa?
          </h2>
          <p class="text-white/90">Daftar sekali, lalu ajukan dan pantau dari HP.</p>
        </div>
        <div class="relative flex flex-col gap-3 sm:flex-row">
          <RouterLink :to="{ name: 'register' }" :class="btnLightPrimary">
            Mulai gratis
            <AppIcon name="arrow-square-right" />
          </RouterLink>
          <RouterLink :to="{ name: 'login' }" :class="btnLightOutline">Masuk</RouterLink>
        </div>
      </div>
    </section>
  </div>
</template>
