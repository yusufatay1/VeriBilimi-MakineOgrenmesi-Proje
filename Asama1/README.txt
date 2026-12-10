# Aşama 1 — Veri Hazırlama, Temizlik ve Özellik Mühendisliği

**Öğrenci:** Şehmuz Yusuf Atay (363425023)  
**Hedef:** Ürün fiyatı, indirim oranı, kategori ve geçmiş satış verilerinden gelecek dönem ürün talebini (`Demand`) tahmin etmek.

## Yapılan İşlemler
- **Veri Kontrolü:** `76.000` satır ve `16` sütundan oluşan veri setinde eksik değer veya tekrar eden kayıt olmadığı doğrulandı; stoğu tükenen (`Inventory Level = 0` ve `Units Sold = 0`) `406` satır incelendi.
- **Aykırı Değer Temizliği:** `Demand` değişkeni için `Q3 + 3×IQR` (`319.0`) sınırının üzerindeki `36` aşırı uç satır çıkarılarak veri seti `75.964` satıra indirildi.
- **Yeni Özellikler (Feature Engineering):**
  - *Zaman:* `Year`, `Month`, `Day`, `DayOfWeek`, `IsWeekend`
  - *Fiyat:* `NetPrice` (indirimli net fiyat) ve `PriceRatio` (ürün fiyatı / rakip fiyat oranı)
  - *Stok:* `StokYok` (`Inventory Level == 0` göstergesi)

## Dosya ve Çalıştırma
- Veri dosyası (`veri_seti.csv` / `demand_forecasting.csv`) aynı dizinde bulunmalıdır.
- Çıktı: `75.964` satır, `24` sütunluk temizlenmiş veri seti.