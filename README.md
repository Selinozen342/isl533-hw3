# ISL 533 – HW3: Müşteri Segmentasyonu ve Pazar Sepet Analizi

İTÜ ISL 533 Veri Madenciliği dersi HW3 çalışması.

## İçerik
- `Soru1.ipynb` – Genişletilmiş RFM nitelikleri (RECENCY, FREQUENCY, MONETARY, STD-DEV_INTERVAL, AVG_BASKET)
- `Soru1.xlsx` – Soru 1 sonuç tablosu (1.201 müşteri)
- `Soru2a.ipynb` – Ön işleme (log dönüşümü, uç değer kontrolü, standardizasyon) ve K-means, Fuzzy c-means, SOM, K-medoids, AGNES ile k = 4…10 kümeleme (öklid uzaklığı)
- `Soru2a.xlsx` – Standartlaştırılmış veri ve tüm küme etiketleri (Soru 2b'de kullanılır)
- `Soru2b.ipynb` – Silhouette, Dunn, Tau indeksleri ve Elbow kriteri ile en iyi algoritma ve küme sayısının seçimi
- `Soru2b.xlsx` – 35 kümeleme sonucunun indeks değerleri ve sıralamaları
- `Soru2c.ipynb` – K-means k = 4 çözümünün küme merkezleri (standart, ortalama, medyan) ve küme büyüklükleri
- `Soru2c.xlsx` – Küme merkezleri ve müşteri-küme eşleşmesi (Soru 3'te kullanılır)
- `Soru3a.ipynb` – Değerli ve Kaybedilen müşteriler (0. küme) için kategori seviyesinde Apriori, FP-Growth, Eclat ve çözüm zamanı karşılaştırması
- `Soru3a.xlsx` – Çözüm süreleri ve birliktelik kuralları

## Çalıştırma
1. `pip install -r requirements.txt`
2. `B2B_Transaction_Data.xlsx` dosyasını notebook'larla aynı klasöre koyun (veri repoya eklenmemiştir).
3. Notebook'ları sırayla (Soru 1, Soru 2a, Soru 2b, Soru 2c, Soru 3a, …) baştan sona çalıştırın.
