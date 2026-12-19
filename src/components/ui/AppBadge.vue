<script setup>
defineProps({
  variant: { type: String, default: 'neutral' }, // neutral | success | warning | danger | info
})

const styles = {
  // Lencana umum (dipakai badge polos & urgencyBadge).
  neutral: 'bg-desa-background text-desa-secondary',
  success: 'bg-desa-foreshadow text-desa-dark-green',
  warning: 'bg-desa-yellow/15 text-[#8a5300]',
  danger: 'bg-desa-red/10 text-[#b0203f]',
  info: 'bg-desa-blue/10 text-desa-blue',

  // Tone per-status: warna SOLID penuh (bedanya jelas), serasi dengan bar rekap
  // (hue dari lib/recap.js letterStatusColors & complaintStatusColors).
  submitted: 'bg-[#64748b] text-white', // slate
  rt_verified: 'bg-[#0284c7] text-white', // sky (surat)
  verified: 'bg-[#0284c7] text-white', // sky (laporan)
  rw_approved: 'bg-[#0d9488] text-white', // teal (surat)
  forwarded: 'bg-[#0d9488] text-white', // teal (laporan)
  village_received: 'bg-[#6f8f37] text-white', // olive (surat)
  ready_for_pickup: 'bg-[#fbad4a] text-[#5c3a00]', // amber (surat)
  in_progress: 'bg-[#fbad4a] text-[#5c3a00]', // amber (laporan)
  completed: 'bg-[#34613a] text-white', // green (surat)
  resolved: 'bg-[#34613a] text-white', // green (laporan)
  rejected: 'bg-[#ff5070] text-white', // red
  cancelled: 'bg-[#c0c6cc] text-[#334155]', // grey/slate
}
</script>

<template>
  <span
    :class="[
      'inline-flex shrink-0 items-center rounded-full px-3 py-1 text-xs leading-4 font-semibold',
      styles[variant],
    ]"
  >
    <slot />
  </span>
</template>
