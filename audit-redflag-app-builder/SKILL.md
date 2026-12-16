---
name: audit-redflag-app-builder
description: Membangun aplikasi audit analytics Streamlit siap pakai yang menjalankan uji red flag pada seluruh populasi data transaksi (Benford, pembayaran ganda, split payment, rekening bank bersama, angka bulat, jurnal tidak wajar, outlier), memberi skor risiko Merah/Kuning/Hijau, mengekspor kertas kerja Excel, lalu mengemasnya menjadi .exe Windows yang berjalan lokal. Gunakan saat pengguna berkata seperti "bikin tools audit analytics", "buatkan aplikasi deteksi red flag atau fraud", "aplikasi Benford dan pembayaran ganda jadi exe", "tools CAAT untuk auditor", atau ingin mengubah uji audit menjadi aplikasi desktop. Jangan dipakai untuk menganalisis satu file data secara langsung tanpa membangun aplikasi, menyusun laporan temuan audit, atau membuat dashboard web online.
---

# Audit Red Flag App Builder

Skill ini menghasilkan aplikasi desktop (.exe) untuk auditor internal non-teknis. Aplikasi menyaring seluruh populasi transaksi dengan uji red flag yang dipilih, mengurutkan item yang layak ditindaklanjuti berdasarkan skor risiko, dan mengekspor hasilnya sebagai kertas kerja Excel. Semua proses berjalan lokal, jadi data audit tidak keluar dari komputer pengguna.

## Prinsip utama

1. **Hasil uji adalah daftar tindak lanjut, bukan bukti kecurangan.** Gunakan istilah "item tindak lanjut" atau "flag" di UI, ekspor, dan penjelasan, dan jangan pernah memakai "fraud terdeteksi". Auditor yang salah membaca flag sebagai bukti bisa menuduh orang tanpa dasar.
2. **Aplikasi generik, bukan untuk satu format data.** Pengguna bebas mengunggah CSV/Excel apa pun lalu memetakan kolomnya. Setiap uji hanya aktif bila kolom yang dibutuhkannya sudah dipetakan. Data klien selalu berbeda, jadi aplikasi yang terkunci pada satu nama kolom cepat tidak terpakai.
3. **Data tidak boleh keluar dari komputer.** Jangan memakai API eksternal, CDN, font online, atau telemetri. Matikan statistik penggunaan Streamlit. Inilah alasan utama aplikasi dibuat sebagai .exe lokal.
4. **Terbukti sebelum dikemas.** Setiap uji wajib lolos validasi dengan data sintetis yang disisipi anomali yang diketahui sebelum build .exe. Build memakan waktu lama, sehingga bug yang baru ketahuan sesudahnya sangat mahal.
5. **Dapat direproduksi sebagai bukti audit.** Setiap hasil analisis mencatat versi aplikasi, parameter, nama dan hash file input, serta waktu analisis.

## Bahasa dan gaya

- UI aplikasi, penjelasan uji, pesan galat, dan ekspor Excel berbahasa Indonesia yang sederhana. Hindari jargon statistik tanpa penjelasan, karena pengguna akhirnya auditor non-teknis.
- Format angka Indonesia: pemisah ribuan titik, desimal koma, mata uang default Rupiah (Rp).
- Percakapan dengan pengguna skill mengikuti bahasa pengguna.

## Alur kerja

### 1. Gali kebutuhan (singkat)

Ikuti bagian "Menggali informasi dari pengguna". Jangan menulis kode sebelum daftar uji terkonfirmasi, karena daftar uji menentukan struktur seluruh aplikasi.

### 2. Siapkan lingkungan

- Pastikan berjalan di Windows. Hasil PyInstaller mengikuti OS tempat build dijalankan, jadi build di luar Windows tidak menghasilkan .exe Windows. Bila bukan Windows, tetap kerjakan tahap 3 sampai 9, lalu serahkan kode beserta `build.bat` dan jelaskan bahwa build harus dijalankan di Windows.
- Periksa `python --version` (minimal 3.10). Bila Python tidak ada, minta pengguna memasangnya, lalu berhenti sampai tersedia.
- Buat virtual environment bersih di folder proyek (`python -m venv .venv`). Lingkungan bersih menjaga ukuran .exe tetap kecil dan dependensinya jelas.
- Pasang: `streamlit pandas numpy openpyxl xlsxwriter plotly pytest streamlit-desktop-app`. Catat versi terpasang di `requirements.txt` (versi terkunci).

