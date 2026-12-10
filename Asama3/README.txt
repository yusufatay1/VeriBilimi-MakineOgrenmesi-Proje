# Aşama 3 — Modelleme (Eğitim)

**Öğrenci:** Şehmuz Yusuf Atay (363425023)  
**Hedef:** Regresyon algoritmalarıyla talep tahmin modellerini eğitmek ve test seti üzerinde karşılaştırmak.

## Yapılan İşlemler
- **Eğitim / Test Ayrımı & Sızıntı Kontrolü:** Veri zaman sırasına göre `%80` eğitim (`60.771`), `%20` test (`15.193`) olarak ayrıldı. Veri sızıntısını önlemek için aynı günkü `Units Sold` çıkarıldı; mağaza-ürün bazında geçmiş talep gecikmeleri (`Demand_Lag_1`, `Demand_Roll7_Mean`) eklendi.
- **Eğitilen Modeller ve Test Sonuçları:**
  - **Doğrusal Regresyon (`LinearRegression`):** MAE `21.988` | RMSE `28.353` | $R^2$ `0.5857`
  - **Polinomsal Regresyon (`Poly2 + Ridge`):** MAE `21.310` | RMSE `27.550` | $R^2$ `0.6088`
  - **Karar Ağacı Regresörü (`DecisionTreeRegressor`):** MAE `20.331` | RMSE `26.913` | $R^2$ `0.6267`

## Dosya ve Çalıştırma
- `Asama3.ipynb` çalıştırıldığında model eğitim tabloları ve karşılaştırma grafikleri oluşturulur.