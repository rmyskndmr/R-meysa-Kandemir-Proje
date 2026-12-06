# Proje Bilgileri

- **Üniversite:** Üsküdar Üniversitesi
- **Program:** Bilgisayar Mühendisliği Yüksek Lisans
- **Ders:** Sayısal Görüntü İşleme
- **Dönem:** 2026–2027 Güz Dönemi
- **Teslim tarihi:** 7 Aralık 2026

## Grup Üyeleri

| Ad Soyad | Öğrenci Numarası |
|---|---|
| Rümeysa Kandemir | 264309005 |

---

# Mikroskobik Görüntülerde Hücre Segmentasyonu ve Sayımı

## Projenin amacı
Bu proje, Cell Tracking Challenge veri setindeki floresan mikroskop görüntülerinde hücreleri klasik görüntü işleme yöntemleriyle arka plandan ayırmayı (segmentasyon) ve görüntü başına hücre sayısını tahmin etmeyi amaçlar. Görüntü iyileştirme, filtreleme, eşikleme, morfolojik işlemler ve bileşen tabanlı hücre sayımı karşılaştırılır.

## Veri seti
- **Veri seti:** Cell Tracking Challenge – Fluo-N2DH-GOWT1
- **İndirme adresi:** https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Notebook, veri setini çalıştırma sırasında otomatik indirip açacak şekilde hazırlanmıştır.
- `selected_frames.csv` dosyası, notebook çalıştırmasında kullanılan geliştirme, doğrulama ve test karelerini; seri numaralarını, anotasyon dosyalarını ve test bloklarını listeler.
- Orijinal veri seti ve anotasyon dosyaları bu teslim paketine eklenmemiştir.

## Proje dosyaları
| Dosya | Açıklama |
|---|---|
| `README.md` | Proje amacı, veri seti, kurulum ve çalıştırma açıklamaları |
| `requirements.txt` | Python bağımlılıkları ve bu teslimi hazırlarken kullanılabilen sürümler |
| `main.ipynb` | Kaynak Google Colab/Jupyter Notebook |
| `selected_frames.csv` | Seçilen görüntü indeksleri ve veri grupları |
| `experiments.csv` | E01–E12 deneyleri ve parametreleri ile geliştirme kümesi hata ölçütleri |
| `validation_results.csv` | Aday pipeline doğrulama sonuçları |
| `final_pipeline.json` | Doğrulama sonucunda seçilen nihai pipeline konfigürasyonu |
| `test_predictions_locked.csv` | Test referansları eklenmeden önce kaydedilen model tahminleri |
| `test_results.csv` | Kilitli tahminlerin gerçek test referanslarıyla birleştirilmiş performans sonuçları |

## Kurulum
Python 3.10 veya üzeri bir ortam ve Jupyter Notebook ya da Google Colab önerilir.

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Google Colab kullanılıyorsa `main.ipynb` dosyasını Colab'a yükleyip hücreleri sırasıyla çalıştırabilirsiniz. Notebook'un ilk hücresi gerekli paketleri ayrıca `pip` ile yükler.

## Çalıştırma
1. `main.ipynb` dosyasını Google Colab veya Jupyter Notebook ile açın.
2. Hücreleri yukarıdan aşağıya sırasıyla çalıştırın.
3. Notebook, Fluo-N2DH-GOWT1 veri setini indirir ve çalışma klasörüne çıkarır.
4. Kare seçimi, görüntü işleme deneyleri, pipeline doğrulaması ve test tahminleri sırasıyla yürütülür.
5. Çalıştırma tamamlandığında notebook kendi çıktı klasöründe CSV ve JSON sonuçlarını üretir.

## Kullanılan yöntemler
- Yoğunluk iyileştirme: Contrast Stretching, Histogram Equalization, CLAHE ve Histogram Matching
- Filtreleme: Gaussian, Median ve Sharpening
- Segmentasyon: Fixed, Otsu ve Adaptive Thresholding
- Morfoloji: Erosion, Dilation, Opening, Closing ve Open-Close
- Hücre ayırma: Connected Components ve Watershed
- Değerlendirme: MAE, RMSE, Bias, tam sayım doğruluğu ve ortalama işlem süresi

## Notebook'ta kayıtlı seçim ve sonuçlar
- Öğrenci numarasının son beş hanesi: `09005`
- Rastgelelik tohumu (seed): `11031`
- Doğrulama aşamasında seçilen aday: `Pipeline_A`
- Nihai ayarlar: orijinal yoğunluk, filtresiz, Otsu segmentasyonu, morfolojik işlem yok, 3x3 kernel, minimum alan 30, connected components, minimum mesafe 7.
- Kaydedilmiş test değerlendirmesinde Baseline ve Final Pipeline için MAE `10.8`, RMSE `14.189198` olarak raporlanmıştır. Bu iki pipeline'ın tahminleri mevcut notebook çıktısında aynı görünmektedir.

## Önemli notlar
`test_predictions_locked.csv`, test referans sayıları eklenmeden önceki tahminleri içerir. `test_results.csv` ise bu tahminlere gerçek referanslar eklendikten sonraki değerlendirmedir. Bu ayrım test sürecinin izlenebilirliği için korunmuştur.

Notebook'taki paket kurulum satırları sürüm sabitlemesi yapmamaktadır. `requirements.txt` içindeki sürümler bu teslim dosyaları hazırlanırken kullanılabilen çalışma ortamından alınmıştır; farklı Python sürümlerinde uyumluluk için gerekirse paket sürümleri yeniden düzenlenmelidir.
