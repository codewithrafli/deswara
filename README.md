# Deswara — Platform Layanan Administrasi Warga Desa Berjenjang

**Kategori:** B — Organizational Management & Governance
**Tim:** Shera
**Perguruan Tinggi:** Telkom University Purwokerto
**Status proyek:** Siap dinilai

---

## 1. Ringkasan Proyek

Deswara adalah platform web layanan administrasi warga tingkat desa yang menyatukan
tiga alur tata kelola organisasi dalam satu antarmuka: **pengajuan surat pengantar
dengan persetujuan berjenjang RT → RW → Desa**, **pelaporan warga dengan pelacakan
status**, dan **pengumuman bertarget per wilayah**. Setiap permohonan bergerak lewat
rantai persetujuan yang transparan — warga dapat memantau posisi berkasnya secara
real-time, bahkan tanpa login lewat halaman cek tiket publik.

Tujuannya menghapus proses manual (datang ke kantor desa, menunggu tanpa kejelasan
status, pencatatan tercerai-berai) dan menggantinya dengan satu sistem digital yang
tertib, dapat diaudit, dan ramah perangkat genggam — sesuai konteks pengguna desa
yang mayoritas mengakses lewat ponsel.

## 2. Kategori Studi Kasus

**Kategori B — Organizational Management & Governance.**

Deswara menjawab kategori ini secara langsung: pengajuan layanan/permohonan berkas,
proses persetujuan berjenjang (multi-level approval RT → RW → Desa), serta pemantauan
status yang transparan untuk warga maupun pengurus.

## 3. Fitur Utama

| No. | Fitur | Peran pengguna | Keterangan |
| --- | --- | --- | --- |
| 1 | Pengajuan surat pengantar berjenjang | Warga, Ketua RT, Ketua RW, Operator/Kepala Desa | Form dinamis per jenis layanan + lampiran. Alur status: diajukan → diverifikasi RT → disetujui RW → diterima desa → siap → diambil. Timeline tiap tahap tercatat. |
| 2 | Cek tiket publik (tanpa login) | Umum | Warga/pengurus memantau posisi berkas lewat nomor tiket, transparan tanpa akun. |
| 3 | Pelaporan warga + peta | Warga, Pengurus | Laporan berkategori, hingga 3 foto (dikompres di sisi klien), titik lokasi via geolokasi. Peta hotspot (Leaflet/OpenStreetMap) untuk pengurus. |
| 4 | Pengumuman bertarget | Ketua RT, Ketua RW, Operator | Sasaran desa/RW/RT, penjadwalan terbit, bagikan ke WhatsApp. |
| 5 | Rekap & ekspor | Ketua RW, Operator | Rekap layanan per periode & wilayah, rincian per RW/RT, ekspor Excel/PDF. |
| 6 | Penilaian layanan (rating) | Warga | Warga menilai layanan yang selesai; rata-rata masuk rekap. |
| 7 | Asisten AI (opsional) | Pengurus | Ask Deswara (tanya-jawab data wilayah sendiri), Ringkasan Bulanan, dan Smart Complaint (saran kategori/urgensi) — semua bersifat **saran**, keputusan tetap di tangan pengurus dan tercatat. |
| 8 | Verifikasi akun warga berjenjang | Ketua RT, Operator | Akun warga baru diverifikasi oleh RT sebelum dapat mengajukan layanan. |
| 9 | QR verifikasi surat | Umum | Setiap surat PDF memuat kode QR menuju halaman cek-tiket, sehingga keaslian dan status surat dapat diverifikasi secara daring dengan memindai. |

## 4. Teknologi yang Digunakan

- **Frontend:** Vue 3 (Composition API) · Vite · Vue Router · Pinia · Tailwind CSS v4 ·
  Axios · Leaflet (peta). PWA (installable, service worker, dukungan offline shell).
- **Sumber data:** REST API (backend Laravel + Sanctum, sesi cookie SPA) — repositori ini
  adalah **lapisan frontend**; data demonstrasi disediakan melalui API live. Lihat §6.
- **Hosting / live deployment:** https://deswara.my.id (publik, dapat diakses juri selama
  masa penilaian).

## 5. Alur Pengguna

**Alur utama — Surat pengantar berjenjang:**

1. Warga masuk → **Ajukan Surat** → pilih jenis layanan dari katalog.
2. Isi formulir dinamis sesuai jenis layanan + unggah lampiran → kirim.
3. **Ketua RT** memverifikasi → **Ketua RW** menyetujui → **Operator/Kepala Desa**
   menerima, menandai siap, lalu diambil/selesai.
4. Warga memantau status di "Surat Saya" atau lewat **Cek Tiket** publik, dan mengunduh
   PDF surat saat selesai. Setiap perubahan tahap tampil pada timeline.

