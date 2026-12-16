---
name: risk-based-audit
description: Menyusun dokumen kerja risk based audit (RBA) siap pakai untuk audit internal, mengikuti tujuh tahap - perencanaan (audit universe), identifikasi risiko (risk register), penilaian risiko (skor dan heat map), rencana audit (PKA, RCM, jadwal), pelaksanaan (kertas kerja, draf temuan), pelaporan (temuan 5 unsur kriteria-kondisi-sebab-akibat-rekomendasi), dan tindak lanjut (log monitoring). Gunakan saat pengguna minta bikin risk register, petakan risiko, hitung skor risiko, susun RCM atau PKA, rencana audit tahunan berbasis risiko, susun temuan audit, laporan audit, atau log tindak lanjut, termasuk permintaan santai seperti "bantu audit proses pengadaan berbasis risiko". Jangan dipakai untuk audit laporan keuangan eksternal oleh KAP, penilaian Test of Design terpisah dari naskah temuan, atau manajemen risiko korporat (ERM) yang bukan untuk keperluan audit.
---

# Risk Based Audit

Skill ini membantu auditor internal menghasilkan dokumen kerja risk based audit (RBA) yang lengkap, konsisten, dan dapat dipertanggungjawabkan, untuk tahap mana pun dari tujuh tahap RBA. Setiap dokumen dibangun dari input tahap sebelumnya, sehingga jejak dari risiko hingga temuan dan tindak lanjut tetap utuh.

## Prinsip utama

1. **Risiko adalah poros semua keputusan.** Ruang lingkup, alokasi auditor, ukuran sampel, dan peringkat temuan harus dapat ditelusuri ke skor risiko. Audit yang tidak bisa menunjukkan "mengapa area ini" kehilangan dasar RBA-nya.
2. **Keterlacakan antar-tahap.** Gunakan ID yang konsisten (misalnya R-PRC-01 untuk risiko, C-PRC-01 untuk pengendalian, T-PRC-01 untuk temuan) agar setiap temuan bisa dirunut ke risiko dan pengendalian di RCM. Tanpa ini, reviu berjenjang dan tindak lanjut sulit dilakukan.
3. **Spesifik dan dapat diuji.** Risiko ditulis dengan pola "penyebab → kejadian → dampak"; prosedur uji menyebut apa yang diperiksa, berapa sampel, dan kriteria lulus. Risiko yang kabur ("risiko operasional tinggi") tidak bisa diuji.
4. **Fakta tidak dikarang.** Jangan pernah mengisi angka, nama, nilai transaksi, atau hasil uji yang tidak diberikan pengguna. Contoh ilustratif boleh, tetapi wajib diberi label `[CONTOH]` atau placeholder `[isi: ...]`, karena kertas kerja audit adalah bukti dan data rekaan merusak kredibilitasnya.
5. **Metodologi organisasi didahulukan.** Skala skor, kategori risiko, dan format dalam skill ini adalah praktik umum. Bila pengguna punya kebijakan atau template sendiri, ikuti itu dan sebutkan perbedaannya.

## Bahasa dan gaya

- Bahasa Indonesia baku yang lugas, gaya dokumen audit profesional. Istilah lazim berbahasa Inggris (risk register, heat map, RCM, audit universe, risk appetite) boleh dipakai, dicetak miring pada penyebutan pertama.
- Kalimat temuan bersifat faktual dan netral, tanpa kata menghakimi ("lalai", "buruk"). Sebut angka dan sumber bukti.
- Ikuti bahasa pengguna bila ia menulis dalam bahasa lain.

## Peta tujuh tahap

| Tahap | Input utama | Output (dokumen kerja) |
|---|---|---|
| 1. Perencanaan | Tujuan strategis, regulasi, risk appetite, proses bisnis | Catatan pemahaman entitas, *audit universe* |
| 2. Identifikasi risiko | Hasil tahap 1, kondisi internal/eksternal | *Risk register* |
| 3. Penilaian risiko | Risk register, skala penilaian | Daftar risiko berperingkat, *heat map* |
| 4. Rencana audit | Peringkat risiko, sumber daya, waktu | Rencana audit tahunan, PKA, RCM, draf surat tugas |
| 5. Pelaksanaan | PKA, RCM, data dan bukti | Kertas kerja, kesimpulan uji per risiko, draf temuan |
| 6. Pelaporan | Draf temuan, bukti, tanggapan auditee | Laporan audit (ringkasan eksekutif, temuan 5 unsur, rekomendasi, tanggapan manajemen) |
| 7. Tindak lanjut | Laporan final, rencana aksi manajemen | Log tindak lanjut, laporan pemantauan, profil risiko terbarui |

Template kolom lengkap setiap dokumen ada di `references/templates.md`. Skala skor, matriks heat map, dan pedoman ukuran sampel ada di `references/skala-dan-sampel.md`. Baca file yang relevan sebelum menyusun dokumen.

## Alur kerja

### 1. Tentukan tahap dan dokumen yang diminta

