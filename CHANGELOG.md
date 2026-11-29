# Changelog

## v1.6 — 2026-11-29 (konteks & contoh EN natural per entri, bukan template; 2.865.916 byte)

Menjawab temuan Sigit bahwa konteks EN v1.5 masih terlalu pendek dan
contohnya masih mengulang "a team uses...". Perbaikan template v1.5 memang
hanya darurat; v1.6 menulis ulang sungguhan:

- **1.226 konteks EN dan 1.226 contoh EN ditulis natural per entri**,
  diterjemahkan satu per satu dari teks Indonesia yang memang spesifik
  per entri (median konteks 20 kata, sebelumnya 5–6 kata). 0 kalimat yang
  sama berulang, 0 fragmen template ("a team uses/applies", "checks the
  result", "in real-world"), 0 konteks diawali template pendek
  "Used in {kategori}." — mis. No. 2 ML: "A bank uses ML to judge
  whether a loan application is at risk of defaulting, based on data
  from previous applications."; No. 826 Data poisoning: konteks
  menjelaskan penyerang memasukkan data palsu, contohnya tim menemukan
  sampel beracun setelah model salah klasifikasi.
- **Awalan "Example:" di data dibersihkan** — label ditambahkan oleh
  kode saat render (baris 07), jadi tampil tepat sekali; konsisten dengan
  184 entri Section IV yang tidak disentuh sama sekali.
- **Tiga kesalahan sumber yang ditemukan saat penulisan ulang:**
  No. 104 HDBSCAN `arti_en` kacau ("Noise Extends density clustering…")
  ditulis ulang; No. 622 Base model contohnya menyebut "Foundation
  model" → "Base model" (ID + EN); No. 681 Training run `konteks_id`
  mengandung kata nyasar "Span" → dihapus.
- Aturan tetap dijaga: istilah kanonis Inggris tidak diterjemahkan,
  ejaan US, 0 em dash, 0 duplikasi "X (X)", 0 field kosong.

Data tetap 1.410 istilah, 62 kategori. Laporan penulisan ulang:
`workspace/research_notes/glosarium-natural-en/rewrite-report.md`,
dataset `entries_fixed_v16.json` (ditambah 3 koreksi sumber di atas).

## v1.5 — 2026-11-29 (audit total: template EN, konteks ganda, ejaan, kuis, legenda sumber; 2.738.784 byte)

Audit total seluruh kode ID & EN (laporan:
`workspace/research_notes/glosarium-audit-total/audit-total.md`, fix list
`fix-list.json`, script penerapan `apply_template_fixes.py` — semua temuan
dihitung dengan script, bukan sampel):

- **T1 — contoh EN 1.226 entri lama ditulis ulang dari template yang
  kaku.** Template lama "a team applies X … checks the outcome against
  their goal." diganti "a team {uses|applies} {istilah} in real-world
  {bidang} work and checks the result." — kata kerja per jenis istilah
  (`uses` kecuali Method), "real-world" yang natural, klausa filler
  dihapus. 12 contoh terburuk ditulis tangan natural (No. 826 Data
  poisoning, 889 Automation bias, 1059 NaN, 809 Offset, 870 Transparency,
  857 Pseudonymization, 122 TN, 208 EP, 541 Hallucination, 678 Data
  leakage, 551 Concept drift, 548 Catastrophic forgetting).
- **T2 — konteks EN baris 07 tidak lagi mengulang definisi baris 06.**
  "Used in {kategori} work. {arti}" menjadi "Used in {kategori}." —
  definisi sudah tampil di baris 06.
- **D3 — ejaan UK diseragamkan ke US** (87 hit, 46 entri: analyse→analyze,
  modelling→modeling, organisation→organization, visualisation→
  visualization, dst.). **D1/D2/D4** — typo "lewat lewat" (No. 165),
  "Experts experts" (No. 208), urutan kata terbalik (No. 1388).
  **D7** — field `category_id_name` basi disinkron (kat. 59 & 61).
  **D8a** — source No. 1152 "G5*"→"G5".
- **D8b — legenda kode sumber baris 08** ditambahkan di Sampul Dalam
  (ID & EN): G, G1–G9, K-*, IBM-C, IBM-KS, Az, DC — kode yang selama ini
  tampil tanpa penjelasan. Pemisah legenda memakai ": " (0 em dash di
  seluruh file, sesuai aturan).
- **D10 — soal kuis tidak lagi membocorkan jawaban.** Soal hanya
  menampilkan istilah (tanpa kepanjangan); kepanjangan tetap tampil di
  kotak jawaban setelah menjawab.
- **D11 — refresh memulihkan posisi baca.** `detailNo` dan halaman indeks
  ikut disimpan/dipulihkan — refresh dari spec-sheet kembali ke
  spec-sheet yang sama, bukan ke Indeks.
- **D12/D16 — nomor diseragamkan 4 digit** ("No. 0301" di indeks dan
  spec-sheet); kolom "Lompat ke No." menolak input non-angka seperti
  "301abc".
- **D9 — string UI:** kapitalisasi legAI/legML konsisten, coverTitle EN
  "Glossary: …", catsIntro EN tanpa "now", stempel BARU/NEW mengikuti
  bahasa aktif, key i18n mati (headSub, specExample) dihapus.

Data tetap 1.410 istilah, 62 kategori. Isi Indonesia tidak berubah.
Diverifikasi dari export: 0 template lama, 0 duplikasi "X (X)", 0 konteks
2-kalimat, 0 ejaan UK, 0 em dash, 0 field kosong, 0 full_id != full_en.

## v1.4.1 — 2026-11-29 (duplikasi "Istilah (Istilah)" di contoh baris 07)

Perbaikan lanjutan dari temuan 29 November 2026 malam, diterapkan di Space
lalu di-deploy utuh ke GitHub (`index.html` diganti seluruhnya):

- **Teks ganda "X (X)" di contoh baris 07 hilang.** 685 contoh berbahasa
  Inggris memakai pola "a team applies {istilah} ({kepanjangan})", dan
  untuk istilah yang kepanjangannya sama persis dengan namanya hasilnya
  dobel — mis. "Data poisoning (Data poisoning)" (No. 826), termasuk
  kasus bersarang "Bias (Statistical Bias) (Bias (Statistical Bias))".
  Kurung yang redundan dihapus dari data contoh; kepanjangan akronim yang
  memang informatif tidak disentuh ("AI (Artificial Intelligence)",
  "F1 (F1 Score)"). 0 duplikasi "X (X)" tersisa di semua field teks.
  Contoh Bahasa Indonesia tidak memiliki pola ini.

Data tetap 1.410 istilah, 62 kategori.

## v1.4 — 2026-11-29 (buku tetap terbuka setelah refresh, label "Example" ganda)

Dua perbaikan dari audit 29 November 2026 malam, diterapkan di Space lalu
di-deploy utuh ke GitHub (`index.html` diganti seluruhnya):

1. **Buku tidak lagi menutup saat refresh.** Status buka buku sebenarnya
   sudah disimpan setiap kali buku dibuka/ditutup, tapi tidak pernah
   dibaca kembali saat halaman dimuat — init selalu memaksa sampul.
   Sekarang status tersimpan itu dipulihkan saat load: kalau buku sedang
   terbuka saat refresh, halaman langsung kembali ke isi buku (posisi
   terakhir); kalau memang ditutup, sampul tetap tampil seperti biasa.
2. **Label "Example" ganda di spec-sheet baris 07 hilang.** 1.226 teks
   contoh berbahasa Inggris sudah diawali "Example: " di dalam datanya,
   lalu label baris 07 menambahkan "Example:" sekali lagi. Akses data
   contoh kini membersihkan awalan "Example:"/"Contoh:" saat ditampilkan,
   jadi label muncul tepat sekali — perbaikan yang sama berlaku di
   flashcard. Isi contoh tidak diubah.

Data tetap 1.410 istilah, 62 kategori.

## v1.3 — 2026-11-29 (navigasi, kursor, lompat nomor, kuis kontekstual)

Tujuh revisi UX dari audit 29 November 2026, diterapkan di Space lalu
di-deploy utuh ke GitHub (`index.html` diganti seluruhnya):

1. **Menu Unduh dihilangkan.** Tombol "Unduh Buku Ini (48 istilah)" di
   Buku 48 dihapus total (tombol, teks, fungsi, string ID/EN). Ekspor/
   impor catatan & pita tetap ada karena itu pengelolaan data tersimpan.
2. **Tombol Sebelum / Selanjutnya di spec-sheet.** Setiap lembar istilah
   kini punya "← Istilah Sebelumnya · No. X" dan "No. Y · Istilah
   Berikutnya →" di atas dan di bawah lembar (mis. dari RAG No. 301 ke
   ANNS No. 302).
