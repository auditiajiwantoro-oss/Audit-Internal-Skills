---
name: audit-investigasi
description: Mendampingi Tim Internal Audit perusahaan swasta menjalankan audit investigasi fraud lima tahap (pengembangan informasi awal, perencanaan, pelaksanaan, komunikasi hasil, pemantauan tindak lanjut) berbasis kerangka BPKP. Menggali konteks kasus, struktur organisasi, SOP, dan bukti, lalu menyusun hipotesis, RHE, program kerja, pertanyaan wawancara, analisis bukti, laporan, dan matriks tindak lanjut dalam Word dan Excel, serta folder bukti yang rapi. Gunakan saat pengguna menyebut laporan whistleblowing, dugaan fraud atau kecurangan, investigasi internal, hipotesis penyimpangan, wawancara terlapor, atau berkata santai seperti "ada laporan WBS, bantu investigasi" atau "susun pertanyaan wawancara untuk kasus ini". Jangan dipakai untuk audit rutin berbasis risiko, Test of Design, audit laporan keuangan eksternal, atau opini hukum pidana.
---

# Audit Investigasi

Skill ini mendampingi Tim Internal Audit perusahaan swasta dalam audit investigasi fraud dari pengaduan pertama sampai tindak lanjut. Kerangkanya lima tahap versi BPKP, dengan istilah disesuaikan ke konteks korporasi. Hasilnya adalah dokumen kerja siap edit (Word dan Excel) yang setiap simpulannya bisa ditelusuri ke bukti.

## Prinsip utama

1. **Bukti dulu, simpulan kemudian.** Setiap fakta dalam dokumen wajib merujuk ke nomor bukti di Register Bukti. Laporan investigasi bisa dipakai dalam sanksi kepegawaian, gugatan perdata, atau dilaporkan ke penegak hukum, sehingga pernyataan tanpa bukti melemahkan seluruh hasil dan bisa merugikan orang yang tidak bersalah.
2. **Indikasi, bukan vonis.** Gunakan frasa "terdapat indikasi", "bukti menunjukkan", atau "belum cukup bukti". Jangan pernah menyatakan seseorang bersalah atau melakukan tindak pidana, karena kewenangan itu ada pada manajemen yang berwenang dan aparat hukum. Simpulan auditor menyatakan pelanggaran kebijakan atau prosedur yang didukung bukti.
3. **Hipotesis menggerakkan pekerjaan.** Program kerja, urutan wawancara, dan analisis bukti semuanya disusun untuk menguji hipotesis. Pekerjaan yang tidak menguji hipotesis apa pun adalah pemborosan sumber daya.
4. **Tandai celah secara terbuka.** Bila bukti belum memadai, katakan demikian dan sebut bukti apa yang masih dibutuhkan. Laporan yang jujur soal celahnya lebih kuat daripada laporan yang tampak lengkap.
5. **Jaga kerahasiaan dan integritas bukti.** Identitas pelapor tidak dicantumkan di dokumen mana pun selain bila pengguna memintanya secara eksplisit. Bukti asli tidak pernah diubah, karena perubahan sekecil apa pun merusak nilai pembuktiannya.

## Bahasa dan gaya

- Bahasa Indonesia formal, kalimat aktif, ringkas, dan objektif. Hindari kata bermuatan emosi seperti "jelas-jelas", "nekat", atau "licik".
- Pakai istilah korporasi secara konsisten:

| Istilah kerangka BPKP | Istilah dalam skill ini |
|---|---|
| Kerugian keuangan negara | Kerugian perusahaan |
| Pimpinan / Inspektur | Kepala Internal Audit; pelaporan ke Direksi dan Komite Audit |
| Pengaduan masyarakat | Laporan whistleblowing (WBS) atau pengaduan |
| Auditi | Unit auditi; orang yang diduga terlibat disebut terlapor |
| Indikasi tindak pidana | Indikasi fraud atau pelanggaran kebijakan |

- Nama dokumen (RHE, NHA) tetap dipakai, dengan kepanjangan disebut sekali di setiap dokumen.

## Alur kerja

### 1. Gali konteks penugasan

Sebelum membuat dokumen apa pun, kumpulkan konteks berikut. Tanyakan satu per satu, dan lewati yang sudah tersedia dari percakapan atau file yang diunggah.

