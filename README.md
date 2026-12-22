# 📊 Analisis Evolusi Taktik & Performa Manchester United (EPL 2006–2018)

Proyek analisis data statistik Premier League musim **2006–2007 hingga 2017–2018** (12 musim) dengan fokus pada perjalanan **Manchester United** melintasi tiga era manajer:

1. **Era Sir Alex Ferguson / SAF (2006–2013)**
2. **Era Transisi: David Moyes & Louis van Gaal (2013–2016)**
3. **Era Jose Mourinho (2016–2018)**

---

## 📁 Isi Repository

| File | Keterangan |
| --- | --- |
| `ggmunyuk.ipynb` | Notebook utama berisi pembersihan data, *feature engineering*, visualisasi, analisis per lini, korelasi, dan *clustering*. |
| `epl2006-2018.csv` | Dataset mentah statistik Premier League (240 baris × 56 kolom, mencakup 39 tim unik). |
| `epl_2006_2018_clean.csv` | Hasil ekspor dataset bersih dengan metrik turunan tambahan (`points`, `goal_diff`, `shot_conversion`, `pass_per_goal`, `era`, dll.). |

---

## 🔍 Ringkasan Temuan Utama

- **Kenapa Era SAF (2006–2013) Sangat Dominan vs Big 6 Lain?**
  - **Mesin Gol & Pertahanan Rapat:** Rata-rata **87,0 poin/musim** (vs **68,6** rata-rata Big 6 lain), mencetak **81,4 gol** (vs **65,7**) dan hanya kebobolan **30,6 gol** (vs **38,9**).
  - **Lebih Klinis:** Total tembakan mirip (**661** vs **639**), tetapi konversi tembakan menjadi gol jauh lebih tinggi (**12,4%** vs **10,3%**).
  - **Aliran Bola Efisien:** Cuma butuh **236 umpan per gol** (vs **281** di Big 6 lain), bukan sekadar memutar bola.
- **Era Transisi (2013–2016):**
  - Penguasaan bola cenderung pasif dengan lonjakan rasio umpan per gol (mencapai **409 umpan/gol** di musim 2015–2016), ketergantungan *crossing* (**15,6+ cross/gol**), dan merosotnya gol serangan balik cepat (*fastbreak*).
- **Era Mourinho (2016–2018):**
  - Pertahanan kembali solid dan sempat finis #2 dengan 81 poin (2017–2018), namun konversi peluang (sempat turun ke **9,1%** di 2016–2017) serta kedisiplinan kartu masih tertinggal dibanding standar era SAF.
- **Korelasi terhadap Poin MU (2006–2018):**
  - Bukan banyaknya umpan (`total_pass` berkorelasi **-0,36** dengan poin MU), melainkan **efisiensi umpan menjadi gol** (`pass_per_goal`: **-0,81**), produktivitas gol (`goals`: **+0,83**), dan minimnya umpan aman ke belakang (`backward_ratio`: **-0,80**).

---

## 🛠️ Teknologi & Library

- Python 3
- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `scikit-learn` (untuk *K-Means Clustering* gaya bermain tim)

---

## 🚀 Cara Menjalankan

1. Clone repository ini:
   ```bash
   git clone https://github.com/USERNAME/NAMA-REPO.git
   cd NAMA-REPO
   ```
2. Pastikan library terpasang:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Buka `ggmunyuk.ipynb` menggunakan Jupyter Notebook, JupyterLab, atau VS Code.