**Alur pendukung — Laporan warga:** buat laporan (kategori + foto + lokasi) → pengurus
verifikasi → tindak lanjut/teruskan → selesai, dengan pemetaan hotspot bagi pengurus.

**Alur pendukung — Pengumuman:** pengurus menyusun pengumuman bertarget wilayah,
menjadwalkan terbit, dan membagikannya.

## 6. Menjalankan Karya

> Repositori ini adalah **frontend** Deswara. Untuk penilaian, cara termudah adalah
> membuka **live deployment** di https://deswara.my.id (data demonstrasi sudah tersedia).
> Menjalankan secara lokal memerlukan arah ke REST API.

**Kebutuhan sistem**

- Node.js `^22.18.0` atau `>= 24.12.0`
- npm (bawaan Node)

**Langkah instalasi & menjalankan (mode pengembangan)**

```bash
npm install
# Arahkan proxy API ke backend (API live atau backend lokal Anda):
#   VITE_API_PROXY_TARGET=https://deswara.my.id
npm run dev        # http://localhost:5173
```

**Build produksi**

```bash
npm run build      # keluaran di dist/
npm run preview    # pratinjau hasil build
```

**Sumber data contoh:** API live menyediakan akun & data demonstrasi siap pakai
(lihat §9). Semua alur utama dapat diselesaikan dengan data contoh tersebut.

## 7. Pengujian Fungsional

| Skenario | Hasil yang diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- |
| Buka menu utama (dasbor per peran) | Kartu modul sesuai peran tampil, navigasi berpindah halaman | Sesuai | ✅ |
| Alur utama: warga mengajukan surat → RT verifikasi → RW setujui → desa selesai | Status berpindah bertahap, timeline terisi, PDF dapat diunduh | Sesuai | ✅ |
| Cek tiket publik tanpa login | Status berkas tampil dari nomor tiket | Sesuai | ✅ |
| Laporan warga + titik lokasi di peta | Laporan tersimpan, muncul di peta hotspot | Sesuai | ✅ |
| Validasi formulir (field kosong/salah) | Pesan error inline + `aria-invalid`, kiriman ditolak | Sesuai | ✅ |
| **Navigasi dengan papan ketik (Tab/Enter/Esc)** | Elemen interaktif terjangkau keyboard, fokus terlihat, modal dapat ditutup dengan Esc | Sesuai | ✅ |
| **Tampilan mobile (lebar ponsel)** | Tata letak adaptif: bottom-tab, bottom-sheet, tanpa scroll horizontal | Sesuai | ✅ |
| Ekspor rekap (Excel/PDF) | Berkas terunduh, tanpa data pribadi sensitif | Sesuai | ✅ |

## 8. Tautan Karya

- **Website (live):** https://deswara.my.id
- **Repositori sumber (frontend):** https://github.com/codewithrafli/deswara
- **Video demonstrasi (maks. 3 menit):** https://www.youtube.com/watch?v=JdNpxyrdUbI
- **Dokumen ringkasan (PDF 3–5 halaman):** Dilampirkan pada formulir pengumpulan AXIS 2026

## 9. Akun Demonstrasi untuk Juri

Akun dan kredensial demonstrasi disediakan **secara privat melalui formulir pengumpulan
resmi** (tidak dicantumkan pada repositori publik). Peran yang tersedia untuk pengujian:

- Operator Desa
- Kepala Desa
- Ketua RW
- Ketua RT
- Warga (terverifikasi) dan Warga (belum diverifikasi)

Alur utama dapat diselesaikan penuh dengan akun-akun ini pada data contoh.

## 10. Tim Pengembang

> Dicantumkan atas persetujuan seluruh anggota. **Tanpa NIM, nomor telepon, atau data
> pribadi lain** (sesuai ketentuan pengumpulan).

- Muhamad Rafli Al Farizqi — Ketua Tim
- Grashela Ayudia Prameswari

Program Studi: Teknik Informatika · Perguruan Tinggi: Telkom University Purwokerto

## 11. Lisensi dan Atribusi

- **Kode sumber:** MIT (lihat berkas LICENSE) — karya orisinal tim.
- **Pustaka open source:** Vue, Vite, Vue Router, Pinia, Tailwind CSS, Axios, Leaflet —
  masing-masing di bawah lisensi MIT/BSD sesuai paket terkait.
- **Peta:** ubin peta © OpenStreetMap contributors (ODbL), ditampilkan via Leaflet.
- **Font:** Lexend Deca (SIL Open Font License) via Google Fonts.
- **Ikon & aset:** Iconsax.

Seluruh pustaka digunakan sesuai ketentuan lisensinya.
