# Aşama 2 — Keşifsel Veri Analizi (EDA) ve İstatistik

**Öğrenci:** Şehmuz Yusuf Atay (363425023)  
**Hedef:** Temizlenmiş veri seti üzerinde değişken dağılımlarını, korelasyonları ve kategori bazlı talep dinamiklerini incelemek.

## Yapılan İşlemler
- **Temel İstatistikler:** `Demand` değişkeni için ortalama `104.20`, medyan `100.00` ve standart sapma `46.69` (aralık: `4 – 319`) olarak hesaplandı.
- **Korelasyon Analizi:** Talep ile en güçlü pozitif ilişki `Promotion` (`+0.2811`) ve `Discount` (`+0.2233`) değişkenlerinde; en belirgin negatif ilişki ise `Epidemic` (`-0.3647`) değişkeninde gözlemlendi.
- **Kategori Karşılaştırması:** Ortalama talep en yüksek `Groceries` (`120.75`) ve `Clothing` (`112.58`), en düşük ise `Furniture` (`73.58`) kategorisinde gerçekleşti.
- **Görselleştirme:** `Demand` dağılımı (Histogram), kategori bazlı talep (Boxplot), indirim–talep ilişkisi (Scatter) ve korelasyon matrisi (Heatmap) grafikleri üretildi.

## Dosya ve Çalıştırma
- `Asama2.ipynb` notebook dosyası Aşama 1 adımlarını koruyarak EDA çıktılarını üretir.