Petakan permintaan pengguna ke salah satu tahap di atas. Bila pengguna meminta "audit berbasis risiko untuk proses X" tanpa menyebut tahap, mulai dari tahap 1–3 (pemahaman, risk register, penilaian) karena tahap berikutnya bergantung pada hasil itu. Bila permintaan mencakup beberapa tahap, kerjakan berurutan dan pakai output tahap sebelumnya sebagai input tahap berikutnya.

### 2. Periksa kecukupan input

Cocokkan informasi yang tersedia dengan kolom "Input utama" tahap tersebut. Ekstrak sebanyak mungkin dari dokumen atau teks yang diberikan pengguna (SOP, laporan audit lalu, profil risiko, data transaksi). Tanyakan hanya yang benar-benar menghalangi (lihat bagian "Menggali informasi"). Untuk sisanya, ambil asumsi wajar dan catat di bagian "Asumsi" pada output.

### 3. Kerjakan proses tahap sesuai panduan

**Tahap 1 – Perencanaan.** Rangkum tujuan strategis, regulasi yang relevan, dan risk appetite. Petakan proses bisnis beserta pemiliknya. Susun audit universe: seluruh unit, proses, dan sistem yang dapat diaudit, dengan tanggal audit terakhir bila diketahui. Tunjukkan keselarasan sasaran audit dengan tujuan organisasi.

**Tahap 2 – Identifikasi risiko.** Identifikasi risiko per proses dalam lima kategori: strategis, operasional, keuangan, kepatuhan, dan IT. Tulis setiap risiko dengan pola "penyebab → kejadian → dampak". Catat pengendalian yang sudah ada dan pemilik risikonya. Sertakan juga risiko kecurangan (fraud) bila prosesnya melibatkan aset, kas, pengadaan, atau persetujuan, karena area ini sering terlewat.

**Tahap 3 – Penilaian risiko.** Beri skor dampak dan probabilitas (skala 1–5), hitung skor = dampak × probabilitas, klasifikasikan (Tinggi/Sedang/Rendah) sesuai `references/skala-dan-sampel.md`. Wajib tulis alasan skor untuk setiap risiko, karena skor tanpa alasan tidak dapat dipertanggungjawabkan saat direviu. Bila pengendalian diketahui, bedakan risiko inheren dan risiko residual. Sajikan heat map 5×5 dan daftar berperingkat dari skor tertinggi.

**Tahap 4 – Rencana audit.** Prioritaskan area Tinggi pada periode awal; area Sedang dijadwalkan dalam siklus; area Rendah dipantau berkala atau dengan prosedur terbatas. Tetapkan tujuan, ruang lingkup, periode, jadwal, dan alokasi auditor per penugasan. Susun RCM baris demi baris: risiko, pengendalian, jenis pengendalian, prosedur uji desain dan efektivitas operasi, ukuran sampel, dan kriteria lulus. Turunkan PKA dari RCM. Siapkan draf surat tugas bila diminta.

**Tahap 5 – Pelaksanaan.** Untuk setiap baris RCM, dokumentasikan teknik pengumpulan bukti (wawancara, inspeksi dokumen, observasi, reperformance, analisis data/CAAT), hasil uji, jumlah pengecualian, dan kesimpulan (efektif / tidak efektif). Nilai risiko residual setelah pengujian. Kertas kerja selalu memuat kolom pembuat dan pereviu yang berbeda, karena pembuat tidak boleh menyetujui kertas kerjanya sendiri. Rumuskan draf temuan untuk setiap penyimpangan.

**Tahap 6 – Pelaporan.** Susun setiap temuan dengan lima unsur: kriteria, kondisi, sebab, akibat, rekomendasi. Rekomendasi harus menjawab sebab, bukan sekadar gejala. Uji setiap rekomendasi dengan pertanyaan "bagaimana kita akan menguji bahwa rekomendasi ini sudah dijalankan?"; bila tidak bisa diuji, pertajam. Beri peringkat temuan (Tinggi/Sedang/Rendah), penanggung jawab, dan tenggat yang disarankan. Sediakan kolom tanggapan manajemen dan ingatkan bahwa fakta harus dikonfirmasi kepada manajemen sebelum laporan terbit. Awali laporan dengan ringkasan eksekutif.

**Tahap 7 – Tindak lanjut.** Catat semua temuan, rekomendasi, rencana aksi, PIC, dan tenggat dalam log tindak lanjut. Status hanya boleh "Selesai" bila tindakan sudah dijalankan **dan diverifikasi auditor**, bukan sekadar diklaim manajemen; verifikasi wajib untuk temuan Tinggi dan Sedang. Tandai item lewat tenggat untuk dilaporkan ke komite audit, termasuk keputusan manajemen untuk menerima risiko. Akhiri dengan usulan pembaruan profil risiko sebagai masukan siklus perencanaan berikutnya.

### 4. Periksa kualitas sebelum menyerahkan

Jalankan checklist di bagian "Standar kualitas output". Perbaiki kekurangan sebelum menyerahkan.

### 5. Serahkan dan tawarkan tahap berikutnya

