# Changelog

## v1.1 — 2026-11-28 (audit & revisi deploy GitHub)

Temuan audit: `index.html` di GitHub (`main`) ternyata masih build lama —
yang terpasang dari deploy sebelumnya hanya `<head>`-nya saja. Isi halaman
masih versi sebelum pemasangan logo & nama lengkap:

- Logo tidak tampil di sampul maupun header (0 referensi `logo.png`).
- Judul sampul masih disingkat "Glosarium AI, ML, Data Science, …" —
  di `<h1>` sampul dan di kamus i18n ID & EN (`coverTitle`).

Revisi di v1.1: `index.html` diganti utuh dengan build terbaru yang sama
persis dengan versi live di Space Muse (bukan tempelan head):

- Logo tampil di sampul buku dan di header setelah buku dibuka.
- Artificial Intelligence & Machine Learning ditulis lengkap (tidak
  disingkat) di: judul sampul ID/EN, judul & subjudul header (mengikuti
  toggle ID/EN), `<title>`, meta description, OG/Twitter, teks di dalam
  gambar `logo.png`, dan deskripsi di `og-image.png`. DS, DA, DE tetap
  disingkat.
- Kalimat meta sampul tanpa "ID / EN": "No. 0001–1410 · Buku 48 istilah"
  (EN: "No. 0001–1410 · 48-term books"). Toggle bahasa tetap berfungsi.
- Favicon lengkap di root repo: `favicon.ico`, 16/32/64/180/192/512.
- README: judul memakai nama lengkap. DEPLOY: langkah verifikasi
  ditambah cek logo sampul & nama lengkap, dan aturan mengganti
  `index.html` secara utuh setiap update.

File yang berubah di v1.1: `index.html`, `README.md`, `CHANGELOG.md`,
`DEPLOY.md`. (`logo.png` & `og-image.png` versi nama lengkap sudah ada
di repo dari commit sebelumnya dan tidak berubah.)

## v1.0 — 2026-11-28 (deploy pertama, glossary.sigitadi.id)

- 1.410 entri, 62 kategori: 1.000 AI/ML (PDF handbook v2.0) + 226 DS/DA/DE +
  184 dari riset mendalam (Google, KDnuggets, IBM, Azure, The Data Community).
- Tema Field Notes / Catatan Lapangan: sampul, spec-sheet 01–08, Buku 48,
  stempel edisi, pola kertas Bergaris/Titik-titik/Polos, Kertas Polos.
- Label AI/ML untuk kategori 1–50 (ML 26/520, AI 22/440, AI & ML 2/40).
- Toggle ID/EN dari sampul, default mengikuti bahasa browser/OS, pilihan
  tersimpan dan tersinkron dengan toolbar.
- Pita & catatan persisten via localStorage, ekspor/impor JSON.
- Animasi buka buku dan geser halaman; paginasi 10 di semua tampilan.
- Footer dan sampul: © sigitadi.id - 2026, link https://sigitadi.id.
- Perbaikan audit: filter Saring & Tampilan selalu beralih ke Indeks,
  semua istilah bisa diklik ke spec sheet, scroll langsung ke detail,
  pola kertas halus di belakang teks.

## v0.3 — 2026-11-28 (Muse, v3)

- Rebuild Field Notes dengan 1.226 entri, lalu ekspansi ke 1.410 entri.

## v0.2 — 2026-11-28 (Muse, v2)

- Rebuild tema Field Notes, 1.226 entri.

## v0.1 — 2026-11-28 (Muse, v1)

- Glosarium interaktif pertama, 71 istilah kurasi, tema generik.
