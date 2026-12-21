<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'

import AppAlert from '@/components/ui/AppAlert.vue'
import AppButton from '@/components/ui/AppButton.vue'
import AppIcon from '@/components/ui/AppIcon.vue'
import AppInput from '@/components/ui/AppInput.vue'
import AppSelect from '@/components/ui/AppSelect.vue'
import { api, downloadFile, errorMessage } from '@/lib/api'
import {
  complaintStatusColors,
  complaintStatusLabels,
  decimal,
  letterStatusColors,
  letterStatusLabels,
  periodOptions,
  periodRange,
  recapTiles,
  regionParams,
  regionSelectOptions,
} from '@/lib/recap'
import { useAuthStore } from '@/stores/auth'

import BarList from './BarList.vue'
import DonutChart from './DonutChart.vue'

// Rekap surat, laporan, dan rating per periode untuk wilayah akun (PRD 6.8), plus
// ekspor Excel/PDF untuk RW dan operator (PRD 6.10). Backend menentukan scope;
// filter wilayah di sini hanya bisa mempersempitnya.
const auth = useAuthStore()
const canExport = computed(() => auth.hasRole('rw', 'operator'))

const preset = ref('this-month')
const custom = reactive(periodRange('this-month'))
const region = ref('all')

const summary = ref(null)
const loading = ref(true)
const error = ref('')
// Daftar RW/RT untuk pilihan filter, dari muatan pertama (tanpa filter wilayah).
const regionSource = ref(null)
const expanded = ref(new Set())

const exporting = ref('')
const exportError = ref('')

const range = computed(() => (preset.value === 'custom' ? custom : periodRange(preset.value)))
const params = computed(() => ({
  from: range.value.from,
  to: range.value.to,
  ...regionParams(region.value),
}))

const regionOptions = computed(() => {
  const source = regionSource.value
  return source ? regionSelectOptions({ ...source.scope, rws: source.rws, rts: source.rts }) : []
})

const tiles = computed(() => (summary.value ? recapTiles(summary.value) : []))

const statusItems = (counts, labels, colors = {}) =>
  Object.entries(labels).map(([key, label]) => ({ label, total: counts[key] ?? 0, color: colors[key] }))
const rankItems = (items) => items.map((item) => ({ label: item.name, total: item.total }))

const letterStatus = computed(() =>
  statusItems(summary.value.letters.by_status, letterStatusLabels, letterStatusColors),
)
const complaintStatus = computed(() =>
  statusItems(summary.value.complaints.by_status, complaintStatusLabels, complaintStatusColors),
)
const escalatedStatus = computed(() =>
  statusItems(
    summary.value.complaints.escalated_village.by_status,
    complaintStatusLabels,
    complaintStatusColors,
  ).filter((item) => item.total > 0),
)

// Donut komposisi surat & laporan (warna status: selesai/berjalan/ditolak/batal).
const letterDonut = computed(() => {
  const l = summary.value.letters
  return [
    { label: 'Selesai', value: l.completed, color: '#34613a' },
    { label: 'Berjalan', value: l.active, color: '#fbad4a' },
    { label: 'Ditolak', value: l.rejected, color: '#ff5070' },
    { label: 'Dibatalkan', value: l.cancelled, color: '#b4bdb7' },
  ]
})
const complaintDonut = computed(() => {
  const c = summary.value.complaints
  return [
    { label: 'Selesai', value: c.resolved, color: '#34613a' },
    { label: 'Berjalan', value: c.active, color: '#fbad4a' },
    { label: 'Ditolak', value: c.rejected, color: '#ff5070' },
  ]
})

// Warna chip ikon kartu metrik — beragam, tidak didominasi hijau.
const tileChip = {
  green: 'bg-desa-dark-green',
  blue: 'bg-desa-blue',
  orange: 'bg-desa-orange',
  yellow: 'bg-desa-yellow',
}
const tileTone = (icon) =>
  ({
    'document-text': 'blue',
    timer: 'green',
    note: 'orange',
    'arrow-square-right': 'blue',
    'tick-circle': 'yellow',
  })[icon] ?? 'green'