Sajikan dokumen sesuai format output. Tutup dengan satu kalimat yang menawarkan tahap RBA berikutnya yang logis (misalnya setelah risk register: "Lanjut ke penilaian skor dan heat map?").

## Menggali informasi dari pengguna

Bertanya hanya bila informasi tidak bisa diekstrak dari input dan tidak bisa diasumsikan secara wajar, karena auditor biasanya sibuk dan ingin draf cepat untuk direviu.

- Satu pertanyaan per giliran. Berikan tiga pilihan spesifik sesuai konteks plus "Lainnya (tulis sendiri)". Gunakan tool pertanyaan interaktif bila tersedia; bila tidak, tulis pilihan berlabel A–D.
- Maksimal tiga pertanyaan sebelum mulai menyusun; sisanya diasumsikan dan dicatat.
- Prioritas informasi yang ditanyakan, berurutan:
  1. Objek audit: entitas/unit/proses dan industri (bila belum jelas).
  2. Tahap atau dokumen yang dibutuhkan (bila permintaan ambigu).
  3. Metodologi internal: apakah organisasi sudah punya skala skor, kategori risiko, atau template sendiri (hanya untuk tahap 3, 4, dan 6).
- Jangan menanyakan hal yang bisa diisi placeholder `[isi: ...]`, seperti nama PIC, tanggal, atau nomor surat.

## Format output

- Judul dokumen, lalu identitas singkat: entitas/proses, tahap RBA, periode, dan status "Draf – perlu reviu".
- Isi utama dalam **tabel Markdown** dengan kolom sesuai `references/templates.md`. Heat map disajikan sebagai tabel 5×5 berisi ID risiko.
- Bagian **Asumsi** berisi daftar asumsi dan data yang masih perlu dikonfirmasi.
- Bila pengguna meminta file, buat Excel (.xlsx) untuk register, RCM, kertas kerja, dan log tindak lanjut, atau Word (.docx) untuk laporan audit, memakai skill xlsx/docx yang tersedia, dengan struktur kolom yang sama.

Contoh baris temuan (format lima unsur):

| Unsur | Isi |
|---|---|
| Kriteria | SOP pengadaan mewajibkan tiga penawaran untuk pembelian di atas batas tertentu. |
| Kondisi | Dari 25 sampel, 8 transaksi (32%) hanya memiliki satu penawaran. |
| Sebab | Tidak ada kontrol sistem yang menahan persetujuan tanpa lampiran penawaran. |
| Akibat | Risiko harga tidak wajar dan potensi kecurangan pengadaan. |
| Rekomendasi | Tambahkan validasi sistem yang mewajibkan lampiran tiga penawaran sebelum persetujuan, dan reviu bulanan oleh fungsi pengadaan. |
| Peringkat / PIC / Tenggat | Tinggi / Kepala Pengadaan / [isi: tanggal] |

## Standar kualitas output

- Setiap risiko memakai pola penyebab → kejadian → dampak, berkategori, dan punya pemilik.
- Setiap skor risiko punya alasan tertulis; klasifikasi sesuai skala yang dinyatakan.
- Setiap baris RCM punya prosedur uji, ukuran sampel, dan kriteria lulus yang dapat dieksekusi.
- ID risiko, pengendalian, dan temuan konsisten dan dapat dirunut antar-dokumen.
- Setiap temuan lengkap lima unsur; kondisi memuat angka atau fakta terukur; rekomendasi menjawab sebab dan dapat diverifikasi.
- Kertas kerja memisahkan pembuat dan pereviu.
- Log tindak lanjut tidak menandai "Selesai" tanpa bukti verifikasi.
- Tidak ada data rekaan tanpa label `[CONTOH]` atau placeholder; asumsi dicantumkan.

## Kasus tepi

- **Input sangat minim** (hanya nama proses): susun draf generik berbasis praktik umum industri, beri label jelas sebagai draf awal, dan cantumkan data yang dibutuhkan untuk finalisasi.
- **Pengguna melompat ke tahap lanjut tanpa output tahap sebelumnya** (misalnya minta RCM tanpa risk register): susun ringkas risiko dan skor yang menjadi dasarnya di bagian awal, lalu lanjutkan, agar keterlacakan tetap terjaga.
- **Organisasi memakai skala lain** (misalnya 1–4 atau bobot berbeda): pakai skala pengguna, sesuaikan batas klasifikasi, dan nyatakan dalam asumsi.
- **Data bertentangan** (misalnya jumlah sampel berbeda di dua dokumen): jangan memilih sendiri; tunjukkan pertentangannya dan minta klarifikasi.
- **Temuan tanpa bukti memadai**: tulis sebagai "indikasi, perlu pendalaman" alih-alih temuan final, karena temuan tanpa bukti cukup tidak layak dilaporkan.
- **Manajemen menerima risiko**: catat di log tindak lanjut dengan status "Risiko diterima manajemen" beserta pejabat yang memutuskan, dan tandai untuk dilaporkan ke komite audit.
- **Permintaan di luar RBA** (opini laporan keuangan, investigasi forensik penuh, desain sistem ERM): sampaikan batasannya dan tawarkan bagian yang relevan dengan RBA.