### 3. Tulis kode dengan struktur baku

```
<nama-app>/
  app.py                 # UI Streamlit
  core/mapping.py        # sinonim kolom, tebakan pemetaan, parsing & validasi tipe
  core/redflags.py       # satu fungsi per uji
  core/scoring.py        # skor risiko & tingkat Merah/Kuning/Hijau
  core/export.py         # kertas kerja Excel
  core/explain.py        # teks makna, keterbatasan, langkah verifikasi per uji
  core/version.py        # APP_VERSION
  tests/synth_data.py    # pembangkit data sintetis + anomali yang diketahui
  tests/test_redflags.py # pytest: setiap anomali harus tertangkap
  .streamlit/config.toml
  requirements.txt
  build.bat
  PANDUAN_PENGGUNA.md
```

Hanya tulis fungsi, penjelasan, tab, dan bobot untuk uji yang dipilih. Uji yang tidak dipilih tidak boleh muncul di UI, karena tab kosong membingungkan auditor.

**Kontrak fungsi uji** (seragam agar skor dan ekspor bisa digabung otomatis):

```python
def uji_xxx(df: pd.DataFrame, params: dict) -> pd.DataFrame:
    """Mengembalikan DataFrame dengan index sama dengan df, berisi kolom:
    flag_xxx (bool) dan alasan_xxx (str, kosong bila tidak terkena flag)."""
```

`df` memakai nama kolom kanonik hasil pemetaan. Fungsi tidak boleh mengubah `df` asli. Kolom flag, alasan, skor, dan tingkat selalu ditempatkan di sebelah kanan data asli.

### 4. Pemetaan kolom dan validasi input

Kolom kanonik:

| Kanonik | Contoh sinonim untuk tebakan otomatis |
|---|---|
| id_transaksi | id, no_transaksi, doc_no, nomor dokumen, voucher |
| tanggal | date, tgl, posting_date, tanggal posting |
| waktu | jam, time, timestamp, waktu posting |
| vendor | supplier, pemasok, payee, nama vendor |
| nominal | amount, jumlah, nilai, total, debit |
| pembuat | created_by, user, maker, dibuat oleh |
| penyetuju | approved_by, approver, checker, disetujui oleh |
| rekening | bank_account, no_rek, nomor rekening |
| sumber_jurnal | source, jenis jurnal, je_type, manual/otomatis |
| kategori | akun, gl_account, cost_center, jenis biaya |

Aturan:
- Tebak pemetaan dari sinonim (tanpa membedakan huruf besar-kecil, spasi, atau garis bawah), lalu tampilkan sebagai `selectbox` yang bisa dikoreksi auditor. Sediakan opsi "(tidak ada)".
- Excel dengan banyak sheet: minta auditor memilih sheet.
- Parsing nominal harus menangani "1.234.567,89", "1,234,567.89", "Rp 1.000.000", dan angka negatif dalam kurung. Parsing tanggal mencoba format hari-dulu (dd/mm/yyyy) lebih dulu.
- Jangan membuang baris gagal parse secara diam-diam. Tampilkan jumlah dan contohnya, lalu sertakan di sheet "Baris Gagal Validasi". Baris yang hilang tanpa jejak merusak klaim "seluruh populasi".
- Tampilkan matriks "Uji → kolom yang dibutuhkan → status (siap / kolom belum dipetakan)" agar auditor tahu kenapa suatu uji tidak berjalan.

### 5. Implementasikan uji yang dipilih

Gunakan spesifikasi berikut. Semua ambang menjadi parameter sidebar dengan nilai default di bawah (kecuali pengguna skill memberi default lain).

