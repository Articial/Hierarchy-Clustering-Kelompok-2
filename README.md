# BMW Market Segmentation — Hierarchical Clustering

Proyek akademik Kelompok 2 yang mengeksplorasi segmentasi produk BMW menggunakan hierarchical clustering. Analisis mengelompokkan karakteristik mobil pada dataset historis, kemudian mengevaluasi apakah hasil pengelompokan dapat mendukung eksplorasi keputusan pemasaran.

## Hasil utama

| Metrik | Hasil notebook |
| --- | --- |
| Data observasi | 50.000 baris |
| Periode dataset | 2010–2024 |
| Variabel clustering | 4 |
| Metode | Agglomerative hierarchical clustering, Ward linkage |
| Jumlah kluster yang ditetapkan | 4 |
| Silhouette score | **0,125** |

Skor silhouette yang rendah menunjukkan bahwa pemisahan antar kluster relatif lemah. Empat kluster adalah pilihan eksplorasi pada notebook, bukan jumlah kluster optimal yang telah terbukti. Hasil ini tidak dapat digunakan secara langsung untuk menyimpulkan preferensi pelanggan atau keberhasilan strategi pemasaran.

## Visualisasi hasil

Gambar berikut diekstrak langsung dari output notebook yang tersimpan di repository, bukan hasil simulasi atau analisis baru.

### Perbandingan harga antar kluster

![Boxplot harga mobil BMW berdasarkan empat kluster](docs/showcase/price-by-cluster.png)

Kluster 1 terlihat memiliki median harga yang lebih tinggi, sedangkan distribusi harga kluster 2 dan 3 saling tumpang tindih. Harga saja tidak cukup untuk memvalidasi segmentasi.

### Hierarki pengelompokan

![Dendrogram hierarchical clustering BMW](docs/showcase/dendrogram.png)

Dendrogram memperlihatkan penggabungan bertahap menggunakan Ward linkage. Karena seluruh 50.000 observasi ditampilkan pada output asli, label sampel pada sumbu horizontal sangat padat.

### Korelasi variabel

![Heatmap korelasi empat variabel clustering](docs/showcase/correlation.png)

Korelasi linear berpasangan dalam output ini mendekati nol. Hal tersebut bukan bukti bahwa fitur tidak berguna bagi clustering, tetapi perlu dipertimbangkan bersama evaluasi pemisahan kluster.

## Metodologi

```mermaid
flowchart LR
    A["CSV BMW: 50,000 rows"] --> B["Select 4 numeric features"]
    B --> C["Drop missing values"]
    C --> D["StandardScaler"]
    D --> E["Ward linkage"]
    E --> F["Dendrogram and 4 clusters"]
    F --> G["Visualization and silhouette score"]
```

Variabel yang benar-benar digunakan dalam notebook:

| Variabel | Makna |
| --- | --- |
| `Year` | Tahun produksi |
| `Price_USD` | Harga dalam USD |
| `Engine_Size_L` | Ukuran mesin dalam liter |
| `Mileage_KM` | Jarak tempuh dalam kilometer |

Notebook menggunakan `StandardScaler` untuk menyetarakan skala fitur, `scipy.cluster.hierarchy.linkage(..., method='ward')` untuk membangun hierarki, dan `fcluster(Z, 4, criterion='maxclust')` untuk menghasilkan label. `silhouette_score` kemudian dihitung pada data yang sudah distandardisasi. Volume penjualan tidak dipakai sebagai fitur clustering.

## Reproduksi analisis

- [Notebook analisis](Hierarchical_Clustering_Kelompok_2.ipynb)
- [Dataset CSV](BMW%20sales%20data%20%282010-2024%29%20%281%29.csv)

```bash
git clone https://github.com/Articial/Hierarchy-Clustering-Kelompok-2.git
cd Hierarchy-Clustering-Kelompok-2
python -m venv .venv
source .venv/bin/activate
pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn
jupyter notebook Hierarchical_Clustering_Kelompok_2.ipynb
```

Jalankan sel secara berurutan. Perhitungan Ward linkage dan silhouette pada 50.000 baris membutuhkan memori dan waktu komputasi yang cukup besar. Output yang tersimpan dapat dipelajari langsung tanpa menjalankan ulang seluruh analisis.

## Pengembangan berikutnya

- Bandingkan skor untuk beberapa pilihan jumlah kluster.
- Periksa stabilitas segmen melalui analisis sensitivitas atau subsampling.
- Buat profil kluster dalam satuan asli dan validasi interpretasinya sebelum merumuskan keputusan pemasaran.
- Evaluasi kualitas serta representativitas dataset; tidak ada validasi eksternal dalam notebook ini.

## Referensi

1. Kaggle. BMW Worldwide Sales Records (2010–2024), [referensi dataset dalam README sebelumnya](https://www.kaggle.com/code/mohamedzayton/used-car-data-set-bmw).
2. Ward, J. H. (1963). Hierarchical Grouping to Optimize an Objective Function. *Journal of the American Statistical Association*, 58(301), 236–244.
3. Han, J., Kamber, M., & Pei, J. (2012). *Data Mining: Concepts and Techniques* (3rd ed.). Elsevier.

## Lisensi

README sebelumnya menyatakan [Lisensi MIT](https://opensource.org/licenses/MIT). Ketentuan penggunaan dataset pihak ketiga mengikuti sumber datasetnya.
