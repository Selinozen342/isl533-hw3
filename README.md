# ISL 533 – HW3: Müşteri Segmentasyonu ve Pazar Sepet Analizi

İTÜ ISL 533 Veri Madenciliği dersi HW3 çalışması.

## Klasör yapısı
```
notebooks/   Soruların kod cevapları (Jupyter notebook)
results/     Notebook'ların ürettiği Excel çıktıları
```

## notebooks
- `Soru1.ipynb` – Genişletilmiş RFM nitelikleri (RECENCY, FREQUENCY, MONETARY, STD-DEV_INTERVAL, AVG_BASKET)
- `Soru2a.ipynb` – Ön işleme (log dönüşümü, uç değer kontrolü, standardizasyon) ve K-means, Fuzzy c-means, SOM, K-medoids, AGNES ile k = 4…10 kümeleme (öklid uzaklığı)
- `Soru2b.ipynb` – Silhouette, Dunn, Tau indeksleri ve Elbow kriteri ile en iyi algoritma ve küme sayısının seçimi
- `Soru2c.ipynb` – K-means k = 4 çözümünün küme merkezleri (standart, ortalama, medyan) ve küme büyüklükleri
- `Soru3a.ipynb` – Değerli ve Kaybedilen müşteriler (0. küme) için kategori seviyesinde Apriori, FP-Growth, Eclat ve çözüm zamanı karşılaştırması
- `Soru4.ipynb` – Değerli ve Kaybedilen müşteriler için birliktelik kurallarına dayalı kategori ve ürün öneri sistemi

## results
- `Soru1.xlsx` – Genişletilmiş RFM tablosu (1.201 müşteri)
- `Soru2a.xlsx` – Standartlaştırılmış veri ve tüm küme etiketleri
- `Soru2b.xlsx` – 35 kümeleme sonucunun indeks değerleri ve sıralamaları
- `Soru2c.xlsx` – Küme merkezleri ve müşteri-küme eşleşmesi
- `Soru3a.xlsx` – Çözüm süreleri ve birliktelik kuralları
- `Soru4.xlsx` – 164 müşterinin her biri için kategori ve ürün önerileri

## Çalıştırma
1. `pip install -r requirements.txt`
2. `B2B_Transaction_Data.xlsx` dosyasını reponun ana klasörüne (notebooks ve results klasörlerinin yanına) koyun. Veri repoya eklenmemiştir.
3. `notebooks` klasöründeki notebook'ları sırayla (Soru 1, Soru 2a, Soru 2b, Soru 2c, Soru 3a, Soru 4) baştan sona çalıştırın.