**Benford's Law (digit pertama)**: kolom `nominal`.
- Ambil nilai absolut ≥ 10, lalu hitung digit pertama 1 sampai 9 dan bandingkan dengan log10(1 + 1/d).
- Hitung MAD dan beri kesimpulan Nigrini: ≤0,006 sesuai; ≤0,012 cukup sesuai; ≤0,015 agak menyimpang; >0,015 tidak sesuai.
- Hitung z-statistik per digit. Transaksi yang digit pertamanya berlebih signifikan (z > 1,96 dan proporsi aktual > harapan) terkena flag.
- Bila data valid < 500 baris, tampilkan peringatan bahwa hasil tidak andal. Tampilkan juga catatan bahwa Benford tidak cocok untuk nominal tarif tetap atau rentang sempit.
- Grafik: batang aktual dibandingkan garis harapan.

**Pembayaran ganda**: `vendor`, `nominal`, `tanggal` (opsional `id_transaksi`).
- Vendor (dinormalisasi: huruf kecil, spasi dirapikan) dan nominal sama, dengan selisih tanggal ≤ jendela (default 7 hari) dan ID berbeda. Semua anggota pasangan terkena flag dan alasannya menyebut ID pasangannya.

**Split payment**: `vendor`, `nominal`, `tanggal`; parameter `batas_persetujuan` (wajib diisi, tanpa default angka).
- Untuk vendor yang sama dalam jendela (default 7 hari), cari ≥ 2 transaksi yang masing-masing di bawah batas tetapi jumlahnya ≥ batas. Tandai juga transaksi di pita 90 sampai <100% batas.
- Uji ini nonaktif dengan pesan jelas sampai batas diisi, karena batas persetujuan berbeda di setiap organisasi.

**Rekening bank bersama**: `rekening`, `vendor`.
- Normalisasi nomor rekening (hapus spasi, titik, dan tanda hubung). Rekening yang dipakai ≥ 2 vendor berbeda terkena flag dan alasannya menyebut daftar vendornya.

**Angka bulat**: `nominal`; parameter `kelipatan` (default 1.000.000) dan `nominal_minimum` (default 10.000.000).
- Flag bila nominal ≥ minimum dan habis dibagi kelipatan. Nominal kecil yang bulat itu wajar, jadi wajib ada batas minimum.

**Jurnal tidak wajar**: tiga sub-uji yang masing-masing aktif bila kolomnya tersedia.
- Di luar jam kerja (`waktu` atau `tanggal` yang berisi jam): sebelum 07.00 atau setelah 19.00 (dapat diatur), Sabtu, atau Minggu.
- Jurnal manual (`sumber_jurnal`): nilai yang cocok dengan daftar kata yang bisa diatur (default: manual, mnl, adjustment, penyesuaian).
- Segregation of duties (`pembuat`, `penyetuju`): pembuat sama dengan penyetuju, atau penyetuju kosong.

**Outlier**: `nominal` (opsional `kategori` atau `vendor` sebagai kelompok).
- Gunakan modified z-score berbasis median/MAD per kelompok: |0,6745 × (x − median) / MAD| > 3,5. Kelompok dengan < 5 transaksi atau MAD = 0 memakai perhitungan populasi. Metode ini dipilih karena rata-rata dan standar deviasi biasa ikut terdistorsi oleh outlier itu sendiri.

**Uji tambahan** yang diminta pengguna skill boleh ditambahkan dengan kontrak fungsi yang sama, penjelasan di `explain.py`, bobot skor, dan anomali sintetis tersendiri.

### 6. Skor risiko

- Skor = jumlah bobot flag + poin nominal.
- Bobot default (dapat diubah di sidebar, bagian "Pengaturan lanjutan"): pembayaran ganda 3, split payment 3, rekening bersama 3, SoD 3, outlier 2, di luar jam kerja 2, jurnal manual 1, angka bulat 1, Benford 1.
- Poin nominal: +2 bila nominal ≥ persentil 95 populasi, +1 bila ≥ persentil 75. Bila auditor mengisi "batas materialitas", nominal ≥ batas itu mendapat +2.
- Tingkat: **Merah** skor ≥ 5, **Kuning** 3 sampai 4, **Hijau** 1 sampai 2 (ambang dapat diatur). Transaksi tanpa flag tidak masuk daftar tindak lanjut. Poin nominal saja tanpa flag tidak membuat transaksi masuk daftar.

