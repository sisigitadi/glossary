# Deploy — glossary.sigitadi.id

Target: repo https://github.com/sisigitadi/glossary, live di
https://glossary.sigitadi.id via GitHub Pages.

## Prasyarat

- Akun GitHub `sisigitadi` dengan akses tulis ke repo `sisigitadi/glossary`.
- Domain `sigitadi.id` dengan akses DNS (untuk CNAME `glossary`).
- Repo ini sudah berisi `CNAME` (isi: `glossary.sigitadi.id`) dan `.nojekyll`.

## 1. Push ke GitHub (pertama kali)

```bash
cd glossary-deploy
git init
git add .
git commit -m "Glosarium Catatan Lapangan v1.0 — 1.410 entri, ID/EN"
git branch -M main
git remote add origin https://github.com/sisigitadi/glossary.git
git push -u origin main
```

Update berikutnya: edit file, lalu `git add . && git commit -m "..." && git push`.

## 2. Aktifkan GitHub Pages

1. Buka https://github.com/sisigitadi/glossary/settings/pages
2. **Build and deployment → Source:** Deploy from a branch
3. **Branch:** `main`, folder `/ (root)`, Save
4. Tunggu 1–3 menit sampai Pages selesai build. Status terlihat di tab
   Actions / di halaman Pages yang sama.
5. **Custom domain:** isi `glossary.sigitadi.id`, Save. GitHub akan
   memverifikasi CNAME dan menerbitkan sertifikat HTTPS otomatis
   (centang "Enforce HTTPS" setelah sertifikat aktif).

## 3. DNS di sigitadi.id

Tambahkan record ini di penyedia DNS domain (tempat `sigitadi.id` dibeli):

| Type | Host/Name | Value | TTL |
|---|---|---|---|
| CNAME | `glossary` | `sisigitadi.github.io` | 3600 |

- Jangan buat record A untuk `glossary` — CNAME saja sudah cukup.
- Hapus record CNAME/A lama untuk `glossary` bila ada, supaya tidak konflik.
- Propagasi DNS biasanya 5–30 menit, kadang sampai beberapa jam.
  Cek dengan: `dig glossary.sigitadi.id +short` atau
  `nslookup glossary.sigitadi.id` — harus mengarah ke `sisigitadi.github.io`.

## 4. Verifikasi live

1. Buka https://glossary.sigitadi.id — sampul "Catatan Lapangan · Edisi Lengkap"
   harus muncul, dengan pemilih ID/EN dan © sigitadi.id - 2026.
   Judul sampul dan header memakai nama lengkap
   "Artificial Intelligence, Machine Learning" — bukan singkatan "AI, ML".
   Sejak v1.2 **logo tidak lagi tampil** di sampul maupun header (dihapus
   atas permintaan Sigit agar layout bersih); logo hanya tersisa sebagai
   favicon dan gambar OG preview.
2. Buka buku, cari `RAG`, `Data Mesh`, dan `Semantic Layer` — ketiganya harus
   membuka spec sheet.
3. Cek penghitung "Menampilkan X dari 1.410".
4. Pasang satu pita, tulis satu catatan, tutup tab, buka lagi — pita dan
   catatan harus masih ada (localStorage).
5. Ganti bahasa ke EN di sampul — seluruh UI harus berubah ke Inggris.
6. Cek pencarian berperingkat (v1.2): `rag` → RAG No. 301 pertama
   (bukan posisi 16); `fine tuning` tanpa tanda hubung → 7 hasil dengan
   Fine-tuning No. 627 pertama; `Pembelajaran Mendalam` → tepat 1 hasil,
   DL No. 3. Istilah kanonis tetap Inggris di mode ID (DL = Deep Learning,
   bukan "Pembelajaran Mendalam").
7. Cek revisi v1.3: menu Unduh tidak ada lagi di Buku 48; spec-sheet
   punya tombol Sebelumnya/Berikutnya di atas dan bawah; hover di baris
   indeks menampilkan kursor pointer; pager Indeks tidak melompat ke
   atas halaman; kolom "Lompat ke istilah No." terpisah dari pencarian
   (isi 301 + Buka → RAG); di Kuis Cepat, jawaban benar hijau dan belum
   tepat merah, kotak "Jawaban benar" tetap tampil walau pilihan diganti,
   dan soal pertama menanyakan spec-sheet terakhir yang dibuka.
