# Banka Müşterilerinin Vadeli Mevduat Aboneliğinin Tahmini

## Proje konusu
Banka müşterisinin vadeli mevduat hesabı açıp açmayacağını (`deposit`: yes/no) üç farklı sınıflandırma algoritmasıyla tahmin etmek.

## Grup Üyeleri
* **Kevser Didar Çelikçi**
* **Nasuh Kerem Şahna**
* **Bilal Taha Kabakçı**

## Veri seti
- Dosya: `bank.csv`
- Boyut: 11.162 satır × 17 sütun
- Hedef değişken: `deposit`
- Sınıflandırma türü: İkili sınıflandırma
- Eksik değer: Yok
- Veri seti adresi: https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset

## Çalıştırma adımları
1. `bank.csv` ve `Bank_ML_Donem_Projesi.ipynb` dosyalarını aynı klasörde tutun.
2. Python 3.10 veya üzeri bir ortam oluşturun.
3. Terminalde `pip install -r requirements.txt` komutunu çalıştırın.
4. Jupyter Notebook veya Google Colab ile `Bank_ML_Donem_Projesi.ipynb` dosyasını açın.
5. Hücreleri yukarıdan aşağıya `Restart & Run All` deyip çalıştırın.
6. Google Colab kullanıyorsanız `bank.csv` dosyasını oturuma yükleyin.

## Kullanılan kütüphaneler
- pandas
- numpy
- matplotlib
- scikit-learn
- statsmodels
- jupyter

## Yöntem özeti
- Stratified Train / Validation / Test: %70 / %15 / %15
- Ön işleme: medyan ve en sık değer ile eksik değer doldurma, StandardScaler, OneHotEncoder
- Modeller: KNN, SVM (RBF), Logistic Regression
- Hiperparametre seçimi: Validation Macro F1
- 5-Fold Stratified Cross Validation: yalnızca Train
- Son eğitim: Train + Validation
- Nihai değerlendirme: Test Accuracy, Macro Precision, Macro Recall, Macro F1 ve Confusion Matrix
- İstatistiksel karşılaştırma: Validation'a göre seçilen en iyi iki model arasında McNemar exact testi

## Önemli modelleme kararı
`duration` değişkeni son telefon görüşmesinin süresidir ve görüşme tamamlandıktan sonra bilinir. Görüşme öncesi tahmin senaryosunda kullanılması bilgi sızıntısına
yol açabileceğinden model girdilerinden çıkarılmıştır.

## Grup içi iş bölümü
| Grup üyesi | Sorumlu olduğu bölüm |
|---|---|
| Üye 1 – Kevser Didar Çelikçi | EDA, hedef/özellik seçimi (duration çıkarma), %70/%15/%15 ayrımı ve ön işleme Pipeline kurulumu. |
| Üye 2 – Nasuh Kerem Şahna | KNN, SVM ve Logistic Regression kurulumu, Validation ile hiperparametre seçimi ve 5-Fold Cross Validation. |
| Üye 3 – Bilal Taha Kabakçı | Train + Validation son eğitimi, Test metrikleri/Confusion Matrix, McNemar testi, hatalı tahmin incelemesi ve sonuç yorumu. |

## Dosyalar
- `Bank_ML_Donem_Projesi.ipynb`: Açıklamalı Jupyter Notebook
- `Bank_ML_Donem_Projesi_Report.pdf`: Proje raporu
- `bank.csv`: Kullanılan veri seti
- `requirements.txt`: Gerekli Python paketleri
- `README.md`: Proje bilgileri