### 7. Antarmuka Streamlit

- **Sidebar**: unggah file (CSV/XLSX), pilih sheet, parameter tiap uji, pengaturan lanjutan (bobot dan ambang tingkat), tombol "Jalankan Analisis".
- **Langkah 1 – Pemetaan kolom**: selectbox pemetaan, pratinjau 10 baris, matriks kesiapan uji, ringkasan baris gagal validasi.
- **Ringkasan**: jumlah transaksi, jumlah transaksi ber-flag, total nilai terpapar (Rp), jumlah per tingkat Merah/Kuning/Hijau, dan grafik flag per uji.
- **Tab per uji**: penjelasan (makna flag, keterbatasan, langkah verifikasi yang disarankan) dalam `st.expander` yang terbuka secara default, grafik, dan tabel temuan.
- **Tab "Daftar Tindak Lanjut"**: transaksi ber-flag diurutkan dari skor tertinggi lalu nominal terbesar, dengan kolom alasan yang digabung dan mudah dibaca.
- **Tombol "Unduh Kertas Kerja Excel"**.
- Simpan hasil di `st.session_state` agar interaksi tidak memicu perhitungan ulang. Gunakan `st.cache_data` untuk pembacaan file.
- Pesan galat ditulis untuk manusia ("Kolom nominal berisi teks pada 12 baris, contoh: ...") dan tidak pernah berupa traceback mentah.

### 8. Ekspor kertas kerja Excel

Nama file: `KKA_RedFlag_<nama-file-input>_<yyyymmdd-HHMM>.xlsx`. Sheet:
1. **Ringkasan**: statistik utama dan hitungan per tingkat.
2. **Daftar Tindak Lanjut**: diurutkan menurut skor, diberi pewarnaan baris Merah/Kuning/Hijau, ditambah kolom kosong "Hasil Verifikasi" dan "Catatan Auditor" untuk diisi manual.
3. **Satu sheet per uji** yang dijalankan.
4. **Data Lengkap**: data asli + kolom flag/alasan/skor/tingkat di kanan.
5. **Baris Gagal Validasi** (bila ada).
6. **Parameter & Log**: versi aplikasi, waktu analisis, nama file, hash SHA-256 file input, jumlah baris, pemetaan kolom, semua parameter dan bobot, serta catatan "Hasil uji adalah daftar tindak lanjut, bukan bukti kecurangan."

Header dibekukan, filter otomatis aktif, format angka `#.##0`, dan lebar kolom disesuaikan.

### 9. Validasi dengan data sintetis (wajib lolos sebelum build)

- `tests/synth_data.py` membangkitkan ±2.000 transaksi wajar (nominal log-normal agar mendekati Benford) dengan seed tetap, lalu menyisipkan anomali yang diketahui untuk setiap uji yang dipilih, misalnya 3 pasang pembayaran ganda, 2 kelompok split payment, 1 rekening dipakai 3 vendor, nominal bulat besar, jurnal pukul 23.00 dan hari Minggu, pembuat = penyetuju, nilai ekstrem, dan blok nominal berdigit awal sama untuk Benford. Catat ID setiap anomali beserta uji yang seharusnya menangkapnya.
- `tests/test_redflags.py`:
  - Setiap ID anomali harus terkena flag oleh ujinya (recall 100%).
  - Tingkat flag pada transaksi wajar dilaporkan. Bila > 5% untuk satu uji, periksa logika atau default ambangnya.
  - Uji pemetaan: data dengan nama kolom acak dan format angka Indonesia ter-parse benar.
  - Uji ekspor: file Excel terbentuk dengan semua sheet wajib.
- Jalankan `pytest -q`. Bila ada yang gagal, perbaiki kode (bukan datanya) lalu ulangi sampai lulus.
- Jalankan juga `streamlit run app.py --server.headless true` beberapa detik dan pastikan tidak ada galat saat start.
- Simpan file data sintetis sebagai `contoh_data_sintetis.xlsx` agar auditor bisa mencoba aplikasi.

