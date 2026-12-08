# Kesetaraan dan Penyelesaian Pendidikan di Indonesia (SDG 4)

**Kelompok 8 — IJAZAH HUNTER** | Capstone Data Wrangling — Program Studi Sains Data ITERA  
**Kasus 08:** Kesetaraan dan penyelesaian pendidikan (`SD`, `SMP`, `SMA`, `PT` — 38 provinsi Indonesia, 2003–2025)

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3"></a>
  <a href="https://pandas.pydata.org/"><img src="https://img.shields.io/badge/pandas-2.2%2B-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas 2.2+"></a>
  <a href="https://duckdb.org/"><img src="https://img.shields.io/badge/DuckDB-1.0%2B-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB 1.0+"></a>
  <a href="https://sdgs.un.org/goals/goal4"><img src="https://img.shields.io/badge/SDG-4-4C9F38?style=flat-square" alt="SDG 4"></a>
  <a href="reports/validasi_gold.md"><img src="https://img.shields.io/badge/Validasi-16%2F16%20Lolos-2ea44f?style=flat-square" alt="Validasi 16/16 Lolos"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Lisensi-MIT%20%7C%20ODbL%201.0-0969DA?style=flat-square" alt="Lisensi MIT | ODbL 1.0"></a>
</p>

## Pertanyaan yang Dijawab

Pada tahun 2015, angka tingkat penyelesaian SD Indonesia versi **BPS (`var1980`)** tercatat **91,44%**, sedangkan versi **Bank Dunia / WDI (`SE.PRM.CMPT.ZS`)** mencapai **108,90%** (selisih **17,46 poin persen**). Proyek ini membangun pipeline *data wrangling* end-to-end yang dapat dijalankan ulang dari nol untuk menjawab:

1. Bagaimana menyatukan 5 seri pendidikan BPS (tingkat provinsi & nasional) dan 2 seri pembanding WDI ke dalam skema Silver dan panel Gold tanpa mencampur satuan (`persen` vs `rasio_x100` vs `rasio`) atau menghapus anomali dan patahan historis?
2. Bagaimana membedakan sel kosong akibat pemekaran wilayah (38 provinsi, 2003–2025) dari data *missing* murni tanpa melakukan imputasi buatan?
3. Mengapa angka penyelesaian SD BPS dan WDI berbeda tajam, dan apakah seri rasio paritas BPS sebanding dengan pembanding WDI?

## Sumber Data (Lapis Bronze)

Data mentah diunduh otomatis melalui `python unduh_data.py --kasus 8` dan diverifikasi integritasnya menggunakan SHA-256 terhadap `data/raw/MANIFEST.csv` (15 berkas; tidak di-commit ke repo):

- **BPS WebAPI (snapshot 17 Oktober 2026 — 5 seri utama):** `var1980` (Tingkat Penyelesaian SD/SMP/SMA), `var304` (APM SD/SMP/SM), `var2211` (APS 4 kelompok umur), `var2595` (Indeks Paritas Kuintil APK SMA), dan `var2600` (Indeks Paritas Gender APK Perguruan Tinggi).
- **World Bank WDI (snapshot 20 Oktober 2026 — 2 seri pembanding nasional):** `SE.PRM.CMPT.ZS` (Primary Completion Rate) dan `SE.ENR.PRSC.FM.ZS` (Gender Parity Index SD+Menengah).

## Alur Pipeline: Bronze → Silver → Gold → SQL → Rekonsiliasi → Validasi

Seluruh tahapan dijalankan melalui satu perintah `python pipeline.py`:

1. **Ekstraksi (Bronze → Mentah):** `src/ekstraksi/` membaca 14 berkas data/metadata BPS & WDI (`10.865` baris mentah) sambil mencatat `_berkas_raw` dan `_sha256_raw` dari `src.common.manifest`.
2. **Pembersihan & Penyeragaman (Silver):** `src/silver/` menghasilkan `data/silver/silver.parquet` (`5.418` baris, `7` seri, `9` rincian baku, `38` provinsi + nasional `9999`), mengaudit grid `5.776` sel (`599` kosong: `527 belum_ada`, `69 batas_lama`, `3 missing` Aceh 2005 tanpa imputasi), dan mengklasifikasikan `30` patahan wilayah, `1` patahan definisi APM 2007, `18` outlier struktural, serta `0` galat input.
3. **Panel Provinsi & Nasional (Gold):** `src/gold/aturan_seleksi.py` (`K-014`–`K-017`) menyisihkan `241` baris nasional dan memilih `5.177` sel provinsi unik (`0` duplikat). `src/gold/panel.py` membentuk `data/gold/panel_provinsi.parquet` (`769` baris, tingkat penyelesaian melebar per jenjang, rasio paritas dipisah dari partisipasi) + `data/gold/panel_lineage.parquet` (`5.177` sel). `src/gold/nasional_gold.py` membentuk `data/gold/tabel_nasional.parquet` (`241` baris: `152 baris_indonesia` + `89 pembanding`, `0` agregat buatan).
4. **Penyimpanan SQL (DuckDB):** `src/gold/muat_sql.py` menjalankan DDL berkunci primer `src/gold/gudang.sql` ke `data/gold/gudang.duckdb` (tidak di-commit) untuk 5 tabel: `seri` (`7`), `silver` (`5.418`), `gold_panel_provinsi` (`769`), `gold_tabel_nasional` (`241`), dan `gold_rekonsiliasi` (`101`) — seluruhnya `100% COCOK` dengan Parquet.
5. **Rekonsiliasi Nasional:** `src/gold/rekonsiliasi.py` menyusun `data/gold/rekonsiliasi.parquet` (`101` baris, seluruh periode tanpa pasangan tetap tampil, selisih tidak dihapus atau dipaksa sama).
6. **Validasi Otomatis:** `src/validasi/` menjalankan `10` aturan Silver + `6` aturan keras Gold & rekonsiliasi (**16/16 LOLOS, 0 GAGAL**).