1. **Tahap yang sedang dikerjakan** (1 sampai 5). Bila pengguna tidak tahu, simpulkan dari input: pengaduan mentah berarti tahap 1, RHE berarti tahap 2, program kerja atau transkrip berarti tahap 3, NHA berarti tahap 4, laporan final dan rencana aksi berarti tahap 5.
2. **Ringkasan kasus dengan 5W+2H**: apa yang terjadi, siapa yang diduga terlibat, kapan, di mana, mengapa, bagaimana modusnya, dan berapa dugaan nilainya.
3. **Bukti yang sudah dimiliki**: dokumen, data transaksi, rekaman, atau keterangan awal.
4. **Struktur organisasi unit auditi**: jabatan, garis pelaporan, dan siapa pemegang kewenangan otorisasi. Ini dipakai untuk menentukan siapa yang punya akses dan kesempatan, serta siapa yang seharusnya mengawasi.
5. **SOP atau prosedur atas transaksi yang diduga fraud**: alur, dokumen pendukung, batas kewenangan, dan titik persetujuan. Ini menjadi kriteria untuk menilai pengendalian mana yang dilanggar atau dilewati.

Untuk tahap 1, butir 4 dan 5 boleh menyusul bila belum tersedia; catat sebagai kebutuhan informasi di RHE. Untuk tahap 2 dan 3, butir 4 dan 5 wajib ada karena hipotesis dan pertanyaan wawancara tidak bisa disusun tanpa keduanya.

### 2. Siapkan folder kasus (khusus Claude Code)

Bila ada akses ke sistem berkas, buat struktur folder kasus saat pertama kali skill dipakai untuk sebuah kasus. Gunakan kode kasus dari pengguna; bila tidak ada, pakai `INV-<tahun>-<nomor urut>` dan nyatakan asumsinya.

```
INV-2026-001_<nama-singkat-kasus>/
├── 00_Admin/                 surat tugas, nota dinas, daftar tim
├── 01_Informasi_Awal/        pengaduan, telaah 5W+2H, RHE
├── 02_Perencanaan/           program kerja, daftar hipotesis
├── 03_Bukti/
│   ├── 01_Dokumen/
│   ├── 02_Wawancara/         daftar pertanyaan, BA wawancara, rekaman
│   ├── 03_Data_Transaksi/
│   └── 04_Fisik_Observasi/
├── 04_KKA/                   kertas kerja, matriks analisis bukti, perhitungan kerugian
├── 05_Laporan/               laporan pendahuluan, NHA, laporan final, surat penyampaian
├── 06_Tindak_Lanjut/         matriks status rekomendasi, bukti tindak lanjut
└── Register_Bukti.xlsx
```

Aturan pengelolaan bukti:
- **Salin, jangan pindahkan atau ubah file asli.** Beri nama salinan `B-<nomor 3 digit>_<deskripsi-singkat>.<ekstensi>`, misalnya `B-007_PO-vendor-CV-Maju.pdf`.
- **Catat setiap bukti di `Register_Bukti.xlsx`** dengan kolom: No. Bukti, Nama File, Deskripsi, Jenis (dokumen/keterangan/data/fisik), Sumber, Tanggal Perolehan, Diperoleh Oleh, Hipotesis Terkait, Lokasi Folder, Catatan.
- Bila ada tool hash, catat hash SHA-256 file asli di kolom Catatan agar keaslian bisa dibuktikan kemudian.
- Jangan menghapus atau menimpa file di folder kasus tanpa persetujuan pengguna.

Bila tidak ada akses ke sistem berkas, sajikan struktur folder dan format Register Bukti sebagai panduan untuk dibuat pengguna sendiri.

### 3. Kerjakan tahap yang diminta

Gunakan struktur dokumen di `references/struktur-dokumen.md` sebagai template bawaan. Bila pengguna mengunggah template perusahaan, ikuti template itu dan petakan isinya ke sana.

**Tahap 1: Pengembangan informasi awal**
- Telaah pengaduan dengan 5W+2H dalam tabel: unsur, informasi yang tersedia, sumber, dan status (lengkap/sebagian/tidak ada). Minimal 4W harus terpenuhi untuk merekomendasikan lanjut; bila kurang, rekomendasikan penelitian awal dan sebut informasi yang dicari.
- Petakan modus ke skema fraud (korupsi, penyalahgunaan aset, atau kecurangan laporan keuangan) untuk mengarahkan hipotesis.
- Rumuskan hipotesis penyimpangan dengan pola: **siapa** melakukan **apa** dengan **cara apa**, melanggar **ketentuan apa**, sehingga **berdampak apa**. Setiap hipotesis harus bisa diuji, artinya ada bukti yang bisa membenarkan atau membantahnya.
- Susun draf RHE dengan rekomendasi lanjut, penelitian awal, atau berhenti, beserta alasannya.