// Tabel wilayah: desa → per RW (bisa dibuka per RT), RW → per RT. RT tidak punya rincian.
const regionRows = computed(() => {
  const s = summary.value
  if (!s) return []
  if (s.scope.level === 'village') {
    return s.rws.flatMap((rw) => [
      { ...rw, key: `rw-${rw.id}`, name: rw.label, group: true },
      ...(expanded.value.has(rw.id)
        ? s.rts
            .filter((rt) => rt.rw.id === rw.id)
            .map((rt) => ({ ...rt, key: `rt-${rt.id}`, name: rt.label, child: true }))
        : []),
    ])
  }
  if (s.scope.level === 'rw') {
    return s.rts.map((rt) => ({ ...rt, key: `rt-${rt.id}`, name: rt.label }))
  }
  return []
})

function toggle(id) {
  const next = new Set(expanded.value)
  if (!next.delete(id)) next.add(id)
  expanded.value = next
}

let requestId = 0
async function load() {
  if (!range.value.from || !range.value.to) return
  const id = ++requestId
  loading.value = true
  error.value = ''
  try {
    const { data } = await api.get('/recap', { params: params.value })
    if (id !== requestId) return
    summary.value = data.data
    if (region.value === 'all') regionSource.value = data.data
  } catch (err) {
    if (id !== requestId) return
    error.value = errorMessage(err, 'Rekap tidak bisa dimuat.')
  } finally {
    if (id === requestId) loading.value = false
  }
}

async function exportAs(format) {
  exporting.value = format
  exportError.value = ''
  try {
    await downloadFile('/recap/export', { ...params.value, format }, `rekap-deswara.${format}`)
  } catch (err) {
    exportError.value = errorMessage(err, 'Ekspor gagal. Coba lagi.')
  } finally {
    exporting.value = ''
  }
}

// Saat beralih ke "Pilih tanggal", mulai dari rentang yang sedang tampil.
watch(preset, (value, old) => {
  if (value === 'custom' && old !== 'custom') Object.assign(custom, periodRange(old))
})
watch(params, load, { deep: true })
onMounted(load)
</script>