8. Cek revisi v1.4: buka buku, lalu refresh halaman — buku harus tetap
   terbuka di isi (bukan kembali ke sampul); tutup buku, refresh —
   sampul harus tetap tampil. Buka spec-sheet No. 1 (AI) dalam mode EN,
   baris 07 Operational Context: "Example:" harus muncul tepat sekali,
   bukan dua kali.
9. Cek revisi v1.4.1: buka spec-sheet No. 826 (Data poisoning) dalam
   mode EN, baris 07: contoh harus berbunyi "a team applies Data
   poisoning in real AI work..." — tanpa "(Data poisoning)" kedua.
   "AI (Artificial Intelligence)" di No. 1 harus tetap ada (kepanjangan
   yang informatif tidak dihapus).
10. Cek revisi v1.5: buka spec-sheet No. 826 mode EN — contoh harus
    berbunyi "a team finds poisoned samples in its training data after
    the deployed model starts misclassifying certain inputs."; No. 1
    baris 07 harus "Used in Core AI and learning paradigms." (satu
    kalimat, tanpa ulangan definisi) dan contohnya "a team uses AI
    (Artificial Intelligence) in real-world AI & ML work and checks the
    result."; buka spec-sheet lalu refresh — harus kembali ke spec-sheet
    yang sama; di Kuis Cepat soal hanya menampilkan istilah tanpa
    kepanjangan; "Lompat ke No." dengan "301abc" harus ditolak; legenda
    kode sumber (G, G1–G9, K-*, IBM, Az, DC) harus tampil di Sampul
    Dalam; nomor indeks harus 4 digit ("No. 0301").
11. Cek revisi v1.6: buka spec-sheet No. 2 (ML) mode EN, baris 07 —
    konteks harus kalimat natural tentang model dilatih dari data
    historis lalu dipakai memprediksi/mengelompokkan data baru (bukan
    "Used in ... work."), dan contohnya tentang bank menilai risiko
    gagal bayar pinjaman; No. 826 baris 07 harus menjelaskan penyerang
    memasukkan data palsu; "Example:" di baris 07 harus muncul tepat
    sekali; No. 104 arti_en harus "HDBSCAN extends density-based
    clustering across multiple density levels...". Tidak boleh ada lagi
    kalimat "a team uses X in real-world ... work and checks the
    result." di mana pun.

## 5. Update konten setelah live

1. Perbarui `data/entries_all.json` dan bangun ulang `index.html`
   (saat ini dibangun lewat Muse dari dataset yang sama).
   **Ganti `index.html` secara utuh** dengan build terbaru — jangan
   hanya menempel `<head>`/meta ke file lama. Itulah penyebab insiden
   v1.0→v1.1: head ter-update, tetapi isi halaman (logo sampul, judul
   nama lengkap) tertinggal di build lama. Sesuaikan hanya path aset
   ke layout root repo (`assets/logo.png` → `logo.png`, favicon root).
2. Commit + push ke `main`. GitHub Pages men-deploy ulang otomatis.
3. Cek lagi langkah verifikasi di atas. Tidak perlu ubah DNS atau Pages
   kecuali ganti domain/branch.

## Troubleshooting

- **404 di glossary.sigitadi.id:** Pages belum aktif / branch salah.
  Cek Settings → Pages, pastikan Source = main / root, dan Actions hijau.
- **Domain tidak terverifikasi:** CNAME di repo harus persis
  `glossary.sigitadi.id`, dan record DNS CNAME `glossary` harus ada.
- **Sertifikat HTTPS belum aktif:** tunggu sampai 1 jam setelah DNS
  terpropagasi, lalu centang "Enforce HTTPS" di Settings → Pages.
- **Tampilan lama setelah update:** hard refresh (`Ctrl+Shift+R`) atau
  bersihkan cache — file `index.html` tidak di-cache lama oleh Pages,
  tapi browser bisa menyimpan versi lama.
- **Pita/catatan hilang di perangkat lain:** itu normal — localStorage
  per browser/perangkat, bukan akun (lihat README → Batasan).