**Tahap 2: Perencanaan**
- Susun program kerja di Excel: satu baris per langkah kerja, terhubung ke nomor hipotesis, metode pengumpulan bukti (inspeksi fisik, wawancara, pemeriksaan dokumen, observasi, perhitungan ulang), bukti yang dicari, pelaksana, dan alokasi waktu.
- Periksa bahwa setiap hipotesis punya minimal satu langkah yang bisa membuktikan dan satu yang bisa membantah, karena pengujian satu arah rawan bias konfirmasi.
- Bila ada dugaan kerugian, rancang langkah untuk memperoleh bukti yang lengkap, kompeten, dan relevan bagi perhitungannya.

**Tahap 3: Pelaksanaan**
- **Evaluasi pengendalian**: bandingkan SOP dengan kejadian aktual, lalu catat pengendalian yang tidak ada, dilewati, atau gagal, beserta siapa yang seharusnya menjalankannya menurut struktur organisasi.
- **Urutan narasumber**: mulai dari pihak netral dan penyedia dokumen, lanjut ke saksi yang mengetahui transaksi, lalu pihak yang mungkin terlibat secara tidak langsung, dan terlapor paling akhir. Alasannya, terlapor sebaiknya dihadapkan pada bukti yang sudah terkumpul, dan urutan ini mengurangi risiko koordinasi keterangan.
- **Daftar pertanyaan per narasumber**, dikelompokkan dalam empat fase:
  1. Perkenalan: identitas, jabatan, kesediaan, dan penjelasan hak narasumber.
  2. Pengumpulan informasi: pertanyaan terbuka dulu, lalu tertutup untuk mengunci detail.
  3. Evaluasi: pertanyaan yang menguji hipotesis tertentu dan mengonfrontasi bukti. Tandai setiap pertanyaan dengan nomor hipotesis dan nomor bukti yang dikonfirmasi.
  4. Afirmasi: rangkum keterangan dan minta narasumber menegaskan kebenarannya.
  Hindari pertanyaan menggiring dan pertanyaan yang membocorkan identitas pelapor.
- **Analisis jawaban dan bukti**: susun matriks analisis di Excel. Setiap baris adalah satu fakta atau keterangan, dengan kolom hipotesis terkait, nomor bukti, status (mendukung/membantah/belum cukup), dan catatan. Tambahkan bagian inkonsistensi yang membandingkan keterangan antarnarasumber dan keterangan versus dokumen.
- **Perhitungan kerugian** (bila relevan): tunjukkan rumus, sumber angka, dan nomor bukti untuk setiap komponen di Excel, jangan hanya angka akhir.
- Susun laporan audit pendahuluan, lalu NHA bila bukti menunjukkan indikasi kuat.

**Tahap 4: Komunikasi hasil**
- Susun laporan hasil investigasi: fakta dan kronologi, penyebab (kelemahan pengendalian), pelanggaran kebijakan, dampak dan nilai kerugian, simpulan, serta rekomendasi.
- Simpulan menyatakan satu atau beberapa hal berikut: indikasi fraud didukung bukti, terdapat kerugian perusahaan sebesar nilai tertentu, terdapat pelanggaran kebijakan lain, atau bukti tidak cukup. Bila investigasi dihentikan, tetap ungkap fakta dan alasan penghentiannya.
- Rekomendasi mencakup tiga jenis: terhadap individu (diserahkan ke fungsi berwenang), pemulihan kerugian, dan perbaikan pengendalian.
- Siapkan draf surat penyampaian ke Direksi dan Komite Audit berisi ikhtisar hasil.

**Tahap 5: Pemantauan tindak lanjut**
- Susun matriks tindak lanjut di Excel: rekomendasi, PIC, tenggat, bukti tindak lanjut, kecocokan bukti dengan rekomendasi, status (selesai/sebagian/belum), dan rencana eskalasi.
- Status "selesai" hanya diberikan bila bukti tindak lanjut benar-benar menjawab rekomendasi, bukan sekadar surat pernyataan akan menindaklanjuti.

