# Glosarium Catatan Lapangan — Artificial Intelligence, Machine Learning, DS, DA & DE

Glosarium interaktif 1.410 istilah AI, Machine Learning, Data Science, Data Analytics,
dan Data Engineering, dalam Bahasa Indonesia dan Inggris. Tema Catatan Lapangan
(Field Notes): buku memo kraft dengan spec-sheet bernomor, pita penanda, catatan
pinggir, animasi buka buku dan geser halaman.

- **Live:** https://glossary.sigitadi.id
- **Repo:** https://github.com/sisigitadi/glossary
- **Portfolio:** https://sigitadi.id — © sigitadi.id - 2026

## Isi — 1.410 entri, 62 kategori

| Kelompok | Entri | Kategori |
|---|---:|---:|
| AI & ML — dari *The AI Engineer's Handbook* v2.0 (Sep 2026) | 1.000 | 1–50 |
| Data Science | 70 | 51–52 |
| Data Analytics | 68 | 53–54 |
| Data Engineering | 88 | 55–57 |
| AI / ML / DS / DA / DE — riset mendalam (Google, KDnuggets, IBM, Azure, The Data Community) | 184 | 58–62 |
| **Total** | **1.410** | **62** |

Label domain kategori 1–50: ML 26 kategori / 520 entri, AI 22 kategori / 440 entri,
AI & ML 2 kategori / 40 entri. Kategori 51–62 berlabel Data Science, Data Analytics,
Data Engineering, AI, atau ML sesuai namanya. Tabel lengkap per kategori ada di
`data/categories_ai_ml.csv`.

Angka riset yang dikoreksi selama pengerjaan: riset DS/DA/DE pertama mengklaim
258 istilah baru, setelah dedup terhadap 1.000 entri tersisa 226 (total 1.226).
Riset mendalam kedua mengklaim 229 kandidat, setelah dedup tersisa 184
(total 1.410). 45 istilah yang dibuang di ronde kedua sebagian besar
Data Engineering yang sudah ada (misal Data Mesh, Data Contract, DAG, CDC,
Star Schema).

Setiap entri punya: nomor, istilah, kepanjangan Inggris (`full_en`) dan
Indonesianya (`full_id`), kategori, domain, jenis (Concept / Method / Tool /
Dataset / Metric), arti, konteks operasional, dan contoh kerja sehari-hari —
dalam Bahasa Indonesia dan Inggris.

## Fitur

- **Sampul buku** — gerbang pembuka "Catatan Lapangan · Edisi Lengkap", dengan
  pemilih bahasa ID/EN dan teks © sigitadi.id - 2026. Animasi buka buku dari
  engsel kiri; Tutup Buku kembali ke sampul.
- **Bahasa ID/EN** — toggle di sampul dan di toolbar, tersinkron dua arah.
  Default pertama kali mengikuti bahasa browser/OS (`navigator.languages`):
  Inggris → EN, Indonesia → ID, bahasa lain → ID. Pilihan manual yang pernah
  disimpan selalu menang atas deteksi otomatis.
- **Cari di Indeks** — pencarian instan client-side, rel A–Z, lompat No.,
  pintasan `/` atau `Ctrl+K`. Hasil 10 nomor per tampilan di mana-mana
  (indeks, kategori, buku, alfabet, Pita Saya).
- **Spec-sheet 01–08** — Istilah, Juga Dikenal, Bidang, Edisi, Jenis, Contoh,
  Lihat Juga, Sumber. Setiap istilah teknis yang muncul bisa diklik dan membuka
  spec sheet-nya: baris indeks, Sampul Dalam, lembar Buku 48, Daftar Isi,
  Flashcard, Kuis, dan tautan "Lihat juga".
- **Buku 48** — istilah dikelompokkan per 48, spread dua halaman (satu halaman
  di HP), geser dengan tombol, swipe, atau panah ←/→. Nomor halaman selalu
  sinkron, tidak bisa lewat halaman pertama/terakhir, posisi terakhir tersimpan.
- **Pita & catatan persisten** — disimpan di browser pengunjung (`localStorage`,
  kunci `glosarium-pita-v3` / `glosarium-catatan-v3` / `glosarium-preferensi-v3`),
  tetap ada saat tutup dan buka lagi. Ada ekspor/impor JSON dan hapus data
  dengan konfirmasi. Catatan pinggir: kolom margin di desktop, bottom sheet di HP.
- **Pola kertas** — Bergaris / Titik-titik / Polos, plus saklar Kertas Polos
  untuk aksesibilitas (latar putih, teks hitam). Pola adalah latar halus di
  belakang teks, tidak menutupi teks.
- **Sampul Dalam** — cara memakai, legenda stempel, Tabel Edisi, kotak referensi
  4 jenis analitik (Deskriptif, Diagnostik, Prediktif, Preskriptif) — semuanya
  bisa diklik (Prediktif membuka Kategori 61, karena tidak ada entri bernama
  "Predictive Analytics" di data).
