# readme.md
# 2025 Yılı EPİAŞ Verileri ile Rüzgar Santrali GÖP Teklif, Tahmin ve Dengesizlik Analizi

Bu depo, Türkiye elektrik piyasası (GÖP) şartlarında seçilen rüzgar enerjisi santrali (**Gülpınar RES / Saros RES**) için **2025 yılı (8.760 saat)** EPİAŞ Şeffaflık Platformu verileri kullanılarak hazırlanan veri ön işleme, üretim tahmini, gelir ve dengesizlik hesaplama kodlarını ve veri setlerini içermektedir.

## Santral ve Dönem Bilgisi
* **Santral:** Gülpınar RES (Saros RES)
* **Zaman Aralığı:** `01.01.2025 00:00` – `31.12.2025 23:00` (8.760 saat)
* **Veri Kaynağı:** EPİAŞ Şeffaflık Platformu (Gerçek Zamanlı Üretim, Piyasa Takas Fiyatı - PTF, Sistem Marjinal Fiyatı - SMF)

## Depo Yapısı
* `OCAKTAN NİSANA.xlsx`, `NİSANDAN TEMMUZA.xlsx`, `TEMMUZDAN EKİME.xlsx`, `EKİMDEN YILSONUNA.xlsx`: 2025 yılına ait dönemlik üretim dosyaları
* `PİYASA TAKAS FİYATI.xlsx`: 2025 yılı saatlik PTF verisi
* `SİSTEM MARJİNAL FİYATI.xlsx`: 2025 yılı saatlik SMF verisi
* `temiz_uretim_2025.csv`: Dönem geçişlerindeki çakışan 72 saat temizlenerek oluşturulmuş 8.760 saatlik üretim verisi
* `birlesik_2025.csv`: Üretim, PTF ve SMF verilerinin `tarih_saat` bazında birleştirilmiş 8.760 saatlik ana tablosu
* `odev_karsilastirma_2025.png`: Ekim–Aralık 2025 test dönemi üretim/teklif ve kümülatif net gelir karşılaştırma grafiği

## Çalıştırma Sırası (Google Colab / Python)
1. **Üretim Verisinin Temizlenmesi:** 4 dönemlik `.xlsx` üretim dosyası birleştirilir, `01.04.2025`, `01.07.2025` ve `01.10.2025` geçişlerindeki tekrarlayan 72 saat çıkarılır ve 8.760 satırlık `temiz_uretim_2025.csv` kaydedilir.
2. **PTF ve SMF ile Birleştirme:** `PİYASA TAKAS FİYATI.xlsx` ve `SİSTEM MARJİNAL FİYATI.xlsx` okunur, zaman damgaları standartlaştırılır ve `birlesik_2025.csv` üretilir.
3. **Gelir ve Dengesizlik Hesabı:** Her saat için GÖP geliri (`Teklif × PTF`), dengesizlik miktarı (`Gerçekleşen - Teklif`) ve dengesizlik bedeli (fazla üretimde `min(PTF, SMF)`, eksik üretimde `max(PTF, SMF)`) hesaplanır.
4. **Tahmin Modeli (`RF v2`) ve Karşılaştırma:** Veri sızıntısı olmadan (`lag >= 24` ve geçmiş pencere istatistikleri) `RandomForestRegressor` eğitilir; Ekim–Aralık 2025 test döneminde `Lag-24` temel yaklaşımı ile kıyaslanır ve grafik üretilir.

## Özet Bulgular

### Tüm 2025 Yılı — Baseline (`Lag-24`)
* **Toplam Üretim:** `597.213,23 MWh` (Ortalama: `68,18 MWh`)
* **Ortalama Fiyatlar:** PTF `2.619,81 TL/MWh` | SMF `2.525,58 TL/MWh`
* **MAE / RMSE:** `44,70 MWh` / `60,75 MWh`
* **GÖP Geliri:** `1.552.316.807,48 TL`
* **Dengesizlik Bedeli:** `-138.083.555,50 TL`
* **Net Gelir:** `1.414.233.251,98 TL`

### Test Dönemi (Ekim – Aralık 2025) Karşılaştırması
| Model / Yaklaşım | MAE (MWh) | RMSE (MWh) | GÖP Geliri (TL) | Dengesizlik Bedeli (TL) | Net Gelir (TL) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline (`Lag-24`)** | `45,79` | `64,13` | `351.618.198,81` | `-30.750.320,07` | `320.867.878,75` |
| **`RF v2` (`Random Forest`)** | `49,14` | `57,26` | `438.190.267,31` | `-116.200.500,55` | `321.989.766,76` |

* Test döneminde `RF v2` modeli `Lag-24` yaklaşımına göre net geliri **`+1.121.888,01 TL`** artırmıştır.
* 