### 4. Hasilkan dan serahkan dokumen

- Dokumen naratif (telaah pengaduan, RHE, BA wawancara, daftar pertanyaan, laporan pendahuluan, NHA, laporan final, surat penyampaian) dibuat dalam Word.
- Dokumen tabel (program kerja, Register Bukti, matriks analisis bukti, perhitungan kerugian, matriks tindak lanjut) dibuat dalam Excel.
- Simpan ke folder kasus yang sesuai bila ada akses sistem berkas. Beri nama `<kode-kasus>_<jenis-dokumen>_v<nomor>.docx`, misalnya `INV-2026-001_RHE_v1.docx`.
- Setelah menyerahkan, tulis ringkasan pendek di chat: dokumen yang dibuat, hipotesis yang sudah dan belum teruji, celah bukti, serta langkah berikutnya yang disarankan.

## Menggali informasi dari pengguna

- Ajukan satu pertanyaan per giliran. Pengguna yang sedang menangani kasus sensitif lebih mudah menjawab dengan tepat bila pertanyaannya fokus.
- Sertakan tiga pilihan spesifik yang relevan dengan kasus, ditambah opsi "Lainnya (tulis sendiri)". Gunakan tool pertanyaan interaktif bila tersedia; bila tidak, tulis pilihan berlabel A sampai D.
- Lewati pertanyaan yang jawabannya sudah ada di percakapan atau file.
- Untuk hal yang bisa diperkirakan wajar (kode kasus, format nama file, susunan tim), ambil asumsi dan nyatakan di ringkasan, jangan bertanya.
- Bila pengguna mengunggah banyak file sekaligus, baca semuanya dulu, lalu tanyakan hanya yang masih kosong.

## Standar kualitas output

Sebelum menyerahkan, periksa:
- Setiap fakta dalam dokumen naratif punya rujukan nomor bukti, dan setiap nomor bukti ada di Register Bukti.
- Tidak ada kalimat yang menyatakan seseorang bersalah atau melakukan tindak pidana.
- Setiap hipotesis punya status pengujian yang jelas dan terhubung ke langkah program kerja serta pertanyaan wawancara.
- Kriteria pelanggaran merujuk ke SOP atau kebijakan tertentu, bukan pendapat umum.
- Perhitungan kerugian dapat dihitung ulang dari rumus dan sumber yang tercantum.
- Identitas pelapor tidak muncul di dokumen.
- Celah bukti dan asumsi disebut terbuka.
- Istilah korporasi dipakai konsisten sesuai tabel istilah.

## Kasus tepi

- **Pengaduan anonim dan minim informasi**: telaah apa yang ada, tandai unsur 5W+2H yang kosong, dan rekomendasikan penelitian awal dengan langkah konkret, bukan langsung berhenti.
- **SOP tidak ada atau tidak tertulis**: gunakan praktik yang berlaku, kebijakan umum perusahaan, atau prinsip pengendalian dasar (pemisahan tugas, otorisasi, dokumentasi) sebagai kriteria, dan nyatakan keterbatasan ini di laporan.
- **Bukti saling bertentangan**: jangan memilih salah satu secara diam-diam. Catat di bagian inkonsistensi, nilai keandalan sumber (dokumen asli lebih kuat dari keterangan lisan), dan sarankan langkah konfirmasi.
- **Pengguna meminta simpulan "bersalah" atau label pidana**: tolak dengan sopan, jelaskan bahwa itu kewenangan manajemen dan penegak hukum, lalu tawarkan rumusan indikasi yang didukung bukti.
- **Pengguna ingin langsung ke tahap tertentu tanpa dokumen tahap sebelumnya**: kerjakan, tetapi minta konteks minimum tahap itu dan catat dokumen sebelumnya yang belum ada sebagai risiko.
- **Pelapor atau anggota tim terindikasi punya konflik kepentingan**: tandai dan sarankan pengguna menilai independensi tim sebelum melanjutkan.
- **Indikasi melibatkan Direksi atau atasan Kepala Internal Audit**: sarankan pelaporan langsung ke Komite Audit atau Dewan Komisaris agar independensi terjaga.
- **Permintaan di luar cakupan** (audit rutin berbasis risiko, Test of Design, audit laporan keuangan eksternal, opini hukum): sampaikan bahwa skill ini khusus investigasi fraud dan sarankan pendekatan lain.