- **Flashcard & Kuis Cepat** — soal dari seluruh 1.410 entri.
- **Cetak** — tombol Cetak Buku Ini menyiapkan area cetak; pencetakan akhir
  lewat menu Print browser (karena `window.print()` tidak jalan di iframe
  sandbox Muse — di GitHub Pages tombol ini tetap mengarahkan ke menu Print).
- **Aksesibilitas** — WCAG 2.2 AA sebagai target, kontras teks, target sentuh,
  fokus keyboard terlihat, hormat `prefers-reduced-motion`.

## Tech stack

- **Static web app, satu halaman** — `index.html` mandiri (1,6 MB), HTML + CSS +
  JavaScript vanilla. Tanpa framework (tanpa React/Next/Vue), tanpa backend,
  tanpa database server, tanpa build step.
- **Data embedded** — seluruh 1.410 entri tertanam sebagai JSON di `index.html`.
  Salinan sumber data yang sama ada di `data/entries_all.json` (bukan dibaca
  saat runtime — hanya arsip/dokumentasi).
- **Font** — Google Fonts: Jost (judul/label), Source Serif 4 (isi),
  IBM Plex Mono (nomor/spec), Caveat (catatan pinggir saja).
- **Penyimpanan** — `localStorage` per browser/perangkat (lihat Fitur di atas).
- **Hosting** — GitHub Pages, custom domain `glossary.sigitadi.id`
  (file `CNAME`, `.nojekyll`).

## Struktur repo

```
.
├── index.html                  # aplikasi glosarium (file utama, mandiri)
├── CNAME                       # glossary.sigitadi.id
├── .nojekyll                   # GitHub Pages: jangan proses dengan Jekyll
├── README.md                   # dokumentasi ini
├── DEPLOY.md                   # cara deploy & update
├── CHANGELOG.md                # riwayat versi
└── data/
    ├── entries_all.json        # arsip dataset 1.410 entri (JSON)
    └── categories_ai_ml.csv    # tabel 62 kategori + label domain AI/ML
```

## Jalankan lokal

Tidak butuh server build. Cukup buka `index.html` di browser, atau jalankan
server statis apa saja dari folder ini, contoh:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## Cara update isi

1. Edit dataset sumber (`data/entries_all.json`) — tambah entri dengan nomor
   berurutan, kategori yang sudah ada atau kategori baru, dan isi semua field
   (`no, term, full_en, full_id, category_id, domain, type, arti_id,
   konteks_id, contoh_id, arti_en, konteks_en, contoh_en, definition_en,
   source`).
2. Bangun ulang `index.html` dari dataset yang sudah diperbarui (saat ini
   dibangun lewat Muse — lihat `DEPLOY.md`), lalu commit dan push.
3. GitHub Pages men-deploy otomatis dari branch `main` dalam beberapa menit.

## Batasan yang diketahui

- **Pita/catatan per perangkat.** `localStorage` tersimpan di satu browser di
  satu perangkat; tidak tersinkron antar HP dan laptop. Sinkron antar perangkat
  butuh app fullstack dengan database — itu rebuild terpisah, bukan deploy file ini.
- **Terjemahan EN entri lama.** Konteks dan contoh Inggris untuk 1.226 entri
  lama adalah terjemahan template saat build (dari `definition_en` + kategori),
  bukan terjemahan natural satu per satu. 184 entri baru (No. 1227–1410)
  memakai arti/konteks/contoh Inggris natural verbatim dari dataset.
- **Cetak** lewat menu Print browser (lihat Fitur di atas).
- **Hadoop p.1 KDnuggets** tidak terverifikasi langsung (halaman redirect);
  istilah terkait sudah ada di dataset sehingga tidak memengaruhi hitungan.

## Sumber data

- Sigit Adi — *The AI Engineer's Handbook: 1,000 AI/ML Acronyms & Operational
  Concepts*, v2.0, September 2026 (Jaber Qezelbash Chamak, PhD) — 1.000 entri.
- Analytics Vidhya, KDnuggets (277 Data Science Key Terms + 10 sub-artikel),
  Daily Dose of Data Science, dataarchitect.studio, Klipfolio, Qlik,
  Solutions Review — DS/DA/DE ronde pertama.
- Google Machine Learning Glossary, IBM Cloud Pak for Data & Watson Knowledge
  Studio glossaries, Microsoft Azure Cloud Terminology, The Data Community
  "100 Data Engineering Terms" — ronde riset mendalam.

## Lisensi & kredit

Tema terinspirasi sistem buku memo Field Notes (Draplin Design Co. +
Coudal Partners) — bukan produk resmi Field Notes, tanpa logo/wordmark mereka.
© sigitadi.id - 2026.
