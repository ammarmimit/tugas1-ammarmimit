# Data Tugas 1

## Dataset yang Dipilih

| Item | Isi |
|---|---|
| Nama dataset | `[ What Indonesia Reads: Wikipedia Top 1000 Daily ]` |
| Sumber | `[https://www.kaggle.com/datasets/danielaijdkx/indonesian-wikipedia-daily-top-articles]` |
| Lisensi/ketentuan pakai | `[CC0 1.0 Universal (Public Domain Dedication), https://creativecommons.org/publicdomain/zero/1.0/]` |
| Ukuran | `[4.154.200 baris (top_articles.parquet, 21,8 MB); 509.234 baris (spike_series.parquet)]` |
| Periode data | `[Sejak 2015 sampai 2026]` |
| Unit analisis | `[Satu baris = satu artikel pada satu hari]` |

## Mengapa Dataset Ini

- Memenuhi syarat lebih dari 1 juta baris melalui `top_articles.parquet` (4.154.200 baris). Ukuran file kecil karena Parquet terkompresi, bukan karena barisnya sedikit.
- Berasal dari Wikipedia berbahasa Indonesia, sehingga mencerminkan apa yang dibaca pengguna Indonesia.
- Memiliki dimensi waktu yang panjang (sekitar 11 tahun) sehingga cocok untuk analisis temporal pada Milestone 3: tren, pola mingguan dan musiman, serta lonjakan perhatian.
- Tidak memiliki dimensi spasial, jadi analisis difokuskan pada waktu.

## Isi File

| File | Format | Baris (data) | Keterangan |
|---|---|---|---|
| `top_articles.parquet` | Parquet | 4.154.200 | Tabel utama: artikel teratas per hari beserta peringkat dan jumlah tampilan |
| `spike_series.parquet` | Parquet | 509.234 | Deret harian jumlah tampilan di sekitar tanggal lonjakan (`spike_date`) setiap artikel, dengan `day_offset` sebagai selisih hari terhadap lonjakan |
| `attention_spikes.csv` | CSV | sekitar 23.147 | Daftar lonjakan perhatian per artikel: `article`, `title`, `spike_date`, `spike_rank`, `weekday`, dan kolom `views_m*` |
| `daily_totals.csv` | CSV | sekitar 4.165 | Total tampilan harian, dipecah per platform (desktop, mobile web, mobile app) |
| `monthly_top_articles.csv` | CSV | sekitar 6.850 | Ringkasan artikel teratas per bulan |

## Deskripsi Kolom

### `top_articles.parquet`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `date` | TIMESTAMP | Tanggal pengamatan |
| `rank` | BIGINT | Peringkat artikel pada hari tersebut |
| `article` | VARCHAR | Judul halaman (spasi diganti garis bawah) |
| `views` | BIGINT | Jumlah tampilan halaman pada hari tersebut |
| `is_article` | BOOLEAN | Penanda apakah halaman termasuk artikel. Bernilai `True` pada 4.085.992 baris dan `False` pada 68.208 baris (sekitar 1,6%). Arti pastinya perlu dicek di dokumentasi dataset |

### `spike_series.parquet`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `article` | VARCHAR | Judul halaman |
| `spike_date` | TIMESTAMP | Tanggal lonjakan perhatian |
| `day_offset` | BIGINT | Selisih hari terhadap `spike_date` |
| `date` | TIMESTAMP | Tanggal pengamatan |
| `views` | BIGINT | Jumlah tampilan pada tanggal tersebut |

### `daily_totals.csv`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `date` | DATE | Tanggal |
| `views` | BIGINT | Total tampilan |
| `views_desktop` | BIGINT | Tampilan dari desktop |
| `views_mobile_web` | BIGINT | Tampilan dari web seluler |
| `views_mobile_app` | BIGINT | Tampilan dari aplikasi seluler |

### `monthly_top_articles.csv`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `month` | DATE | Bulan |
| `rank` | BIGINT | Peringkat artikel pada bulan tersebut |
| `article` | VARCHAR | Judul halaman |
| `views_in_top_lists` | BIGINT | Total tampilan selama artikel berada di daftar teratas |
| `days_in_top` | BIGINT | Jumlah hari artikel berada di daftar teratas |
| `best_rank` | BIGINT | Peringkat terbaik yang dicapai pada bulan tersebut |

## Cara Memperoleh Data

1. Login ke Kaggle, lalu buka URL dataset di atas dan klik **Download**.
2. Ekstrak arsip, lalu letakkan file ke `data/raw/` tanpa mengubah isinya.
3. Alternatif lewat Kaggle CLI (butuh API token di `~/.kaggle/kaggle.json`):

   ```bash
   kaggle datasets download danielaijdkx/indonesian-wikipedia-daily-top-articles -p data/raw/ --unzip
   ```

4. Pada notebook `01_data_profiling.ipynb`, sesuaikan `DATA_PATH`, misalnya `data/raw/top_articles.parquet`.

## Aturan Penyimpanan

- Data mentah dan hasil olahan besar tidak di-commit ke Git (`data/raw/` dan `data/processed/` sudah masuk `.gitignore`).
- File di `data/raw/` adalah data asli dan tidak boleh diubah.
- Hasil transformasi yang dapat direproduksi disimpan di `data/processed/`.

## Atribusi

Dataset disusun oleh pengguna Kaggle `danielaijdkx` dan dirilis dengan lisensi CC0 1.0. Data dasar berasal dari Wikimedia pageviews API untuk `id.wikipedia.org`, dan diolah secara otomatis oleh pembuat dataset.