## Temuan Utama

- **Misteri Selisih Penyelesaian SD (P1: `var1980 [jenjang=sd]` vs `SE.PRM.CMPT.ZS`):** Bukan galat data, melainkan **definisi berbeda**. BPS mengukur survei Susenas pada kohort umur 13–15 tahun (`persen`, batas atas 100%), sedangkan WDI mengukur *gross intake ratio* administratif kelas terakhir SD tanpa batas umur (`persen_apk`, dapat >100%). Pada 9 tahun beririsan (2015–2023), selisih menyempit konsisten dari **-17,46 pp** (2015) menjadi **-2,12 pp** (2023) dengan median selisih absolut **7,38 pp** (`7,17%` relatif).
- **Pasangan Rasio Paritas (P2 & P3):** Dilaporkan tegas sebagai **definisi berbeda** — `var2600` (gender Perguruan Tinggi, 2020–2025, `rasio_x100`) vs `SE.ENR.PRSC.FM.ZS` (gender SD+Menengah, 1970–2018, `rasio`) memiliki 0 tahun irisan; sedangkan `var2595` (paritas kuintil SMA) tidak memiliki pembanding kuintil di paket WDI.
- **Kualitas Panel 38 Provinsi:** Pemisahan status sel kosong (`belum_ada` vs `batas_lama` vs `missing`) dan penyimpanan penanda patahan/outlier di panel Gold mencegah bias tren akibat pemekaran provinsi dan perubahan definisi APM 2007.

## Struktur Folder

```text
.
├── pipeline.py                # Satu perintah reproduksi: ekstraksi -> silver -> gold -> validasi
├── unduh_data.py              # Pengunduh paket data Bronze & verifikasi SHA-256 MANIFEST.csv
├── requirements.txt           # Daftar pustaka Python
├── log-keputusan.csv          # Log seluruh keputusan wrangling (K-001 s.d. K-017)
├── AI_LOG.md                  # Catatan pemakaian alat AI dan verifikasi tim
├── src/
│   ├── common/                # Modul baku starter (manifest, skema, hasil)
│   ├── ekstraksi/             # Pembaca JSON/CSV BPS & WDI
│   ├── silver/                # Profil, grid 38 provinsi, anomali, dan pembangunan Silver
│   ├── gold/                  # Seleksi Gold, panel provinsi, nasional, rekonsiliasi, DDL & loader DuckDB
│   └── validasi/              # 10 aturan Silver + 6 aturan Gold/rekonsiliasi & kamus data
├── data/
│   ├── silver/                # silver.parquet (5.418 baris)
│   └── gold/                  # panel_provinsi, panel_lineage, tabel_nasional(_lebar), rekonsiliasi (.parquet)
├── docs/                      # seri.csv & data-dictionary.md
├── reports/                   # tim.md, basis_data.md, rekonsiliasi.md, validasi_gold.md, grafik profil
└── results/<nim>/metrics.json # Bukti metrik komponen setiap anggota
```

## Anggota Tim

| Anggota | NIM | Komponen Utama | Peran Sampingan |
| --- | --- | --- | --- |
| Jeremia Halim | `124450101` | Ekstraksi & lineage (`src/ekstraksi/`), nasional & rekonsiliasi | Reproduksi & demo |
| Wielman Itolo Halawa | `124450072` | Profil, pembersihan, & aturan seleksi Gold (`src/silver/`, `src/gold/`) | Koordinator |
| Faiza Try Anjani | `124450075` | Transformasi, panel Gold, & integrasi laporan (`src/silver/`, `src/gold/`) | Analisis utama |
| Caesar Ozora Alrando | `124450017` | Penyimpanan SQL DuckDB & perbandingan dokumen (`src/gold/`) | Penjaga data & evaluasi |
| Bima Ekayasa | `124450106` | Validasi Silver/Gold & dokumentasi (`src/validasi/`, `docs/`) | Integrator |

## Tautan Laporan & Dokumentasi

- [Laporan Tim Lengkap (`reports/tim.md`)](reports/tim.md)
- [Log Keputusan Wrangling (`log-keputusan.csv`)](log-keputusan.csv)
- [Catatan Penggunaan AI (`AI_LOG.md`)](AI_LOG.md)
- [Kamus Data (`docs/data-dictionary.md`)](docs/data-dictionary.md)
- [Audit Pilihan Basis Data DuckDB (`reports/basis_data.md`)](reports/basis_data.md)
- [Hasil Rekonsiliasi Nasional (`reports/rekonsiliasi.md`)](reports/rekonsiliasi.md)
- [Hasil Validasi Gold & Rekonsiliasi (`reports/validasi_gold.md`)](reports/validasi_gold.md)
- [Perbandingan Metadata BPS vs WDI (`sprint/sprint-1/124450106.md`)](sprint/sprint-1/124450106.md)

## Cara menjalankan ulang

```bash
git clone https://github.com/jeremiahalim/capstone-dw-kelompok-08.git && cd capstone-dw-kelompok-08
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 8
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

## Lisensi

Kode starter dan skrip pipeline menggunakan lisensi MIT (`LICENSE`). Data mentah mengikuti lisensi sumber (`data/LISENSI.md` setelah diunduh); data turunan memakai ODbL 1.0 dengan atribusi BPS dan World Bank (WDI).