### 10. Kemas menjadi .exe

Jalur utama memakai **streamlit-desktop-app**:

```
streamlit-desktop-app build app.py --name <NamaApp>
```

- Jalankan `streamlit-desktop-app build --help` lebih dulu untuk melihat opsi versi terpasang, misalnya untuk meneruskan opsi PyInstaller seperti `--collect-all plotly`, `--add-data`, atau ikon.
- Folder `core/` dan `.streamlit/config.toml` harus ikut terbawa. Periksa hasilnya dengan menjalankan .exe.

`.streamlit/config.toml` wajib berisi:

```toml
[browser]
gatherUsageStats = false
[server]
headless = true
[global]
developmentMode = false
```

**Jalur cadangan: PyInstaller manual**, dipakai bila build gagal atau .exe galat saat dijalankan. Buat `launcher.py`:

```python
import os, sys
from streamlit.web import cli as stcli

def resource(path):
    base = getattr(sys, "_MEIPASS", os.path.dirname(os.path.abspath(__file__)))
    return os.path.join(base, path)

if __name__ == "__main__":
    sys.argv = ["streamlit", "run", resource("app.py"),
                "--global.developmentMode=false",
                "--server.headless=true",
                "--browser.gatherUsageStats=false"]
    sys.exit(stcli.main())
```

Lalu jalankan:

```
pyinstaller launcher.py --name <NamaApp> --onefile --collect-all streamlit --collect-all plotly --add-data "app.py;." --add-data "core;core" --add-data ".streamlit;.streamlit"
```

Bila ada modul yang hilang saat runtime, tambahkan `--collect-all <paket>` atau `--hidden-import <modul>`, lalu build ulang. Pada jalur ini aplikasi terbuka di browser lokal (localhost), dan data tetap di komputer.

**Uji asap .exe**: jalankan `dist/<NamaApp>.exe`, tunggu sampai 60 detik, lalu pastikan prosesnya tetap hidup dan tidak ada galat di konsol. Tutup proses yang kamu jalankan. Laporkan ukuran file dan peringatkan bahwa startup pertama bisa lambat.

`build.bat` berisi urutan perintah build yang berhasil, supaya pengguna bisa membangun ulang sendiri.

### 11. Serahkan

Lihat "Format output".

## Menggali informasi dari pengguna

Ajukan **satu pertanyaan per giliran**. Setiap pertanyaan berisi tiga pilihan spesifik plus "Lainnya (tulis sendiri)". Gunakan tool pertanyaan interaktif bila tersedia, atau daftar berlabel A sampai D bila tidak. Lewati pertanyaan yang jawabannya sudah ada di percakapan. Urutannya:

1. **Uji yang disertakan.** Ini satu-satunya pertanyaan yang wajib ditanyakan. Gunakan pilihan ganda multi-pilih untuk tujuh uji, ditambah opsi tulis sendiri untuk uji tambahan. Bila tool tidak mendukung multi-pilih, tawarkan paket: (A) pembayaran (ganda, split, rekening bersama, angka bulat), (B) jurnal (jurnal tidak wajar, Benford, outlier), (C) ketujuh uji.
2. **Ambang default.** Tampilkan default dari skill ini dalam satu daftar ringkas, lalu tanyakan: pakai default, ubah sebagian, atau isi sendiri. Batas persetujuan untuk split payment harus diisi bila uji itu dipilih. Bila pengguna tidak tahu, biarkan kosong di aplikasi dan beri tahu bahwa auditor wajib mengisinya.
3. **Nama aplikasi dan folder output.** Asumsikan `AuditRedFlag` di folder kerja saat ini bila pengguna tidak peduli. Sebutkan asumsi itu, lalu tanyakan hanya bila konteksnya tidak jelas.

Untuk hal lain (mata uang Rupiah, bahasa Indonesia, bobot skor, jam kerja), pakai default dan sebutkan sebagai asumsi dalam ringkasan sebelum menulis kode. Jangan menanyakannya satu per satu.

