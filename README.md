# 📊 RFM Segmentation Analysis

Proyek analisis segmentasi pelanggan menggunakan metode **RFM (Recency, Frequency, Monetary)** berbasis data transaksi penjualan. Proyek ini merupakan bagian dari roadmap Data Analyst di [roadmap.sh](https://roadmap.sh).

---

## 📌 Business Understanding

Bisnis membutuhkan pemahaman mendalam terhadap perilaku pelanggan agar dapat mengoptimalkan strategi pemasaran, meningkatkan retensi, dan mengalokasikan sumber daya secara efisien. Metode RFM memungkinkan segmentasi pelanggan berdasarkan tiga dimensi utama:

- **Recency** — Seberapa baru pelanggan melakukan transaksi terakhir
- **Frequency** — Seberapa sering pelanggan melakukan transaksi
- **Monetary** — Seberapa besar total pengeluaran pelanggan

**Pertanyaan analisis:**
- Berapa nilai Recency, Frequency, dan Monetary rata-rata pelanggan?
- Bagaimana distribusi RFM score di seluruh pelanggan?
- Segmen mana yang mendominasi dan memberikan kontribusi revenue terbesar?
- Segmen mana yang perlu mendapat perhatian khusus dari tim marketing?

---

## 📂 Dataset

- **Sumber**: [Google Sheets – RFM Analysis Data](https://docs.google.com/spreadsheets/d/1WQK9RTO3v5ybtemeFQmLNBenlJVRkRr_582Evjl-LQA/edit?usp=sharing)
- **Periode**: Maret 2020 – April 2023
- **Format**: Data transaksi penjualan per order

| Kolom | Tipe | Keterangan |
|---|---|---|
| `CustomerID` | Integer | ID unik pelanggan |
| `SalesOrderNum` | String | Nomor order transaksi |
| `Amount` | Float | Nilai transaksi |
| `OrderDate` | Date | Tanggal transaksi |

- **Jumlah transaksi** : 27.659
- **Jumlah pelanggan unik** : 18.484

---

## 🚀 Open in Google Colab

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1wPjz0ICfgS9yWfR6otr7DJnznNloT8kX?usp=sharing)

---

## 🛠️ Technologies Used

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)

---

## 📁 Project Structure

```
RFM-Segmentation-Analysis/
│
├── RFM_Segmentation_Analysis.ipynb   # Notebook utama
├── RFM_Analysis_Result.xlsx          # Output hasil analisis
└── README.md
```

---

## 📊 Alur Analisis

```
1. Business Understanding
        ↓
2. Import Library
        ↓
3. Import Dataset (Google Sheets)
        ↓
4. Data Understanding
        ↓
5. Data Preprocessing
   (konversi tipe data, duplikat, reference date)
        ↓
6. Exploratory Data Analysis (EDA)
   (distribusi amount, tren bulanan, top pelanggan,
    perhitungan RFM, scoring, segmentasi)
        ↓
7. Insight & Rekomendasi
        ↓
8. Exporting Data (.xlsx)
```

---

## 👥 Segmen Pelanggan

| Segmen | Deskripsi | Strategi |
|---|---|---|
| **Champions** | Pelanggan terbaik, aktif, dan spending tinggi | Reward eksklusif & program referral |
| **Loyal Customers** | Sering bertransaksi dan konsisten | Loyalty program & komunikasi personal |
| **Potential Loyalist** | Baru aktif dengan potensi besar | Bundling offer & diskon repeat purchase |
| **At Risk** | Pernah aktif tapi mulai jarang | Win-back campaign dengan penawaran terbatas |
| **Can't Lose Them** | High value tapi sudah lama tidak aktif | Pendekatan personal & insentif kuat |
| **Hibernating** | Tidak aktif dalam waktu lama | Reactivation campaign |
| **Lost** | Sudah sangat lama tidak bertransaksi | Survey churn & keputusan re-engagement |

---

## 💡 Key Insights

- **Hibernating** mendominasi jumlah pelanggan — mayoritas pelanggan pernah aktif namun sudah lama tidak bertransaksi.
- **Champions & Loyal Customers** meski jumlahnya kecil, merupakan tulang punggung revenue bisnis (pareto effect).
- Distribusi Frequency sangat right-skewed — sebagian besar pelanggan hanya bertransaksi 1–2 kali.
- **At Risk & Can't Lose Them** adalah segmen kritis yang membutuhkan penanganan segera sebelum benar-benar hilang.

---

## ▶️ Cara Menjalankan

1. Clone repository ini:
   ```bash
   git clone https://github.com/hastabdwn/RFM-Segmentation-Analysis.git
   cd RFM-Segmentation-Analysis
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl
   ```

3. Buka notebook:
   ```bash
   jupyter notebook RFM_Segmentation_Analysis.ipynb
   ```

4. Jalankan semua cell secara berurutan (Run All).

> **Catatan**: Dataset akan otomatis diambil dari Google Sheets saat notebook dijalankan. Pastikan koneksi internet tersedia.

---

## 👤 Author

**hastabdwn**  
[![GitHub](https://img.shields.io/badge/GitHub-hastabdwn-181717?logo=github)](https://github.com/hastabdwn)
