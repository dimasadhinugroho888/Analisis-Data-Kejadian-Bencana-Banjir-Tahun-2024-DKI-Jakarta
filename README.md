# 💧 Analisis Data Kejadian Bencana Banjir DKI Jakarta Tahun 2024

## 📝 Ringkasan Proyek

Proyek ini bertujuan untuk menganalisis dan memvisualisasikan data kejadian bencana banjir di DKI Jakarta selama tahun 2024. Dengan menggunakan data resmi dari portal Satu Data Jakarta, analisis ini berfokus pada tiga pilar utama:

1.  **Temporal:** Mengidentifikasi tren bulanan dan puncak kejadian banjir.
2.  **Spasial:** Menetapkan *hotspot* banjir di tingkat Kota Administrasi (wilayah).
3.  **Dampak:** Mengukur dan memprioritaskan Kelurahan dengan dampak RW terdampak kumulatif tertinggi.

Analisis ini sangat penting sebagai dasar informasi bagi pihak terkait untuk perencanaan mitigasi dan alokasi sumber daya yang lebih terfokus.

---

## 💾 Detail Dataset

Dataset yang digunakan bersumber dari **Data Kejadian Bencana Banjir Tahun 2024** dari Satu Data Jakarta.

| Kolom Kunci di Dataset | Deskripsi | Teknik Pembersihan |
| :--- | :--- | :--- |
| `periode_data` | Periode waktu kejadian (Format YYYYMM). | Dikonversi menjadi string `YYYY-MM` untuk analisis urutan waktu. |
| `wilayah` | Kota Administrasi (misal: JAKARTA SELATAN). | Standardisasi teks (huruf kapital). |
| `kelurahan` | Nama Kelurahan yang terdampak. | Standardisasi teks (huruf kapital). |
| `jumlah_rata_rata_ketinggian_air` | Ketinggian genangan air (misal: "10 s.d 60 cm"). | **Dikonversi** menjadi kolom numerik (`TINGGI_GENANGAN_CM_NUM`) dengan mengambil angka pertama. |
| `jumlah_rw_terdampak` | Jumlah Rukun Warga (RW) yang terdampak. | Dikonversi ke tipe data numerik. |

---

## 📈 Tiga Pilar Analisis

Berikut adalah ringkasan dari hasil visualisasi yang akan Anda dapatkan:

### 1. Analisis Temporal: Tren Bulanan 📉

Visualisasi berupa **diagram garis (Line Plot)** yang menunjukkan fluktuasi jumlah kejadian banjir dari bulan ke bulan.

* **Tujuan:** Mengidentifikasi bulan **puncak kejadian** (frekuensi tertinggi), yang menunjukkan kapan Pemprov DKI harus mencapai kesiapsiagaan maksimum.

### 2. Analisis Spasial: Hotspot Kota 🗺️

Visualisasi berupa **diagram batang ganda (Dual-Axis Plot)** yang membandingkan:
* Berapa kali suatu kota terdampak (*Frekuensi* - Sumbu Y Kiri).
* Rata-rata kedalaman banjir di kota tersebut (*Ketinggian Rata-rata* - Sumbu Y Kanan).
    
* **Tujuan:** Memahami apakah suatu kota sering banjir ringan atau jarang banjir, tetapi parah.

### 3. Analisis Dampak Granular: Prioritas Kelurahan 🎯

Visualisasi berupa **diagram batang (Bar Plot)** yang menampilkan 5 Kelurahan dengan total kumulatif **RW terdampak tertinggi**.

* **Tujuan:** Menyediakan daftar lokasi yang membutuhkan intervensi infrastruktur atau sosial-ekonomi paling mendesak, berdasarkan dampak terluasnya terhadap populasi.

---

