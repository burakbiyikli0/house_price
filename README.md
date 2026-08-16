# Ev Fiyat Tahmini (California Housing Price Prediction) - Makine Öğrenmesi Projesi

**Projenin Amacı:** 
Bu proje, makine öğrenmesi sürecini gerçek bir veri seti üzerinde uçtan uca uygulamayı hedeflemektedir. Proje kapsamında "California Housing" (Kaliforniya Ev Fiyatları) veri seti kullanılmış olup, evlerin yapısal özellikleri, bölgesel gelir düzeyi ve coğrafi konumu kullanılarak bölgedeki **medyan ev fiyatlarının** tahmin edilmesi (Regresyon problemi) amaçlanmıştır. Proje, kodun adım adım anlaşılabilirliğini ve raporlanabilirliğini artırmak amacıyla **Jupyter Notebook (.ipynb)** formatında hazırlanmıştır.

**Veri Seti Açıklaması:**
Kullanılan veri seti gerçek dünya verisidir ve model eğitimini optimize etmek adına ~20.000 satırlık havuzdan temsili  (3.000 satır) alınarak işlenmiştir. İçerisinde toplam oda sayısı, yatak odası sayısı, hanehalkı medyan geliri, okyanusa yakınlık (kategorik) gibi değişkenler barındırmaktadır.

**Kullanılan Teknolojiler:**
- Python
- pandas & numpy (Veri İşleme)
- scikit-learn (Makine Öğrenmesi Modelleri)
- Jupyter Notebook

**Çalıştırma Adımları:**
1. Projeyi bilgisayarınıza klonlayın veya indirin.
2. Gerekli kütüphaneleri yüklemek için projenin bulunduğu dizinde terminal açarak şu komutu çalıştırın:
   `pip install -r requirements.txt`
3. Terminalde `jupyter notebook` komutunu çalıştırın (veya projeyi VS Code / Google Colab gibi bir IDE üzerinden açın).
4. `house_price_prediction.ipynb` dosyasını açın ve hücreleri baştan sona sırasıyla çalıştırın.
*(Not: Veri seti ilk hücre çalıştığında internet üzerinden dinamik olarak indirilecektir, harici bir csv indirmenize gerek yoktur.)*

**Sonuç ve Değerlendirme:**
Veri ön işleme aşamasında eksik veriler medyan ile doldurulmuş, kategorik değişkenler One-Hot Encoding ile sayısallaştırılmış ve aykırı değerler veri setinden temizlenmiştir. Yeni öznitelikler (Feature Engineering) türetilerek model beslenmiştir. 

Validation aşamasında Linear, Ridge ve Random Forest Regressor algoritmaları karşılaştırılmış; en düşük hatayı veren Random Forest algoritması `GridSearchCV` kullanılarak optimize edilmiştir. Optimizasyon sonucunda en iyi model, hiç görmediği Test verisi üzerinde **0.7270 R² skoru** elde ederek yüksek bir genellenebilirlik başarısı göstermiştir. Feature Importance (Öznitelik Önemi) çıktılarına göre ev fiyatını belirleyen en önemli unsur **"Medyan Gelir (median_income)"** olmuştur.