3. **Kursor hover.** Semua elemen yang bisa diklik menampilkan kursor
   penunjuk saat hover (10 aturan `cursor: pointer`), termasuk baris
   indeks (plus underline istilah saat hover).
4. **Posisi scroll Index dipertahankan.** Pager Indeks (Sebelum/
   Selanjutnya) tidak lagi melompat ke atas halaman — tampilan tetap
   di daftar Indeks pada halaman yang dibuka.
5. **"Ke No." diperjelas.** Kotak lompat nomor dipisah dari kotak
   pencarian menjadi kolom berlabel "Lompat ke istilah No.",
   placeholder 1–1410, tombol "Buka →", dan pesan panduan untuk nomor
   di luar rentang (mis. isi 301 + Buka → spec-sheet RAG No. 301).
6. **Kuis: warna jawaban dibedakan.** Jawaban benar hijau, belum tepat
   merah, dan kotak "Jawaban benar" tetap tampil walau pilihan
   diganti-ganti (skor dihitung dari jawaban pertama).
7. **Kuis nyambung dengan konteks.** Soal Kuis Cepat pertama menanyakan
   spec-sheet terakhir yang dibuka (dengan label konteksnya, pengecoh
   dari kategori yang sama), berikutnya mengikuti saringan Indeks atau
   Buku yang dipilih.

