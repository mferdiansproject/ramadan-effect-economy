# Metadata Pemrosesan Data Panel: Interpolasi & Pertumbuhan Harga (MoM)

Dokumen ini menjelaskan spesifikasi teknis, aturan pembersihan, dan formula matematis yang digunakan untuk mengubah data panel harga mentah (`pangan_unclean`) menjadi data panel siap analisis (`pangan_clean`).

---

## 1. Identitas Umum Dataset

* **Repositori Sumber:** `mferdiansproject/ramadan-effect-economy`
* **Sumber Input:** `data/data_panel/pangan_unclean/panel_{komoditas}_unclean.csv`
* **Tujuan Output:** `data/data_panel/pangan_clean/panel_{komoditas}_clean.csv`
* **Unit Observasi:** Data panel tingkat kota dan bulan ($i = \text{kota}$, $t = \text{periode tahun–bulan}$).
* **Aturan Pengurutan:** Seluruh baris diurutkan secara deterministik berdasarkan `ID_kota`, `tahun`, dan `bulan` (menggunakan algoritma `mergesort`) sebelum pemrosesan dilakukan.

---

## 2. Tahap 1: Interpolasi Linear Harga (`harga`)

### Tujuan
Mengisi kekosongan data harga bulanan yang terputus sementara agar kontinuitas deret waktu terjaga tanpa mengubah tren dasar maupun mencampur data antar wilayah.

### Aturan Pemrosesan
* **Isolasi per Kota (`groupby("ID_kota")`):** Proses interpolasi dijalankan secara terpisah untuk masing-masing kota. Data harga dari satu kota tidak pernah digunakan untuk mengestimasi kekosongan di kota lain.
* **Hanya Bagian Dalam (`limit_area="inside"`):** Pengisian hanya dilakukan apabila titik kosong diapit oleh dua observasi harga valid sebelum dan sesudahnya. Kekosongan di awal seri (misalnya Januari 2020) atau di akhir seri dibiarkan tetap kosong (`NaN`) dan tidak diekstrapolasi.
* **Batas Maksimal 2 Periode (`limit=2`):** Interpolasi dibatasi maksimal 2 bulan kosong berturut-turut dari titik valid terakhir. Jika terdapat kekosongan yang lebih panjang, sisa periode setelah bulan ke-2 tetap dibiarkan `NaN`.

### Formula Perhitungan
Apabila pada kota $i$ diketahui harga valid pada periode $t_0$ ($P_{i,t_0}$) dan periode $t_0 + k$ ($P_{i,t_0+k}$) dengan jarak antar-titik valid $k \in \{2, 3\}$ (terdapat 1 atau 2 bulan kosong di tengahnya), nilai estimasi harga pada bulan ke-$m$ di antara keduanya dihitung menggunakan persamaan garis lurus:

$$\hat{P}_{i, t_0 + m} = P_{i, t_0} + \frac{m}{k} \left(P_{i, t_0 + k} - P_{i, t_0}\right)$$

* **Kekosongan 1 bulan ($k = 2$):** Nilai pada bulan tengah ($m = 1$) merupakan rata-rata sederhana dari bulan sebelum dan sesudahnya.
* **Kekosongan 2 bulan ($k = 3$):** Selisih harga dibagi menjadi tiga bagian sama besar untuk mengisi bulan pertama ($m = 1$) dan bulan kedua ($m = 2$).

---

## 3. Tahap 2: Pembentukan Pertumbuhan Harga Bulanan (`mom_{nama_komoditas}`)

### Tujuan
Mengukur laju perubahan harga komoditas dari bulan ke bulan (*month-to-month*) dalam skala persentase logaritma natural agar simetris terhadap fluktuasi harga dan selaras dengan satuan inflasi bulanan untuk estimasi model *Two-Way Fixed Effects* (TWFE).

### Aturan Pemrosesan
* **Konvensi Penamaan:** Kolom baru ditempatkan di posisi paling kanan dengan format `mom_{nama_komoditas}` menggunakan huruf kecil tanpa spasi maupun keterangan tahun (contoh: `mom_ayam`, `mom_bawangmerah`, `mom_telur`).
* **Isolasi per Kota (`groupby("ID_kota")`):** Pergeseran periode sebelumnya ($t-1$) dilakukan di dalam masing-masing kota sehingga observasi awal suatu kota tidak terbandingkan dengan observasi akhir kota lain.

### Formula Perhitungan

$$\text{mom}_{i,t} = 100 \times \ln\left(\frac{P_{i,t}}{P_{i,t-1}}\right)$$

Keterangan variabel:
* $\text{mom}_{i,t}$: Laju pertumbuhan harga komoditas di kota $i$ pada bulan $t$ (dalam satuan poin persentase log).
* $P_{i,t}$: Harga komoditas (hasil Tahap 1) di kota $i$ pada bulan $t$ (Rupiah).
* $P_{i,t-1}$: Harga komoditas di kota $i$ pada satu bulan sebelumnya ($t-1$).
* $\ln$: Logaritma natural (basis $e$).

### Catatan Interpretasi & Nilai Kosong (`NaN`)
* **Tanda Nilai:** Nilai positif menunjukkan kenaikan harga dibanding bulan sebelumnya, nilai negatif menunjukkan penurunan harga, dan nilai $0$ menunjukkan harga stabil.
* **Kemunculan `NaN`:** Bulan pertama pada setiap kota selalu bernilai `NaN` karena tidak memiliki pembanding bulan sebelumnya ($P_{i,t-1}$). Nilai `NaN` juga muncul apabila harga pada bulan berjalan ($P_{i,t}$) atau bulan sebelumnya ($P_{i,t-1}$) masih kosong akibat jeda data melebihi batas interpolasi.

---

## 4. Struktur Variabel Output

| Nama Kolom | Tipe Data | Satuan / Format | Keterangan |
| :--- | :--- | :--- | :--- |
| `ID_kota` | `int64` | Kode numerik | Kode unik identifikasi kota/kabupaten sesuai tabel referensi. |
| `nama kota` | `string` | Teks kapital | Nama kota/kabupaten yang telah distandarisasi sesuai kota inflasi. |
| `tahun` | `int64` | `YYYY` | Tahun periode pengamatan. |
| `bulan` | `int64` | `1` – `12` | Bulan periode pengamatan. |
| `harga` | `float64` | Rupiah (Rp) | Harga komoditas bulanan setelah melalui interpolasi linear maksimal 2 periode. |
| `mom_{nama_komoditas}` | `float64` | Poin persentase log | Perubahan harga bulanan terhadap periode sebelumnya ($100 \times \ln(P_t/P_{t-1})$). |