<template>
  <section
    class="flex flex-col gap-5 rounded-2xl bg-white p-5 sm:gap-6 sm:p-8"
    aria-labelledby="recap-title"
  >
    <div class="flex flex-col justify-between gap-4 md:flex-row md:items-start">
      <div class="flex flex-col gap-1">
        <h2 id="recap-title" class="text-lg font-semibold">Rekap layanan</h2>
        <p class="text-sm text-desa-secondary">
          <template v-if="summary">{{ summary.scope.label }} · {{ summary.period.label }}</template>
          <template v-else>Surat, laporan, dan rating per periode.</template>
        </p>
      </div>
      <div v-if="canExport" class="grid grid-cols-2 gap-3 sm:flex sm:flex-wrap">
        <AppButton
          variant="secondary"
          :loading="exporting === 'xlsx'"
          :disabled="!!exporting || loading"
          @click="exportAs('xlsx')"
        >
          <AppIcon v-if="exporting !== 'xlsx'" name="document-download" />
          <span class="sm:hidden">Excel</span><span class="hidden sm:inline">Unduh Excel</span>
        </AppButton>
        <AppButton
          variant="secondary"
          :loading="exporting === 'pdf'"
          :disabled="!!exporting || loading"
          @click="exportAs('pdf')"
        >
          <AppIcon v-if="exporting !== 'pdf'" name="document-download" />
          <span class="sm:hidden">PDF</span><span class="hidden sm:inline">Unduh PDF</span>
        </AppButton>
      </div>
    </div>

    <div class="grid gap-4 sm:grid-cols-2 xl:grid-cols-4">
      <AppSelect v-model="preset" label="Periode" icon="calendar-2" :options="periodOptions" />
      <template v-if="preset === 'custom'">
        <AppInput v-model="custom.from" label="Dari tanggal" type="date" :max="custom.to" />
        <AppInput v-model="custom.to" label="Sampai tanggal" type="date" :min="custom.from" />
      </template>
      <AppSelect
        v-if="regionOptions.length"
        v-model="region"
        label="Wilayah"
        icon="location"
        :options="regionOptions"
      />
    </div>

    <AppAlert v-if="exportError">{{ exportError }}</AppAlert>
    <AppAlert v-if="error">{{ error }}</AppAlert>
    <p v-else-if="loading && !summary" class="font-medium text-desa-secondary">Memuat rekap…</p>

    <div
      v-if="summary"
      :class="['flex flex-col gap-6 transition-opacity', loading && 'opacity-60']"
      :aria-busy="loading"
    >
      <ul class="grid grid-cols-2 gap-3 lg:grid-cols-3">
        <li
          v-for="tile in tiles"
          :key="tile.label"
          class="flex flex-col gap-3 rounded-2xl border border-desa-grey bg-white p-4 sm:p-5"
        >
          <span
            :class="[
              'flex size-10 items-center justify-center rounded-xl text-white',
              tileChip[tileTone(tile.icon)],
            ]"
          >
            <AppIcon :name="tile.icon" class="size-5!" />
          </span>
          <div class="flex flex-col gap-0.5">
            <p class="text-2xl leading-8 font-semibold sm:text-[28px] sm:leading-9">
              {{ tile.value }}
              <span v-if="tile.unit" class="text-base font-medium text-desa-secondary">{{
                tile.unit
              }}</span>
            </p>
            <p class="text-sm leading-5 font-medium text-desa-black">{{ tile.label }}</p>
            <p class="text-xs leading-4 text-desa-secondary sm:text-sm sm:leading-5">
              {{ tile.caption }}
            </p>
          </div>
        </li>
      </ul>

      <div class="grid gap-4 sm:grid-cols-2">
        <DonutChart label="Komposisi surat" :items="letterDonut" center-label="surat" />
        <DonutChart label="Komposisi laporan" :items="complaintDonut" center-label="laporan" />
      </div>

      <div class="grid gap-4 lg:grid-cols-2">
        <div class="rounded-2xl border border-desa-grey p-5">
          <BarList label="Status surat" :items="letterStatus" bar-class="bg-desa-dark-green" />
        </div>
        <div class="rounded-2xl border border-desa-grey p-5">
          <BarList label="Status laporan" :items="complaintStatus" bar-class="bg-desa-orange" />
        </div>
        <div class="rounded-2xl border border-desa-grey p-5">
          <BarList
            label="Layanan surat terbanyak"
            :items="rankItems(summary.letters.top_services)"
            empty-text="Belum ada surat pada periode ini."
          />
        </div>
        <div class="rounded-2xl border border-desa-grey p-5">
          <BarList
            label="Kategori laporan terbanyak"
            :items="rankItems(summary.complaints.top_categories)"
            bar-class="bg-desa-yellow"
            empty-text="Belum ada laporan pada periode ini."
          />
        </div>
        <div
          v-if="summary.scope.level === 'village'"
          class="rounded-2xl border border-desa-grey p-5"
        >
          <BarList
            label="Laporan eskalasi ke desa"
            :items="escalatedStatus"
            bar-class="bg-desa-red"
            empty-text="Tidak ada laporan yang dieskalasi ke desa pada periode ini."
          />
        </div>
      </div>

      <div v-if="regionRows.length" class="flex flex-col gap-3">
        <h3 class="font-semibold">
          {{ summary.scope.level === 'village' ? 'Per RW dan RT' : 'Per RT' }}
        </h3>
        <!-- HP: satu kartu per wilayah, tanpa tabel yang harus digeser. -->
        <ul class="flex flex-col gap-2 md:hidden">
          <li
            v-for="row in regionRows"
            :key="row.key"
            :class="[
              'flex flex-col gap-3 rounded-2xl border p-4',
              row.child
                ? 'ml-4 border-desa-grey bg-desa-background/30'
                : 'border-desa-grey',
            ]"
          >
            <button
              v-if="row.group"
              type="button"
              class="flex items-center justify-between gap-3 text-left font-semibold"
              :aria-expanded="expanded.has(row.id)"
              @click="toggle(row.id)"
            >
              {{ row.name }}
              <span class="flex items-center gap-1 text-xs font-medium text-desa-dark-green">
                {{ expanded.has(row.id) ? 'Tutup RT' : 'Lihat RT' }}
                <AppIcon
                  name="arrow-down"
                  :class="['size-4! transition-transform', expanded.has(row.id) && 'rotate-180']"
                />
              </span>
            </button>
            <p v-else class="font-semibold">{{ row.name }}</p>
            <dl class="grid grid-cols-2 gap-2 text-sm">
              <div
                v-for="[label, value] in [
                  ['Surat masuk', row.letters.total],
                  ['Surat selesai', row.letters.completed],
                  ['Laporan masuk', row.complaints.total],
                  ['Laporan berjalan', row.complaints.active],
                ]"
                :key="label"
                class="flex flex-col gap-0.5 rounded-xl bg-desa-background/50 px-3 py-2"
              >
                <dt class="text-xs font-medium text-desa-secondary">{{ label }}</dt>
                <dd class="text-lg leading-6 font-semibold">{{ value }}</dd>
              </div>
            </dl>
            <div class="flex items-center justify-between gap-3 text-sm">
              <span class="min-w-0 truncate text-desa-secondary">
                <template v-if="row.top_category"
                  >Terbanyak:
                  <span class="font-medium text-desa-black">{{ row.top_category.name }}</span>
                  ({{ row.top_category.total }})</template
                >
                <template v-else>Belum ada laporan</template>
              </span>
              <span class="flex shrink-0 items-center gap-1 font-semibold">
                <span class="font-normal text-desa-secondary">Rating</span>
                {{ decimal(row.ratings.average) }}
                <span v-if="row.ratings.total" class="font-normal text-desa-secondary"
                  >({{ row.ratings.total }})</span
                >
              </span>
            </div>
          </li>
        </ul>

        <div class="hidden overflow-x-auto rounded-2xl border border-desa-grey md:block">
          <table
            class="w-full min-w-[720px] border-collapse text-left text-sm [&_td]:border [&_td]:border-desa-grey [&_th]:border [&_th]:border-desa-grey"
          >
            <thead class="bg-desa-background/60 text-desa-secondary">
              <tr>
                <th scope="col" class="px-4 py-3 font-medium">Wilayah</th>
                <th scope="col" class="px-3 py-3 text-right font-medium">Surat masuk</th>
                <th scope="col" class="px-3 py-3 text-right font-medium">Surat selesai</th>
                <th scope="col" class="px-3 py-3 text-right font-medium">Laporan masuk</th>
                <th scope="col" class="px-3 py-3 text-right font-medium">Laporan berjalan</th>
                <th scope="col" class="px-3 py-3 font-medium">Kategori terbanyak</th>
                <th scope="col" class="px-4 py-3 text-right font-medium">Rating</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="row in regionRows"
                :key="row.key"
                :class="['border-t border-desa-grey', row.child && 'bg-desa-background/30']"
              >
                <th scope="row" class="px-4 py-3 font-semibold">
                  <button
                    v-if="row.group"
                    type="button"
                    class="flex items-center gap-2 hover:text-desa-dark-green"
                    :aria-expanded="expanded.has(row.id)"
                    @click="toggle(row.id)"
                  >
                    <AppIcon
                      name="arrow-down"
                      :class="[
                        'size-4! transition-transform',
                        !expanded.has(row.id) && '-rotate-90',
                      ]"
                    />
                    {{ row.name }}
                  </button>
                  <span v-else :class="row.child && 'pl-6 font-medium'">{{ row.name }}</span>
                </th>
                <td class="px-3 py-3 text-right">{{ row.letters.total }}</td>
                <td class="px-3 py-3 text-right">{{ row.letters.completed }}</td>
                <td class="px-3 py-3 text-right">{{ row.complaints.total }}</td>
                <td class="px-3 py-3 text-right">{{ row.complaints.active }}</td>
                <td class="px-3 py-3">
                  <template v-if="row.top_category"
                    >{{ row.top_category.name }}
                    <span class="text-desa-secondary"
                      >({{ row.top_category.total }})</span
                    ></template
                  >
                  <span v-else class="text-desa-secondary">—</span>
                </td>
                <td class="px-4 py-3 text-right whitespace-nowrap">
                  {{ decimal(row.ratings.average) }}
                  <span v-if="row.ratings.total" class="text-desa-secondary"
                    >({{ row.ratings.total }})</span
                  >
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <p
          v-if="summary.scope.level === 'village'"
          class="hidden text-sm text-desa-secondary md:block lg:hidden"
        >
          Geser tabel ke samping untuk melihat semua kolom. Ketuk nama RW untuk melihat RT-nya.
        </p>
      </div>

      <p class="text-sm text-desa-secondary">
        Surat dan laporan dihitung dari yang masuk pada periode ini; rating dari yang diberikan pada
        periode ini.<template v-if="canExport"> Berkas ekspor berisi angka yang sama.</template>
      </p>
    </div>
  </section>
</template>
