<script setup>
import { computed } from 'vue'

// Donut komposisi: part-to-whole dengan warna status + legenda (identitas tidak
// hanya lewat warna — tiap segmen punya label & angka).
const props = defineProps({
  label: { type: String, required: true },
  items: { type: Array, required: true }, // [{ label, value, color }] color = hex
  centerLabel: { type: String, default: 'total' },
})

const total = computed(() => props.items.reduce((sum, i) => sum + (i.value || 0), 0))

// Keliling lingkaran dibuat ~100 (r = 15.915) agar dasharray memakai persen langsung.
const segments = computed(() => {
  let acc = 0
  return props.items
    .filter((i) => i.value > 0)
    .map((i) => {
      const pct = total.value ? (i.value / total.value) * 100 : 0
      const seg = {
        ...i,
        pct,
        rounded: Math.round(pct),
        dash: `${Math.max(pct - 1.5, 0)} ${100 - Math.max(pct - 1.5, 0)}`,
        offset: 25 - acc,
      }
      acc += pct
      return seg
    })
})
</script>

<template>
  <div class="flex flex-col gap-4 rounded-2xl border border-desa-grey p-5">
    <h3 class="font-semibold">{{ label }}</h3>

    <p v-if="!total" class="text-sm text-desa-secondary">Belum ada data pada periode ini.</p>

    <div v-else class="flex items-center gap-5">
      <div class="relative size-28 shrink-0">
        <svg viewBox="0 0 42 42" class="size-full" role="img" :aria-label="label">
          <circle cx="21" cy="21" r="15.915" fill="none" class="stroke-desa-background" stroke-width="5" />
          <circle
            v-for="seg in segments"
            :key="seg.label"
            cx="21"
            cy="21"
            r="15.915"
            fill="none"
            stroke-width="5"
            stroke-linecap="butt"
            :stroke="seg.color"
            :stroke-dasharray="seg.dash"
            :stroke-dashoffset="seg.offset"
          >
            <title>{{ seg.label }}: {{ seg.value }} ({{ seg.rounded }}%)</title>
          </circle>
        </svg>
        <div class="absolute inset-0 grid place-items-center text-center">
          <div>
            <p class="text-2xl leading-none font-semibold">{{ total }}</p>
            <p class="text-[10px] font-medium text-desa-secondary">{{ centerLabel }}</p>
          </div>
        </div>
      </div>

      <ul class="flex min-w-0 flex-1 flex-col gap-2 text-sm">
        <li v-for="seg in segments" :key="seg.label" class="flex items-center gap-2">
          <span class="size-2.5 shrink-0 rounded-full" :style="{ backgroundColor: seg.color }" />
          <span class="min-w-0 flex-1 truncate text-desa-secondary">{{ seg.label }}</span>
          <span class="shrink-0 font-semibold">{{ seg.value }}</span>
          <span class="w-9 shrink-0 text-right text-xs text-desa-secondary">{{ seg.rounded }}%</span>
        </li>
      </ul>
    </div>
  </div>
</template>