Sebelum menulis kode, kirim ringkasan maksimal 6 baris (uji, ambang, nama app, asumsi), lalu minta konfirmasi.

## Format output

Pesan penyerahan akhir harus singkat dan memuat:
1. Lokasi `.exe` (path lengkap) dan ukurannya.
2. Lokasi folder kode, `build.bat`, `PANDUAN_PENGGUNA.md`, dan `contoh_data_sintetis.xlsx`.
3. Hasil validasi dalam satu tabel: uji | anomali disisipkan | tertangkap | tingkat flag pada data wajar.
4. Asumsi yang dipakai (ambang default, batas yang belum diisi).
5. Catatan keterbatasan: Benford untuk data sedikit, uji yang nonaktif bila kolom tidak tersedia, startup .exe yang lambat, dan pengingat agar akses ke folder data dan file hasil diatur.

`PANDUAN_PENGGUNA.md` (bahasa awam, maksimal 2 halaman) berisi cara membuka aplikasi, menyiapkan file, memetakan kolom, membaca hasil dan tingkat risiko, menindaklanjuti item, serta penegasan bahwa flag bukan bukti kecurangan.

## Standar kualitas output

Aplikasi baru boleh diserahkan bila semua poin ini terpenuhi:
- `pytest` lulus dan setiap anomali sintetis tertangkap oleh ujinya.
- .exe terbentuk dan lolos uji asap. Bila build tidak mungkin dilakukan (bukan Windows), nyatakan dengan jelas dan serahkan `build.bat`.
- Hanya uji yang dipilih yang muncul di UI, dan setiap uji punya penjelasan makna, keterbatasan, dan langkah verifikasi.
- Tidak ada panggilan jaringan eksternal dan telemetri Streamlit mati.
- Ekspor Excel memuat semua sheet wajib, termasuk "Parameter & Log" dengan hash file input.
- Tidak ada baris data yang hilang tanpa dilaporkan.
- Seluruh teks UI berbahasa Indonesia dan tidak menyebut flag sebagai "fraud" atau bukti kecurangan.

## Kasus tepi

- **Pengguna melampirkan data asli**: jangan memakainya untuk pengembangan atau pengujian. Gunakan data sintetis, karena data audit bersifat rahasia. Data asli hanya boleh dibaca untuk mempelajari nama dan tipe kolom (tanpa menyalin isinya) agar sinonim pemetaan lebih akurat.
- **Uji yang diminta tidak dapat dibangun dari data yang ada** (misalnya SoD tanpa kolom penyetuju): tetap bangun ujinya. Aplikasi menampilkannya sebagai "kolom belum dipetakan", bukan galat.
- **Build streamlit-desktop-app gagal**: baca pesan galatnya, coba satu perbaikan yang jelas, lalu pindah ke jalur PyInstaller manual. Jangan mengulang perintah yang sama berkali-kali.
- **Kedua jalur build gagal**: serahkan kode yang sudah lulus pytest, cara menjalankannya dengan `streamlit run app.py`, galat build terakhir, dan langkah yang sudah dicoba. Jangan menyatakan .exe berhasil dibuat.
- **File sangat besar (> 500.000 baris)**: gunakan operasi vektor pandas. Hindari `iterrows`. Untuk pembayaran ganda dan split payment, urutkan per vendor dan tanggal lalu bandingkan dalam jendela, bukan dengan self-join penuh. Tampilkan progres.
- **Nominal negatif (retur atau kredit memo)**: uji Benford dan angka bulat memakai nilai absolut. Pembayaran ganda tidak memasangkan nominal positif dengan negatif.
- **Permintaan di luar cakupan** (dashboard online, koneksi langsung ke ERP, analisis satu file tanpa aplikasi): jelaskan bahwa skill ini membangun aplikasi lokal, lalu tawarkan versi yang sesuai cakupan.
- **Pengguna meminta aplikasi menyimpulkan "fraud"**: tolak bagian itu, jelaskan prinsip 1, dan pertahankan istilah "item tindak lanjut".
