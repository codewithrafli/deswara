<script setup>
import { useId } from 'vue'

// Motif batik kawung (lingkaran saling-kait) sebagai tekstur halus pada kartu/panel
// gradien. Taruh di dalam elemen ber-`relative overflow-hidden`; konten di atasnya
// beri `relative` agar tetap di depan.
defineProps({
  // Kelas warna garis motif (default garis putih tipis untuk panel gelap/hijau).
  colorClass: { type: String, default: 'text-white/[0.12]' },
})

const pid = `kawung-${useId()}`
</script>

<template>
  <svg
    :class="['pointer-events-none absolute inset-0 h-full w-full', colorClass]"
    aria-hidden="true"
  >
    <defs>
      <pattern :id="pid" width="80" height="80" patternUnits="userSpaceOnUse">
        <g fill="none" stroke="currentColor" stroke-width="1.25">
          <circle cx="0" cy="0" r="40" />
          <circle cx="80" cy="0" r="40" />
          <circle cx="0" cy="80" r="40" />
          <circle cx="80" cy="80" r="40" />
          <circle cx="40" cy="40" r="40" />
        </g>
      </pattern>
    </defs>
    <rect width="100%" height="100%" :fill="`url(#${pid})`" />
  </svg>
</template>