Perilaku baru didokumentasikan di panel Cara Memakai (how1, how6, how7,
ID & EN). Data tetap 1.410 istilah, 62 kategori.

## v1.2 — 2026-11-29 (hapus logo, perbaikan terjemahan istilah, revisi pencarian)

Tiga putaran revisi di 29 November 2026, semua diterapkan di Space lalu
di-deploy utuh ke GitHub (`index.html` diganti seluruhnya setiap kali):

- **Hapus logo (commit d5c0bd2, 07:09 WIB).** Logo dihapus dari sampul
  dan header agar layout bersih dan rapi. `logo.png`, favicon, dan
  `og-image.png` tetap ada di repo (ikon tab & preview berbagi saja).
  Terverifikasi: 0× `logo.png` / `cover-logo` / `brand-logo` di
  `index.html` dan di situs live.
- **Perbaikan terjemahan istilah (commit b633efc, 07:41 WIB).** Audit
  menyeluruh seluruh 1.410 entri menemukan 1.299 entri (92%) dengan
  istilah kanonis Inggris yang ikut diterjemahkan ke Bahasa Indonesia
  di mode ID — total 1.593 perbaikan: 554 kepanjangan akronim (DL
  "Pembelajaran Mendalam" → Deep Learning, ML → Machine Learning, NLP
  → Natural Language Processing), 715 glos istilah (Headless, Idempotency),
  14 glos dalam kurung, 7 nama kategori, 1 string UI, 314 sebutan istilah
  di dalam kalimat. Aturan yang ditetapkan: istilah teknis kanonis tetap
  dalam bahasa Inggris di ID maupun EN; hanya definisi, konteks, dan
  contoh yang diterjemahkan. Istilah baku Indonesia dipertahankan
  (Gudang Data, Basis Data, Simpangan Baku, Validasi Silang). Bentuk
  Indonesia lama disimpan sebagai alias pencarian tersembunyi (`alias_id`),
  dan baris 02 spec-sheet disembunyikan bila kepanjangan sama dengan
  istilahnya (663 entri). Dataset `entries_all_v3.json` disinkronkan ulang
  dari data Space (versi lamanya kedaluwarsa). Laporan audit:
  `research_notes/glosarium-istilah-rancu/` (`report.md`, `fix-list.json`).
- **Revisi metode pencarian (commit berikut, 29 Nov 2026).** Audit:
  pencarian lama adalah substring polos tanpa peringkat — "rag" memberi
  53 hasil dengan RAG No. 301 di posisi 16, dan "fine tuning" tanpa tanda
  hubung memberi 0 hasil. Revisi: indeks pencarian ternormalisasi (huruf
  kecil, diakritik dan tanda hubung diseragamkan), kueri dipecah per kata
  dengan urutan bebas, hasil diurutkan per 9 tingkat relevansi (istilah
  persis dulu). Terverifikasi dengan harness independen terhadap 1.410
  entri: "rag" → 21 hasil, RAG No. 301 pertama; "fine tuning" →
  7 hasil, Fine-tuning No. 627 pertama; "Pembelajaran Mendalam" → tepat
  1 hasil, DL No. 3; "machine learning model" → 5 hasil. Metode
  didokumentasikan di panel Cara Memakai (ID & EN) dan sebagai komentar
  metode di kode (`normText`, `searchScore`, `SEARCH_IDX`).

File yang berubah di v1.2: `index.html` (tiga kali, utuh setiap kali),
`CHANGELOG.md`, `DEPLOY.md`. Data tetap 1.410 istilah, 62 kategori.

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
